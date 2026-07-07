# Ceylon Express v2 — Requirements

Focused list of what v2 needs to do differently from v1.

> See `ARCHITECTURE.md` for the monorepo structure, Docker setup, toolchain, and environment variables.

> **Important:** V1 is treated as a legacy reference only. Data structures, patterns, and feature implementations in v1 may be outdated. Use `CURRENT_FEATURES.md` for inspiration on what to build — not as a blueprint for how to build it. Design v2 from scratch.

---

## 1. Own Database Stack (no Supabase)

PostgreSQL + Redis in Docker. Drizzle ORM. Auth.js for Google OAuth. Full details in `ARCHITECTURE.md`.

---

## 2. Google Login + Address Storage

**Goal:** Customers can log in with Google, save their delivery address, and give explicit consent.

**What this means:**
- Google OAuth via NextAuth (Auth.js)
- On first login, show a consent dialog: "We'd like to save your delivery address to speed up future orders. Is that OK?" (GDPR)
- Customer profile: name (from Google), email, phone (they enter), saved address
- At checkout, pre-fill address if saved; option to update and re-save
- No points, no tiers, no loyalty — just a saved address and order history

**Consent storage:**
```
customer_profiles:
  - google_id
  - email
  - display_name
  - phone
  - address_consent (boolean)
  - saved_address (text)
  - created_at
```

---

## 3. Configurable Time Slots from Backend

**Goal:** Admin can add/remove delivery time slots (breakfast, lunch, dinner) without code changes.

**Current problem:** Lunch is hardcoded as the only active slot; breakfast/dinner show "coming soon" in `enums.ts`.

**What v2 needs:**
- `time_slots` table in the database:
  ```
  id, label, start_time, end_time, is_active, sort_order
  ```
  Example rows:
  ```
  Breakfast  | 08:00 | 10:00 | false | 1
  Lunch      | 12:00 | 14:00 | true  | 2
  Dinner     | 18:00 | 20:00 | false | 3
  ```
- Admin can toggle slots on/off, add new ones, set display order
- Cart page reads from DB (cached, short TTL)
- No hardcoded enums for time slots

---

## 4. Cart Slot Reservation (Locking)

**Goal:** When a customer adds items to their cart, those slots are held for a configurable window (default 10 min). Other customers see the reduced count. Lock releases automatically if the order is never placed.

**Why this matters:** Without locking, two customers can see the same "2 slots left", both add to cart, and one gets a failed order. This is especially painful for limited-run items.

**How it works — Redis TTL locks:**

```
Customer adds item to cart
    ↓
API creates a reservation in Redis:
  key:   reservation:{cart_id}:{menu_item_id}:{date}
  value: { quantity: 2, expiresAt: now+10min }
  TTL:   600 seconds (configurable)
    ↓
Availability query = DB slots - active Redis reservations
    ↓
Customer places order → reservation deleted, DB current_orders incremented
Customer abandons / TTL expires → Redis auto-deletes key, slots freed
```

**Redis key structure:**
```
reservation:{cartId}:{menuItemId}:{date}  →  { qty: N }  TTL: 600s
```

**Availability calculation (in API):**
```ts
// 1. Get DB availability
const dbSlot = await db.query.menuItemAvailability.findFirst({ ... })

// 2. Get all active reservations for this item+date from Redis
const reservedKeys = await redis.keys(`reservation:*:${menuItemId}:${date}`)
const reservedQty  = sum of all reservation quantities

// 3. Available = max - current_orders - reservedQty
const available = dbSlot.maxOrders - dbSlot.currentOrders - reservedQty
```

**Cart ID:**
- Guest users: UUID stored in a cookie (httpOnly, 24h TTL)
- Logged-in users: their user ID
- The cart ID ties all reservations for one session together

**Edge cases:**
- User refreshes → same cart ID, same reservations (not double-counted)
- User changes quantity up → extend/update reservation TTL and qty
- User removes item → delete the specific reservation key
- User places order → delete all reservation keys for that cart ID atomically

**Configurable settings (admin panel):**
```
cart_reservation_ttl_seconds  | 600     (10 min default)
cart_reservation_enabled       | true    (can disable if Redis is down)
```

**What the customer sees:**
- "X slots remaining" reflects real-time availability (DB − active reservations)
- If they take too long: "Your reservation expired — please check availability again" (cart re-validates before checkout)
- Timer shown in cart UI counting down from 10 min (optional, but good UX)

---

## 5. Admin Panel Feature Flags (Settings)

**Goal:** Admin can toggle key features on/off and configure values without code changes.

**Current problem:** `ENABLE_DELIVERY_FEE = false`, fee values, and feature flags are all hardcoded in `constants/currency.ts`.

**What v2 needs — `settings` table:**
```
key                          | value   | type    | label
─────────────────────────────┼─────────┼─────────┼──────────────────────────
delivery_enabled             | true    | boolean | Enable delivery orders
delivery_fee                 | 50      | number  | Delivery fee (SEK)
free_delivery_above          | 500     | number  | Free delivery threshold (SEK)
delivery_area_note           | "..."   | string  | Delivery area description
payment_gateway_enabled      | false   | boolean | Enable online payment
cart_reservation_enabled     | true    | boolean | Enable cart slot locking
cart_reservation_ttl_seconds | 600     | number  | Cart lock duration (seconds)
vat_rate                     | 12      | number  | VAT % applied to orders
min_order_amount             | 0       | number  | Minimum order value (SEK)
```

**Admin settings page:**
- Toggle switches for boolean flags
- Number inputs for fees, thresholds, TTL
- Text inputs for notes/messages
- Changes take effect immediately (short Redis cache, max 30s)

**In the API:**
```ts
// Cached settings fetcher — refreshes every 30s
const settings = await getSettings() // reads from Redis cache → DB fallback

if (!settings.delivery_enabled) {
  // strip delivery option from response
}
```

**Cart/checkout reads settings at request time** — no stale flags from build time.

---

## 6. Better Order Notifications — Email

**Goal:** Replace expensive 46elks SMS with email notifications that are free / near-free.

**Current problem:** 46elks SMS is expensive per message. Web3Forms is only for contact forms, not transactional email.

**Recommendation:** Use [Resend](https://resend.com) (free tier: 3,000 emails/month, 100/day).

**Flow:**
- Order placed → email to customer: "We received your order, we'll confirm soon"
- Admin confirms order → email to customer: "Your order is confirmed" (include items, date, time, payment instructions)
- Order ready → email to customer: "Your order is ready" (for pickup) or "On its way" (for delivery)

**Keep SMS as optional:**
- Admin can still manually trigger SMS for urgent cases
- But default notification is email

**Templates needed:**
1. `order-received` — order summary + "we'll be in touch"
2. `order-confirmed` — confirmed details + payment reminder (Swish / bank)
3. `order-ready` — pickup/delivery instructions

---

## 7. Swish Integration

**Goal:** After admin confirms order, automatically send a Swish payment request to the customer's phone.

**How Swish payment requests work:**
- Swish Commerce API (requires Swedish bank account + BankID — check if you have merchant access)
- Alternative: Swish E-commerce (simpler, URL-based redirect)
- Or: just include the Swish number + amount in the confirmation email/SMS and let the customer initiate

**Recommended approach (simplest):**
- Confirmation email includes: "Please pay [total] SEK to Swish [your number]. Reference: Order #[id]"
- No API integration needed — zero complexity, zero cost

**If you want automatic Swish request:**
- Use Swish Merchant API (`/api/v2/paymentrequests`)
- Requires: Swish number, certificate, sandbox testing
- Admin confirms order → backend sends Swish payment request to customer's phone number
- Customer gets Swish push notification, approves payment
- Webhook from Swish updates order to "paid"

Mark this as **low priority** — get the email flow working first.

---

## 8. Delivery Route Optimisation

**Goal:** Better route generation prompt so the delivery route is actually useful.

**Current state:** "Get Route" opens Google Maps with all addresses. "Copy Addresses" puts them on clipboard for manual use.

**What v2 needs:**
- Prompt fed to Google Maps (or generated for the driver) should be optimized:
  - Start: origin address
  - Group by time slot (lunch orders together)
  - Sort by proximity (nearest first) — can approximate by postal code prefix
  - End: back at origin (optional)
- Option to generate a formatted delivery sheet (printable PDF):
  ```
  Stop 1: [address] — [customer name] — [phone] — [items] — [total]
  Stop 2: ...
  ```
- Google Maps URL with all stops in optimal order:
  `https://www.google.com/maps/dir/[origin]/[stop1]/[stop2]/...`

---

## 9. Enhanced Statistics

**Goal:** Smart insights that help improve the business, not just revenue totals.

**Useful metrics (prioritised):**

### Repeat Customer Rate
- How many customers ordered more than once?
- Which customers have NOT reordered after their first order? (churn list)
- What was the time gap between first and second order?

### Menu Intelligence
- Which items are always ordered together? (upsell opportunity)
- Which items have the highest cancellation rate?
- Which items are consistently sold out first? (increase availability)
- Which items have low order volume despite being available? (consider removing)

### Demand Forecasting
- Based on past orders, what quantities should you prepare next Saturday?
- Show: "Last 4 Saturdays you sold avg. X of [item]. Suggest preparing Y."

### Order Timing
- What time of day do most orders come in?
- How far in advance do customers order? (1 day vs. 1 week)

### Revenue
- Revenue per delivery date (bar chart)
- Average order value trend
- Pickup vs. delivery split

**Keep the existing:** ingredient cost vs. revenue per item (already in v1 Statistics tab, keep it).

---

## 10. UI Polish

No specific redesign — but these are the rough edges to fix:

- Admin dashboard fully usable on mobile (currently desktop-focused)
- Checkout flow on mobile: large tap targets, no horizontal scroll
- Loading states on all async operations (currently some buttons have no feedback)
- Error messages are clear and actionable (not just "something went wrong")
- Consistent spacing and typography pass across all pages
- FAQ and Careers pages: pull content from DB so admin can update without code changes

---

## 11. Shareable Menu Item URLs

**Goal:** Every menu item has its own URL that can be shared on WhatsApp, Instagram stories, etc. Opening the link shows the full item detail and lets the visitor add to cart.

**Current problem:** In v1 items only exist as modals — no URL, no sharing, no direct linking.

**Routes:**
```
/menu              → full menu grid
/menu/:slug        → individual item page (shareable)
```

**Slug format:** `rice-and-curry`, `watalappan` — generated from item name, stored in DB, unique.

**What the item page includes:**
- Full-size image
- Name, description, price, allergens, includes
- "Add to cart" button with availability status
- "← Back to menu" link
- Open Graph meta tags so link previews work on WhatsApp/social:
  ```html
  <meta property="og:title" content="Rice & Curry — Ceylon Express" />
  <meta property="og:description" content="..." />
  <meta property="og:image" content="[item image url]" />
  <meta property="og:url" content="https://ceylonexpress.se/menu/rice-and-curry" />
  ```

**Share button:** On both the item page and the menu grid card — copies URL to clipboard (or native share sheet on mobile via Web Share API).

**Admin:** Slug is auto-generated when item is created, editable in the menu item editor.

---

## 12. Separate Admin App (`admin.ceylonexpress.se`)

**Goal:** Admin lives on its own subdomain as a completely separate Vite app (`apps/admin`). No admin code ships to customers.

See `ARCHITECTURE.md` for the full `apps/admin` directory structure.

**Auth:** Admin-only. No Google login for admin — email + password only, managed by the owner. Trying to access `admin.ceylonexpress.se` without a valid admin session redirects to `/login`.

**The admin app has access to everything in `apps/web/admin` from v1 but is rebuilt from scratch** with a focus on:
- Mobile-first layout (used from the truck on a phone)
- Fast keyboard-friendly interactions on desktop
- No full-page reloads — everything stays in-app

---

## 13. Order Management (Admin)

**Goal:** Admin can fully view, edit, and manage any order — not just flip a status toggle.

**What must be possible:**

### Editing an order
- Change customer name, email, phone
- Change delivery date / time slot
- Change delivery method (delivery ↔ pickup)
- Change delivery address
- Add or remove items from the order (with stock/availability awareness)
- Change item quantities
- Override total (e.g. apply a manual discount)
- Add internal notes (not shown to customer)

### Status management
- Full status flow with clear transitions:
  ```
  pending → confirmed → preparing → ready → delivered/collected
                                           ↘ cancelled (any stage)
  ```
- Each transition shows what notification (if any) gets sent to the customer
- Admin can re-trigger a notification manually (resend confirmation email)

### Audit log
- Every change to an order is recorded:
  ```
  [timestamp] [admin name] changed status: pending → confirmed
  [timestamp] [admin name] updated delivery date: 2025-06-07 → 2025-06-14
  [timestamp] [admin name] added item: Watalappan × 2
  [timestamp] System: confirmation email sent to customer@email.com
  ```
- Audit log visible on the order detail page
- Non-destructive: deleted items are soft-deleted, still visible in history

### Order list view
- Columns: ID, customer, date, items summary, total, status, delivery method
- Filters: status, delivery method, date range, search by name/email/phone
- Sortable columns
- Inline status change (without opening detail)
- Bulk actions: mark selected as confirmed, export selected to PDF

### Order creation (admin-side)
- Admin can create an order on behalf of a customer (e.g. phone order)
- Same form as checkout but no availability lock needed (admin override)

---

## What We're NOT Building in V2

- Loyalty points / reward tiers
- Native mobile app
- Multi-location support
- Staff scheduling
- Marketing email campaigns
- Catering quote / Stripe integration (maybe v3)

---

## Environment Setup

### Dev
```
.env.dev
DATABASE_URL=postgresql://postgres:dev@localhost:5432/ceylonexpress_dev
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=dev-secret
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
RESEND_API_KEY=...
STORAGE_PATH=./storage/dev
```

### Production
```
.env.prod
DATABASE_URL=postgresql://postgres:[strong-password]@db:5432/ceylonexpress
NEXTAUTH_URL=https://ceylonexpress.se
NEXTAUTH_SECRET=[generated secret]
GOOGLE_CLIENT_ID=...
GOOGLE_CLIENT_SECRET=...
RESEND_API_KEY=...
STORAGE_PATH=/data/storage
```

Docker Compose uses `--env-file .env.dev` or `--env-file .env.prod` to switch.

---

## Priority Order

1. **Docker stack + own DB + Redis** (everything else depends on this)
2. **Separate admin app** (`apps/admin` on `admin.ceylonexpress.se`)
3. **Order management** (edit, audit log, full CRUD — core admin workflow)
4. **Admin feature flags / settings panel** (delivery toggle, payment toggle, VAT, fees, time slots)
5. **Cart slot reservation** (Redis TTL locks)
6. **Shareable menu item URLs** (`/menu/:slug` + OG tags)
7. **Google login + address storage**
8. **Email notifications via Resend**
9. **Enhanced statistics**
10. **Delivery route optimisation**
11. **UI polish**
12. **Swish integration** (low priority, needs merchant account)
