# Ceylon Express — Current Feature Inventory (V1 Reference)

Use this as the reference when building v2. These are the pages, modals, forms, and admin sections that exist today.

---

## Public Pages

### Home (`/`)
- Hero section, About, Location, Footer
- CTAs to menu and contact

### Menu (`/menu`)
- Browse items with images, prices, descriptions
- Filter by category: Featured, Specials, Mains, Snacks, Drinks, Desserts, Bites
- Click item → **MenuItemModal** (allergens, ingredients, image, add to cart)
- Availability status shown per item (sold out / limited slots)
- Server-side rendered, 2-minute cache

### Cart & Checkout (`/cart`)
- Item list with +/- quantity controls, remove button
- Checkout form:
  - Name, email, phone
  - Delivery method: Delivery or Pickup
  - Delivery address (conditional — only if delivery selected)
  - Preferred date (up to 30 days ahead, availability-aware)
  - Time slot (currently only Lunch 12–2 PM active; breakfast/dinner show "coming soon")
  - Special instructions / allergies
- Real-time availability check as date changes
- Shows limited-availability warnings per item
- Order total: subtotal + delivery fee (currently disabled) + VAT 12%
- "Place Order" → **OrderConfirmationModal** → submits order

### Contact / Catering (`/contact`)
- Call & WhatsApp quick-action buttons
- Browse menu items inline (collapsible) with allergen info
  - Click item → **InquiryItemModal** (details + add to inquiry)
- Inquiry cart showing selected items with quantities
- Catering form: name, email, phone, event date, message
- Submits via Web3Forms

### FAQ (`/faq`)
- Accordion Q&A (content hardcoded in page)
- Hash navigation (e.g., `/faq#sold-out`)
- Topics: sold out reasons, location, delivery fee, expansion plans

### Careers (`/careers`)
- Two job openings (hardcoded): Delivery Partner, Culinary Assistant
- Application form: name, email, phone, position, message
  - Social media field shown only for Culinary Assistant position
- Submits via Web3Forms

### Order Confirmation (`/order-confirmation/[orderId]`)
- Full order summary (items, quantities, prices)
- Customer details, delivery address, date/time
- Subtotal, delivery fee, VAT, total
- Next steps: "we will review and confirm within 24 hours"
- Payment note: Swish or bank transfer at delivery

---

## Modals

| Modal | Trigger | What it does |
|-------|---------|-------------|
| **MenuItemModal** | Click menu item on `/menu` | Shows image, description, allergens, ingredients list; add to cart |
| **InquiryItemModal** | Click menu item on `/contact` | Same as above but adds to catering inquiry cart |
| **OrderConfirmationModal** | "Place Order" in cart | Final order review (all details), confirm or go back |
| **OrderDetailsModal** | Click order row in admin | Full order details, change status, trigger SMS |
| **SMSConfirmationModal** | "Confirm" action in admin | Preview SMS text, confirm send + status change |
| **StockAdjustmentModal** | "Adjust" in Stock tab | Adjust stock quantity (in/out/adjustment), creates transaction |
| **StockTransactionsModal** | Transactions icon in Stock tab | View full transaction history for a stock item |
| **RecipeDetailsModal** | Click recipe in Kitchen tab | View ingredients, allergens, cost per portion |
| **ConfirmModal** | Delete / cancel actions | Generic "are you sure?" confirmation dialog |

---

## Admin Dashboard (`/admin`)

Login with email + password (Supabase Auth).

### Orders Tab
- Paginated order list (filters: status, delivery method, date range, search)
- Columns: Order ID, customer, items summary, date, method, status, total
- Per-order: view details, update status, send SMS confirmation, cancel
- Export completed orders to PDF

### Menu Items Tab
- Table of all menu items with toggle availability
- Add, edit, delete items
- Linked allergens shown per item

### Live Menu Tab
- **Go Live Now**: select items → set dates + max orders per date → apply immediately
- **Schedule for Later**: same + pick a future date/time to apply (default: next Sunday 6 PM)
- View scheduled updates (pending, executed, failed), cancel pending ones

### Kitchen Tab
Sub-tabs:
1. **Confirmed Orders** — grouped by delivery date, total quantities needed per item
2. **Recipes** — view/manage recipes + ingredient lists + calculate total ingredients needed for confirmed orders
3. **Stock** — current levels, low-stock alerts, adjust quantities

### Delivery Tab
- Shows confirmed delivery orders (today + future)
- Filter by delivery date
- Per-order: customer name, phone, address, items, total
- "Get Route" → opens Google Maps with all addresses
- "Copy Addresses" → clipboard
- Origin hardcoded: "Bondhagsvägen 47, Upplands-Bro, Sweden"

### Statistics Tab
- Total revenue (completed) vs. potential revenue (pending + confirmed)
- Order count by status
- Date range filter
- Menu item profitability: selling price vs. ingredient cost, margin %, expandable ingredient breakdown

### Health & Safety Tab
Sub-tabs:
1. **Cleaning Schedule** — assign tasks to areas, set frequency, mark complete, view overdue
2. **Temperature Control** — log readings by type (fridge, freezer, cooking, etc.), out-of-range alerts
3. **Allergen Management** — link allergens to recipes

---

## Hardcoded Values (to make dynamic in v2)

| Value | Location | Current |
|-------|----------|---------|
| Delivery time slots | `app/constants/enums.ts` | Only Lunch (12–2 PM) active; breakfast/dinner disabled |
| Delivery fee | `app/constants/currency.ts` | 50 SEK, ENABLE_DELIVERY_FEE = false |
| VAT rate | `app/constants/currency.ts` | 12% |
| Pickup address | Cart page + SMS template | "Bondhagsvägen, Upplands-Bro" |
| Delivery origin | Delivery manager | "Bondhagsvägen 47, Upplands-Bro, Sweden" |
| FAQ content | `/app/faq/page.tsx` | All Q&A hardcoded |
| Career listings | `/app/careers/page.tsx` | Both jobs hardcoded |

---

## Communication Mechanisms

| Channel | Service | Where used |
|---------|---------|-----------|
| SMS | 46elks | Admin manually sends order confirmation |
| Contact/catering/careers forms | Web3Forms | Email forwarded to admin |
| In-app | Toast + badges | Form feedback, low-stock alerts, pending order count |

SMS details:
- Admin triggers from **SMSConfirmationModal**
- Template includes: items list, delivery/pickup address, date, time, total
- Swedish phone normalization (0707... → +46707...)
- Shows character count + segment count before sending

---

## Key File Paths

```
app/
├── page.tsx                                    # Home
├── menu/page.tsx                               # Menu
├── cart/page.tsx                               # Checkout
├── contact/page.tsx                            # Catering inquiry
├── faq/page.tsx                                # FAQ
├── careers/page.tsx                            # Careers
├── order-confirmation/[orderId]/page.tsx       # Post-order
├── admin/login/page.tsx                        # Admin login
├── admin/(dashboard)/page.tsx                 # Admin dashboard
├── admin/(dashboard)/components/
│   ├── AdminTabs.tsx
│   ├── OrdersManager.tsx
│   ├── MenuItemsTable.tsx
│   ├── LiveMenuManager.tsx
│   ├── KitchenManager.tsx
│   ├── DeliveryManager.tsx
│   ├── StatisticsManager.tsx
│   └── HealthSafetyManager.tsx
├── constants/
│   ├── enums.ts          # Categories, statuses, delivery methods/times
│   ├── currency.ts       # SEK, fees, VAT, feature flags
│   └── roles.ts          # Role-based permissions
└── contexts/CartContext.tsx   # Cart state (localStorage)

src/lib/
├── sms.ts                # 46elks API
└── smsTemplate.ts        # SMS message builder

app/actions/
├── auth.ts, menu.ts, orders.ts, recipes.ts
├── stock.ts, allergens.ts, health-safety.ts
├── menu-schedule.ts, sms.ts, contact.ts, careers.ts
```
