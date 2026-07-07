# Ceylon Express — Static Content Inventory (V1)

All content currently hardcoded in the v1 frontend. In v2 this lives in the database and is editable from the admin settings panel — no code changes needed.

---

## Contact & Business Details

Currently in `app/constants/socialLinks.ts`.

| Field | Current value |
|-------|--------------|
| Business name | Ceylon Express |
| Tagline | Sri Lankan Inspired |
| Location label | Stockholm, Sweden |
| Description | Authentic Sri Lankan cuisine coming soon to Stockholm |
| Phone (display) | +46 70 200 88 88 |
| Phone (E.164) | +46702008888 |
| WhatsApp number | +46702008888 (same) |
| WhatsApp prefill message | "Hi Ceylon Express — I have a catering question:" |
| Instagram URL | https://www.instagram.com/ceylonexpress.se/ |
| Instagram handle | @ceylonexpress.se |
| Facebook URL | https://www.facebook.com/ceylonexpressse |
| Facebook handle | ceylonexpressse |
| Pickup address (display) | Bondhagsvägen, Upplands-Bro |
| Pickup address (full) | Bondhagsvägen 47, Upplands-Bro, Sweden |
| Delivery area note | Stockholm area only |

---

## FAQ Items

Currently hardcoded in `app/faq/page.tsx` as a `faqItems` array.

### 1. Why is everything sold out? (`id: sold-out`)
> We are still a small operation and only do a few orders on weekends (Saturday lunch). So we update menu availability normally on **Sunday evening** for the coming weekend.
> We are trying to expand and hopefully we can have more slots open soon. Thank you for your patience and support!

### 2. Where are you located? (`id: location`)
> We are based in **Upplands Bro**, Stockholm.

### 3. What is the delivery fee? (`id: delivery-fee`)
> For now, **delivery is free of charge!** We currently deliver only within a limited area in Stockholm.
> DM us on social media or use our contact form to inquire about delivery to your area.
> We are trying to expand and are actively looking for delivery partners. If you're interested, check out our careers page!

---

## Job Listings

Currently hardcoded in `app/careers/page.tsx` as a `jobOpenings` array.

### 1. Delivery Partner (`id: delivery-partner`)
- **Type:** Part-time
- **Status:** Open
- **Description:** Looking for someone who can make deliveries for us. Currently about 3-4 hours per day, mostly on weekends.
- **Details:**
  - Mainly from Upplands Bro to Stockholm area
  - 3-4 hours per day
  - Mostly weekend work
  - Good if you have your own vehicle

### 2. Culinary Assistant (`id: culinary-assistant`)
- **Type:** Part-time
- **Status:** Open
- **Description:** We're seeking a passionate female cook for a part-time role with long-term potential. This position offers the opportunity to grow with us and transition into a permanent role as we expand.
- **Details:**
  - If you can make an awesome watalappan or butter cake, you're the person we're looking for!
  - Part-time position with long-term opportunity
  - Work at our location (Upplands Bro)
  - Mainly Friday nights and Saturday mornings (may change in the future)
  - Passionate about food and cooking, someone who can help us to improve our menu and recipes
  - Help with kitchen cleaning and maintaining hygiene standards
  - Assist with stock management (ingredients, supplies, basic inventory tracking)
  - We do not compromise on ingredients so you have the opportunity to work with quality Sri Lankan ingredients
  - Share your social media if you post your cooking creations

---

## How This Becomes Dynamic in V2

### Database tables

```
business_info        — name, tagline, location, description, pickup address, etc.
contact_channels     — phone, whatsapp, instagram, facebook (url + handle per channel)
faq_items            — id (slug), question, answer (markdown), sort_order, is_published
job_listings         — title, type, status, description, details (json array), sort_order, is_published
```

### API endpoints (public)

```
GET /api/content/business   → business_info row
GET /api/content/contact    → contact_channels rows
GET /api/content/faq        → published faq_items, ordered
GET /api/content/jobs       → published job_listings, ordered
```

All cached in Redis with a 5-minute TTL (content changes infrequently).

### Admin panel pages

```
admin.ceylonexpress.se/settings/business    → edit name, tagline, address, etc.
admin.ceylonexpress.se/settings/contact     → edit phone, social links
admin.ceylonexpress.se/content/faq          → add / edit / reorder / unpublish FAQ items
admin.ceylonexpress.se/content/jobs         → add / edit / close job listings
```

### Frontend usage

```ts
// hooks/useBusinessInfo.ts
export function useBusinessInfo() {
  return useQuery({
    queryKey: ['content', 'business'],
    queryFn: () => fetch('/api/content/business').then(r => r.json()),
    staleTime: 5 * 60 * 1000,
  })
}

// Contact page
const { data: contact } = useQuery(['content', 'contact'], ...)
<a href={`tel:${contact.phone.e164}`}>{contact.phone.display}</a>
<a href={contact.whatsapp.url}>WhatsApp</a>

// FAQ page
const { data: faqs } = useQuery(['content', 'faq'], ...)
{faqs.map(item => <AccordionItem key={item.slug} {...item} />)}

// Careers page
const { data: jobs } = useQuery(['content', 'jobs'], ...)
{jobs.filter(j => j.status === 'open').map(job => <JobCard key={job.id} {...job} />)}
```
