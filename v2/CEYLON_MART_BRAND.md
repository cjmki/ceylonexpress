# Ceylon Mart — Brand System

**ceylonmart.se · Online Asian grocery, Stockholm**

This document is the baseline for anyone (human or AI agent) designing or building anything for Ceylon Mart — the e-commerce site, admin tools, packaging, delivery materials, social posts. It is self-contained: everything needed to make on-brand decisions is described here, without any external reference.

---

## 1. Brand essence

Ceylon Mart is an online grocery for Sri Lankan and wider Asian goods — but its real product is **nostalgia**. The heart of the shop is not "ingredients a Swedish supermarket lacks"; it is **the shelf from home**: the exact branded products people grew up with — the childhood frozen treats, the biscuit tins, the ready-made frozen classics, the snacks tied to specific memories — alongside fresh produce and staple ingredients. Brand names matter as much as categories here: a substitute of equal quality is not the same product, because the memory is attached to the original. Opening a Mart delivery box should feel like unpacking a suitcase from home.

The brand must do two jobs at once: feel **fresh, clean and trustworthy** like a modern grocery service (this is where people buy food, so hygiene and clarity are non-negotiable), and feel **like recognition** — the shop where the freezer and the biscuit shelf look exactly like the ones you remember.

The single sentence to design by: **"A bright, modern shop stocked with the exact things you miss from home."**

---

## 2. The design theme, described

The visual world is a **fresh-market storefront translated to the web**. Picture a well-run neighbourhood produce shop: crates of greens under good light, handwritten-style price tags in cheerful colours, clean shelves, a friendly painted sign above the door. Modern grocery e-commerce conventions (tidy product grids, generous white space, appetising photography) form the base layer; the Sri Lankan heritage layer sits on top as accents, not as the whole room.

The ingredients:

1. **Green means fresh.** The palette is anchored in greens — a deep tea-plantation green for structure (headers, nav, footer) and a bright leaf/lime green for energy (offers, in-stock cues, calls to action). Green communicates produce, freshness and health; it is the first thing a visitor should register.

2. **Light, airy ground.** Pages sit on a near-white warm ground with lots of breathing room. Groceries — especially fresh produce — must look clean and appetising, which requires light backgrounds and honest, bright photography. Dark or heavily textured backgrounds behind products are off-brand.

3. **The heritage stamp.** The retro badge (circular seal, chunky 3D lettering, printed grain — the shared root-brand style, described below) appears as a contained element: the logo, a "Sri Lankan favourites" shelf marker, a sticker on a delivery box. It is the stamp on the door, not the wallpaper. The playful retro texture never spreads across whole layouts.

4. **Cheerful utility.** Price tags, offer flashes and category chips are bright, rounded and friendly — like handwritten shop tags — in lime and mango. Information design is honest and immediate: price, weight, origin, stock status visible at a glance. Nothing is hidden behind cleverness.

5. **Trilingual identity.** Sinhala (සිලෝන්) and Tamil (சிலோன்) appear alongside English in the logo and as accents (category names, campaign words), signalling authenticity to the community the shop serves.

The overall energy: walking into a bright shop on a Saturday morning where everything is fresh, findable, and the owner recognises you.

---

## 3. Colour

| Token | Hex | Role |
|---|---|---|
| `cm-jungle` | `#173D2E` | Darkest ink — keylines, letter extrusions, small text on light grounds. |
| `cm-green` | `#1E4D3B` | Deep tea green — nav, footer, headers, primary structure. The brand's anchor colour. |
| `cm-lime` | `#A9C94E` | Bright leaf green — offers, in-stock badges, freshness cues, secondary highlights. |
| `cm-market` | `#3C7A54` | Mid green — links, prices, secondary buttons, hover states. |
| `cm-mango` | `#E8A33D` | Warm mango — display-letter faces, "Sri Lankan favourites" markers, cross-promotion to Ceylon Express. The warm counterpoint that keeps the green palette from feeling cold. |
| `cm-cream` | `#F4E9C3` | Warm paper — badge grounds, heritage-styled cards. Shared with Ceylon Express; this is the family glue. |
| `cm-bg` | `#F7F5EA` | Near-white warm page ground — keeps produce photography looking fresh. |

Working rules: prices and body text in deep greens on light grounds — **never red for prices** (red reads as warning/error in a shopping context; offers are lime, prices are `cm-market` or `cm-jungle`). White text only on `cm-green` and `cm-jungle`. Mango is an accent, never a background for text-heavy areas. Keep saturated colour to tags, buttons and stamps; large areas stay light.

---

## 4. Typography

| Role | Face | Usage |
|---|---|---|
| Display | **Alfa Slab One** (Google Fonts) | Logo, section/campaign titles ("FRESH THIS WEEK"), shelf headers. Large sizes, sparingly. |
| Labels | **Bebas Neue** (Google Fonts) | Category chips, eyebrows, weight/unit labels — letter-spaced caps. |
| Body & product names | **Nunito Sans** (Google Fonts) | Product names, descriptions, prices, forms, all UI text. Product names are utility text — always the body face, never display faces. |
| Sinhala | **Noto Sans Sinhala** 800 | Bilingual labels and accent words. |
| Tamil | **Noto Sans Tamil** 800 | Bilingual labels and accent words. |

**The signature type treatment** (shared root-brand asset): a hero word set in Alfa Slab One, tilted −7°, with a 3D extrusion built from stacked offset copies in `cm-jungle`, the letter face in `cm-mango`, a jungle outline and a thin light highlight inside. On Ceylon Mart this appears only in the logo, campaign banners and shelf-section stamps — one per view, never in the product grid, never on small text.

---

## 5. Graphic devices and texture

The leaf sprig (a simple two-leaf stem) is the brand's repeatable motif: bullet marks, section dividers, the loading spinner, empty-state illustrations. Rounded rectangles with generous radii for cards and tags — the shop is friendly, not sharp. Printed grain and halftone textures exist in the brand kit but are confined to heritage elements (the badge, campaign stamps, delivery-box stickers); the shopping interface itself stays clean and untextured. Stamp-style marks ("NEW IN", "BACK IN STOCK") in lime or mango, slightly rotated, on product cards.

Photography: bright, natural light, true colours, minimal props — the product is the hero. Fresh produce on light neutral grounds; packaged goods shot straight and legible so customers can recognise the exact brand and variant they know. Never dark-mood food photography, never heavy filters.

---

## 6. Voice and copy

Helpful, knowledgeable, neighbourly — and built on **recognition**. The shop speaks like someone who grew up with the products: it names the exact brand and variant proudly (never "similar to" or generic descriptions), and it knows *why* an item matters — which treat meant a school holiday, which biscuit goes with afternoon tea — without over-explaining to those who already know. For newcomers, copy explains what an ingredient is and what to cook with it; for the community, the product name alone is the message. Campaign copy can speak to the feeling directly ("the taste you've been missing", "back in stock — you know the one") but stays warm, never mawkish.

Stock and delivery information is stated plainly and precisely. Offers are cheerful, not shouty. Sinhala/Tamil product names appear alongside English wherever customers would search by them — often the name people miss *is* the Sinhala or Tamil name.

---

## 7. Applying it

**Website:** near-white ground; deep-green nav and footer; product grid of white rounded cards (square photo, name, weight, price in mid green, lime "Add" button); lime offer flashes; a cream "Sri Lankan favourites" shelf with the heritage stamp; mango used when cross-promoting Ceylon Express street food ("From our street kitchen").

**Packaging & delivery:** kraft/cream boxes and bags with the badge sticker (where the full heritage treatment lives), jungle-green tape or print, leaf-sprig pattern allowed as a repeating motif on packaging interiors.

**Social:** alternating light product shots and green campaign tiles; campaign tiles may use the 3D display treatment; product posts stay clean and bright.

**Don't:** dark backgrounds behind produce; textures/grain across the shopping UI; red prices or red anywhere near stock/checkout states; display faces for product names; more than one 3D-treated word per view; cluttered promo-heavy layouts — freshness needs air.

---

## 8. Web tokens

```js
// tailwind.config — ceylonmart.se
colors: {
  mart: {
    jungle: '#173D2E', green: '#1E4D3B', lime: '#A9C94E',
    market: '#3C7A54', mango: '#E8A33D', cream: '#F4E9C3',
    bg: '#F7F5EA', text: '#1A1A1A',
  },
},
fontFamily: {
  display: ['"Alfa Slab One"', 'serif'],
  label:   ['"Bebas Neue"', 'sans-serif'],
  body:    ['"Nunito Sans"', 'sans-serif'],
  sinhala: ['"Noto Sans Sinhala"', 'sans-serif'],
  tamil:   ['"Noto Sans Tamil"', 'sans-serif'],
},
```

```html
<link href="https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=Bebas+Neue&family=Nunito+Sans:wght@400;600;700&family=Noto+Sans+Sinhala:wght@800&family=Noto+Sans+Tamil:wght@800&display=swap" rel="stylesheet">
```

PWA manifest: `theme_color: #1E4D3B`, `background_color: #F7F5EA`.

---

## 9. Family relationship with Ceylon Express

Ceylon Mart and Ceylon Express (ceylonexpress.se) are siblings from one root brand. They share: the circular badge architecture, the trilingual English/Sinhala/Tamil identity, the chunky tilted 3D display-letter treatment, the printed-texture finish on heritage elements, and the cream paper tone `#F4E9C3`. They differ in temperature: Mart is **freshness** (jungle/lime/mango on light grounds), Express is **heat** — Sri Lankan street food with a modern twist (marigold/chilli/pink/sky on saturated grounds). Mart also differs in *dosage* — the retro poster style is Express's whole personality, but on Mart it is a contained heritage stamp inside an otherwise clean, modern grocery experience. When Mart promotes Express, use Express's chilli or marigold accent on the shared cream ground so it reads as family, not foreign.
