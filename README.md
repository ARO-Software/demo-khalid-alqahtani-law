# شركة خالد القحطاني للمحاماة والاستشارات القانونية والتوثيق
**Khalid Al Qahtani — Law Firm & Consultancy**

| | |
|---|---|
| **Category** | law firm (lawyer) |
| **pitch_type** | `site` |
| **Locale** | `ar` — Arabic-first, full RTL (`<html lang="ar" dir="rtl">`) |
| **City** | Riyadh, Saudi Arabia — حي العليا |
| **Build date** | 2026-08-02 |
| **Demo URL** | https://aro-software.github.io/demo-khalid-alqahtani-law/ |

Static single-page demo. No backend, no build step, no trackers, no cookie banner,
no localStorage. Files sit at the repo root for GitHub Pages.

```
index.html      single page + inline JS (nav, condensing header, scroll reveal)
styles.css      all styling, mobile-first
assets/         5 optimised JPEGs, all ≤ 121KB
```

## Art direction

Sampled from the firm's own premises rather than a stock palette.

- **Palette** — ink `#14151A`, slate `#4A4C52`, oak `#CDB491`, sand `#EDE6DC`,
  paper `#FAF7F2`, brass `#9A7B3C` / `#6F5724`. The brass is taken from the firm's
  real gold logomark as it appears on the office monitors.
- **Type** — [Noto Kufi Arabic](https://fonts.google.com/specimen/Noto+Kufi+Arabic)
  600/700 for display (closest match to the firm's own geometric-kufi signage),
  [IBM Plex Sans Arabic](https://fonts.google.com/specimen/IBM+Plex+Sans+Arabic)
  300/400/500 for body and Latin accents. Body line-height 1.9; no letter-spacing
  on Arabic anywhere (it breaks the joins).
- **Signature device** — the bracket, abstracted from the bracketed square in the
  firm's real logomark. Used exactly three times: framing the hero photo, the
  التوثيق panel, and the consultation CTA. The SVG logotype mark is a monoline nod
  to the same geometry (bracket + balance beam), not traced from a photo.
- **Layout concept** — "the letterhead": a warm off-white sheet with a brass hairline
  at the crown, ruled section breaks, and practice areas set as a ruled *index*
  rather than a card grid.

## Sections

hero · نبذة · مجالات الممارسة (with التوثيق pulled out as the differentiator) ·
المقر (gallery) · ساعات العمل + map · طلب استشارة (WhatsApp CTA) · footer.

## Content policy

Every fact on the page is verified. The page deliberately contains **no** invented
years in business, staff or case counts, win rates, awards, certifications, licence
numbers, testimonials, or named-partner bios. The only metric shown is the 5.0
Google Maps rating, attributed to Google Maps, with no review count.

Practice areas are phrased as services offered, with an explicit note that they carry
no guarantee of outcome — the three named in the firm's registered name (المحاماة،
الاستشارات القانونية، التوثيق) plus generically-phrased adjacent areas.

## Bidi notes (measured, not assumed)

Western digits throughout. Two rules, both verified by measuring on-screen character
positions in headless Chrome:

- **Phone numbers** — `<bdi class="ltr-num">` with `unicode-bidi: isolate-override`,
  applied to the atomic number only.
- **Time ranges** — isolating the *whole* range scrambles it. Measured in Chrome,
  `direction:ltr; unicode-bidi:isolate` on `"8:00 ص – 4:30 م"` renders visually as
  `8:00 م 4:30 – ص`. Instead each time+meridiem is its own isolated atom
  (`<bdi class="tm">`) and the range flows in the page's RTL direction, so an Arabic
  reader meets `8:00 ص` first (rightmost).
- **Gaps** never rely on a literal space next to an isolated run (it collapses) —
  flex `gap` or `margin-inline-start` is used instead.

## Accessibility & motion

Landmarks, `focus-visible` rings, AA contrast, aria-labels on icon-only controls,
all tap targets ≥ 44px. Scroll reveal is `transform`/`opacity` only and degrades
safely: no-JS shows everything (the `.js` class gates it), `prefers-reduced-motion`
disables all transforms, and a watchdog reveals everything if IntersectionObserver
never fires.

---

Demo by ARO Solutions
