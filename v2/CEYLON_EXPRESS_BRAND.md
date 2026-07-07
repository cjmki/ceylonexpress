# Ceylon Express — Brand System

**ceylonexpress.se · Sri Lankan kitchen, Stockholm**

This document is the baseline for anyone (human or AI agent) designing or building anything for Ceylon Express — the website, admin app, menus, leaflets, social posts, packaging stickers. It is self-contained: everything you need to make on-brand decisions is described here, without needing to look up any external reference.

---

## 1. Brand essence

Ceylon Express is **Sri Lankan street food with a modern twist** — and underneath the swagger, its real product is **nostalgia**. The brand exists for the cravings distance creates: the specific street dish that only tastes right made the proper way, the late-night food memory, the flavours tied to gatherings and celebrations back home. The reference point is the roadside food scene of Sri Lanka — hot griddles, short eats behind glass, night-market stalls — recreated with contemporary confidence for a Stockholm crowd. Not fine dining, not home cooking: fast, loud, craveable food with real technique behind it.

The menu logic follows the essence: classics are the soul, done properly enough that a bite triggers recognition — *that's the one* — while modern crossovers sit beside them with confidence. For the diaspora, a dish done right is a trip home; for everyone else, the honest pitch is "this is what we crave — come try it", never a menu softened for local taste.

The single sentence to design by: **"The street-food stall you've been missing since you left — somehow open in Stockholm."**

---

## 2. The design theme, described

The visual world is **mid-century South Asian commercial printing, executed with modern polish**. Picture the graphic language that surrounds street food in Sri Lanka and South Asia: hand-painted stall boards and bus destination signs, cinema posters with chunky dimensional lettering, tea-packet labels, fruit-crate stamps, round hotel/luggage stickers. Ceylon Express takes that raw roadside energy and tightens it — the layouts are disciplined and contemporary, but every element carries the street-printed DNA. The tension between the two ("street" material, "modern" execution) *is* the brand. The ingredients:

1. **Loud, blocked colour.** Compositions are built from large flat fields of saturated colour placed directly against each other — a golden-yellow band against a chilli-red panel against a sky-blue circle — always separated by a dark keyline. Never gradients, never pastels, never muted "tasteful" tones. The palette clashes on purpose; the dark outlines are what hold it together.

2. **Chunky dimensional lettering.** Headline type is heavy slab lettering with a visible 3D extrusion — the letters look physically thick, as if cut from wood and painted, with the side of each letter shaded in dark ink and the face in a bright pop colour. Headlines are often set at a slight tilt (around −7°) to feel hand-placed rather than typeset.

3. **Print imperfection.** Everything looks printed by hand, not rendered by a computer: visible grain/noise over flat colours, halftone dot textures inside colour fields, slightly-off registration, small sparkle/star shapes scattered like ink flecks. Perfect vector smoothness is off-brand; a screen-printed sticker is the target finish.

4. **Trilingual identity.** Sinhala (සිලෝන්) and Tamil (சிலோன்) scripts appear alongside English as a proud, visible part of the design — as decorative accent words, in the badge, on menus — never as an afterthought or footnote.

5. **Badge-and-stamp logic.** Graphic elements behave like physical objects: circular seals, tickets with perforated edges, stickers placed at an angle, rubber-stamp marks. When in doubt, ask "would this exist as a printed sticker on a food parcel?" — if yes, it's on-brand.

The overall energy is late-night street market: loud, appetising, a bit theatrical — but executed with discipline. One loud hero moment per composition; everything around it stays quiet so the loud thing lands. If a layout could hang in a minimalist Scandinavian café, it's too polite; if it looks like every element is shouting at once, it's lost the modern half of the equation.

---

## 3. Colour

| Token | Hex | Role |
|---|---|---|
| `ce-navy` | `#27333E` | Dark ink — every keyline, letter extrusion, headings, nav, footer. The colour that outlines and grounds everything else. |
| `ce-marigold` | `#F2CE46` | Golden yellow — banner bands, price flashes, ring/border fields. |
| `ce-chilli` | `#C0392B` | Hot red — hero panels, sale stickers, spice-level markers, urgency. |
| `ce-pink` | `#F78DA7` | Bubblegum pink — the poster pop. Faces of large display letters and campaign accents only. Never body text, never buttons. |
| `ce-sky` | `#8FBFD4` | Sky blue — the cool counterpoint block. Photo frames, secondary panels, halftone fields. |
| `ce-cream` | `#F6E3B2` | Warm paper — card grounds, sticker backgrounds, the "paper" everything is printed on. |
| `ce-bg` | `#f1e67e` | Warm yellow page background for the website (carried over from v1). |

Working rules: maximum three saturated colours per composition plus the dark ink and cream. Dark ink outlines every colour-on-colour edge. White is rare — cream plays the role of white. Contrast: body text is always `ce-navy` on cream/yellow/sky backgrounds, or cream on navy/chilli; never pink, marigold or sky as text colours for reading sizes.

---

## 4. Typography

| Role | Face | Usage |
|---|---|---|
| Display | **Alfa Slab One** (Google Fonts) | Hero headlines, menu section titles, campaign words. Large sizes only (24px+), usually caps. |
| Flavour display | **Shrikhand** (Google Fonts) | Optional swirly accent for single words ("රසයි!", "Hot!"). Maximum one per composition. |
| Labels | **Bebas Neue** (Google Fonts) | Eyebrows, prices, category tabs, small caps labels — always letter-spaced. |
| Body | **Nunito Sans** (Google Fonts) | Paragraphs, forms, tables, UI text. |
| Sinhala | **Noto Sans Sinhala** 800 | Bilingual labels and accent words. |
| Tamil | **Noto Sans Tamil** 800 | Bilingual labels and accent words. |

**The signature type treatment:** one hero word per composition set in Alfa Slab One, tilted −7°, with a 3D extrusion built from stacked offset copies in `ce-navy`, the letter face in `ce-pink` (or `ce-marigold` on dark grounds), a navy outline around the face, and a thin light highlight line inside. This treatment is the most recognisable brand asset after the logo. It is reserved for one word or short phrase per page/poster — never body text, never buttons, never product names.

The type scale from the v1 site (Perfect Fourth ratio, defined in the repo's `BRAND.md`) carries over unchanged.

---

## 5. Graphic devices and texture

Available devices, in order of preference: grain/noise overlay at ~10% opacity over any flat colour field; halftone dot patterns inside circles and panels; small four-point sparkles scattered on colour bands; thick keylines (3–7px at logo scale) in dark ink around every shape; ticket/scallop edges on coupons and menu cards; rubber-stamp style marks for "NEW", "SOLD OUT", "HOT" (rough-edged, slightly rotated, single colour); sunburst rays behind hero dishes; spice-diamond (45°-rotated square) as the divider/bullet mark.

Photography is always warm-graded and alive — golden, saturated, steam rising, chilli oil glistening, hands tearing roti, the mess of a shared table. Shot close and appetising, roadside-at-night energy rather than styled stillness. Food photos get a thick navy keyline frame with a small offset colour shadow behind, so they sit on the page like a pasted poster element. Never cool/blue colour grading, never sterile white-background packshots, never over-styled fine-dining plating shots.

---

## 6. Voice and copy

Confident, punchy, playful — street-food swagger, not home-kitchen cosiness and not restaurant formality. Short lines that sound spoken. The brand is allowed an exclamation mark.

How it shows up in practice: dishes lead with their real names in bold caps, no translation-apology ("KOTTU ROTI", "ISSO VADAI", "MUTTON ROLLS") with a one-line hook underneath only where it earns its place. Menu sections get personality, not categories — "SHORT EATS" instead of "Starters", "HAPPY ENDINGS" instead of "Desserts", "RICE & CURRY YOUR WAY" for build-your-own, with a one-liner that sells the way to eat it ("Made to share. The more dishes on the table, the better it gets."). Modern-twist items are stated with confidence, never justified ("FRIED CHICKEN, CURRY LEAF WAFFLE" — no explanation needed). Descriptors are sensory and specific ("flame-charred", "properly spicy", "roadside-style") rather than superlative ("world-class", "authentic experience").

Sinhala/Tamil words season the copy naturally where the audience will get them. Transactional text — prices, dates, pickup details, allergens — is always stated plainly and precisely; clarity beats attitude the moment money or safety is involved.

---

## 7. Applying it

**Website:** warm yellow page ground, navy nav/footer, cream cards with navy keylines, one tilted 3D display word in the hero, chilli-red primary buttons with navy text-shadowless faces, marigold badges for "few left" style flags. Admin app stays functional — brand colours and type, no textures.

**Menus and leaflets:** navy or chilli masthead, section titles in the signature 3D treatment using the personality names from section 6 ("SHORT EATS", "HAPPY ENDINGS"), dish names in Bebas Neue caps, one-line hooks in the body face, prices right-aligned in chilli or marigold, spice-diamond dividers, dietary marks (Vg/H/N) as small stamp-style icons. One hero photo maximum per page in a poster frame; the round brand badge used as a stamp in a corner. Build-your-own sections get their own panel with a short "how to eat it" line.

**Social:** each post is one loud thing — a dish photo in a poster frame, or a 3D headline on a colour block — plus grain. Alternate chilli, marigold and sky backgrounds across the grid so the profile reads as a poster wall.

**Don't:** gradients; more than three saturated colours in one composition; thin or light typefaces; the 3D treatment on small text; pink/marigold/sky as reading-text colours; cool-graded photography; clean untextured vector fills on large areas; corporate-minimal layouts with large empty white space.

---

## 8. Web tokens

```js
// tailwind.config — ceylonexpress.se
colors: {
  ceylon: {
    navy: '#27333E', marigold: '#F2CE46', chilli: '#C0392B',
    pink: '#F78DA7', sky: '#8FBFD4', cream: '#F6E3B2',
    bg: '#f1e67e', text: '#1A1A1A',
  },
},
fontFamily: {
  display: ['"Alfa Slab One"', 'serif'],
  flavour: ['Shrikhand', 'serif'],
  label:   ['"Bebas Neue"', 'sans-serif'],
  body:    ['"Nunito Sans"', 'sans-serif'],
  sinhala: ['"Noto Sans Sinhala"', 'sans-serif'],
  tamil:   ['"Noto Sans Tamil"', 'sans-serif'],
},
```

```html
<link href="https://fonts.googleapis.com/css2?family=Alfa+Slab+One&family=Shrikhand&family=Bebas+Neue&family=Nunito+Sans:wght@400;600;700&family=Noto+Sans+Sinhala:wght@800&family=Noto+Sans+Tamil:wght@800&display=swap" rel="stylesheet">
```

PWA manifest: `theme_color: #C0392B`, `background_color: #f1e67e`.

---

## 9. Family relationship with Ceylon Mart

Ceylon Express and Ceylon Mart (ceylonmart.se) are siblings from one root brand. They share: the circular badge architecture, the trilingual English/Sinhala/Tamil identity, the chunky 3D display-letter treatment, the printed-texture finish, and the cream paper tone. They differ in temperature: Express is **heat** (marigold/chilli/pink/sky), Mart is **freshness** (lime/tea-green/mango/cream). When Express promotes Mart, use Mart's lime or mango accent on the shared cream ground so it reads as family, not foreign.
