# Getaway Nails Spa — demo site

Single-page demo site built for **Getaway Nails Spa**, a nail salon and spa at
4680 Placida Rd, Ste F, Englewood, FL 34224 — (941) 830-8021.

**Live:** https://wilsoninnovations.net/getaway-nails-spa/

## Provenance

- **Wave:** 82 (south file), manifest index 4
- **Built:** 2026-08-28
- **Design tier:** Tier 2 Aesthetic Glow — **LIGHT GLOW #29**
- **Business had no website** at enrichment and none at build time (Places API
  returned no `websiteUri`). Re-check at the call.
- **Rating shown:** 4.9 from 92 Google reviews — full display, matches the live
  Google Business Profile at build time.
- **Owner:** Ricki (evidenced three times across the reviews).

## Design

**LIGHT GLOW** — all four glow signatures rendered on a bright canvas:

1. **Aurora blob field** — four blurred radial blobs drifting behind the page in
   `mix-blend-mode: multiply`, so they tint the sand canvas instead of washing it out.
2. **Film grain** — a fixed SVG turbulence overlay, also multiplied.
3. **Glass cards** — translucent white panels with `backdrop-filter: blur() saturate()`
   over the drifting blobs.
4. **Gradient text + glow CTAs** — gradient fills on headline accents and stat figures,
   plus buttons with an animated sheen sweep. JS-gated scroll reveals throughout.

**Palette — "seafoam & sand":** a warm sand canvas with a green-leaning **seafoam**
and one **soft coral** for the sunset edge. The name is the brief: the salon is
called Getaway, so the page is built as a beach escape.

| Token | Hex | Contrast on sand `#F9F4E9` |
|---|---|---|
| Canvas (sand) | `#F9F4E9` | — |
| Canvas tint | `#F2E9D6` | — |
| Ink | `#22302B` | 12.6 : 1 |
| Ink 2 | `#4C5B54` | 6.5 : 1 |
| Ink 3 | `#57665F` | 5.5 : 1 |
| Seafoam deep (gradient start) | `#0B5F4F` | 6.9 : 1 |
| Seafoam text | `#0F6B58` | 5.9 : 1 |
| Gradient midpoint | `#6E6A38` | 5.1 : 1 |
| Coral deep (gradient end) | `#A34428` | 5.6 : 1 |

Every stop of the text gradient clears AA on both the canvas and the tinted band,
and white clears AA on every stop of the button gradient.

**Deliberately distinct from the flagged neighbours**, per the manifest:

- **Teal lane** — `qj-foam-shine-detailing` (aqua on near-black), `gloss-garage-details`
  (mint on piano black) and `305-finest-detailing` (Miami teal on gloss black) are all
  *dark* canvases. This one is a pale warm **sand** ground, and the green is a
  paler, greener seafoam rather than a cyan.
- **Coral** — `nova-air-cooling` pairs a pink-leaning `#FF6B5B` coral with deep
  ultramarine. Here the coral is a burnt `#A34428` used as a sunset accent over sand.
- **Wave 82 nail sibling** — `valentines-nail-spa` is cherry `#B3162F` and gold on a
  blush-white `#FFF9F6`. No overlap with sand and seafoam.
- **Wave 82 sibling** — `gogo-painting` is a cool blue-grey `#F6F9FA` with a
  blue-leaning aqua `#0E6F7E`. This page is warm-ground and green-leaning.
- No existing light-glow build (#1–28) pairs a sand canvas with a cool seafoam accent.

**Fonts:** Risque (display) + Karla (body), both from Google Fonts. Risque was
live-verified on `fonts.googleapis.com/css2` and does not appear anywhere else in
the portfolio.

## Images

**Every photo on the page is the business's own**, pulled from its Google Business
Profile via the Places API. All ten available photos were attributed to
"Getaway Nails Spa" itself — a 10/10 own-photo name match, the strongest of the wave.
**No stock photography is used on this page.**

| File | Shows |
|---|---|
| `nails-seafoam-wave-ombre.jpg` | Lime-to-seafoam ombré with a glitter star and a wave design |
| `nails-palm-sunset-milky.jpg` | Milky white coffin nails with palm-tree sunset accents |
| `nails-red-white-blue-daisies.jpg` | Red, white and blue coffin nails with daisy designs |
| `nails-pink-french-baby-feet.jpg` | Pink French tips with small blue baby footprints |
| `nails-burgundy-cat-eye.jpg` | Burgundy cat-eye gel |
| `nails-emerald-gold-shamrock.jpg` | Emerald and black with gold foil and a shamrock accent |
| `nails-pink-shimmer-swirl.jpg` | Pink shimmer almond nails with a white and silver swirl |
| `salon-pedicure-room.jpg` | The pedicure row — chairs, plant, supply shelves, tile floor |
| `og-getaway-nails-spa.jpg` | Social preview, 1200×630, from the seafoam set |

All processed with PIL and self-hosted under `img/`, each well under 350 KB.

**Screening applied to every photo before shipping:**

- **Identifiable clients** — one interior photo showing several customers' faces was
  rejected. The interior shot on the page is a people-free crop of that same frame
  (chairs, plant, shelving, floor) — no faces anywhere on the page.
- **Painted-phone check** — every visible digit was checked against the Google
  Business Profile number. The one photo with a readable phone number showed
  941-830-8021, which matches.
- **GPS-watermark screen** — every photo was inspected for location, address or
  timestamp overlays. None were present.
- One further photo was rejected for a factual conflict (see call items below).

## Content rules

- Five Google reviews, quoted **verbatim**, first name plus last initial, no dates.
  Typographic apostrophes are the only change; wording is untouched, including the
  reviewers' own typos and their spelling of the salon's name.
- The 4.9 / 92 / 6 figures are aggregates and are **not** styled as quotes.
- Reviews are a **two-column grid on desktop**, one column on mobile.
- Hours are exactly as listed on the Google Business Profile.
- **No contact form** — phone and text CTAs only. No bottom call bar.
- Nothing on the page is claimed that isn't evidenced by the profile or the reviews.
  Photo captions and alt text describe only what is visible, without claiming a
  technique that can't be confirmed from the photo.

## Technical

- Self-contained single file plus `img/`. No build step, no external JS.
- `noindex, nofollow` while it is a demo — **remove that tag when the site goes live.**
- Open Graph and Twitter tags with absolute URLs; `NailSalon` JSON-LD with address,
  split opening hours and aggregate rating.
- Mobile-first: H1 holds to two lines at 390px, no horizontal scroll, tap targets
  at least 44px.
- Scroll reveals are JS-gated and the page is fully readable with JavaScript off.
- The base `img` rule includes `height:auto` so the `width`/`height` attributes
  cannot override `aspect-ratio` and stretch the gallery.
- Exactly one footer credit, linking to https://wilsoninnovations.net.

## Call items for Wilson

1. **Hours conflict.** The business card in the Google photos reads
   "Tuesday thru Saturday (9am-5:30pm)", but the Google Business Profile says
   **9:00 AM – 4:30 PM**. The site follows the profile. Ask Ricki which is right —
   and if the profile is stale, that alone is a reason to fix it.
2. **Name spelling.** The profile and the site use "Getaway Nail**s** Spa". The
   business card and one reviewer write "Getaway Nail Spa" (singular). Confirm which
   she wants on the site.
3. **Owner's name.** Reviews spell it both "Ricki" and "Ricky". The site uses **Ricki**,
   the more common spelling in the reviews. Confirm at the call.
4. **Photos.** Ask for interior photos taken without customers in frame — the only
   interior on the profile is full of clients, so the page uses a cropped corner of it.
   Better room photos would lift the page a lot.
5. **Services and prices.** The page only names services the reviews actually mention
   (gel, dip, fills, manicures, pedicures, nail art). No price list exists yet — ask
   for one, plus any services that aren't represented.
6. **Website status.** Verified as none at build time. Re-check before the call.

---

Website by Wilson Innovations — https://wilsoninnovations.net
