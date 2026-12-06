# REHARM: design (v2, "Pressing plant")

Replaces the v1 "tactile studio hardware x NYT Games" look (charcoal, amber glow, bevelled keycaps, Space Grotesk / Jakarta / JetBrains Mono). v1 is evidence of what to avoid, not something to polish.

## World
A jazz label's record sleeve and test-pressing sheet: flat ink on bottle-green stock, hard-edged colour blocks, one hot signal colour, type doing the heavy lifting. No gradients, glows, bevels, grain or glass. Depth comes from one hard offset "print" shadow on modals and the primary button.

## Colour (dark "Bottle", default)
| Role | Hex |
|---|---|
| Canvas | `#0D1F1B` bottle green |
| Surface / elevated / well | `#132A25` / `#1B3731` / `#08130F` |
| Ink | `#F0EADB` bone; secondary `#BCC8BF`; muted `#8FA699` |
| Signal | `#FF5A36` vermilion: selection, playhead, queued bar. Never a fill for big areas |
| Primary button | bone fill, green ink (flat, with the offset shadow) |
| Anchor | `#E9C46A` saffron-brass |
| Tiers | safe mint `#8FD6AE` ● , jazz saffron `#F2C14E` ◆, modal periwinkle `#A9B8FF` ◐, deep pink `#FF7AA8` ▲ |

Light "Celadon": pale mint paper `#DDE8DC`, surface `#F3F7F0`, ink `#0D1F1B`, signal `#C23A19`, primary button green fill with bone ink.

## Type
- Display and data: **Archivo** (variable width + weight). Wordmark and score at wdth 112-125, wght 800, tight. Chord symbols and readouts at wdth 85-90, wght 700, tabular numbers. Replaces the mono: chords are lead-sheet text, not code.
- UI copy: **Instrument Sans** 400-700.
- Sentence-case labels, no tracked all-caps eyebrows, no middle-dot meta strings, no numbered section markers (1 · Root Note becomes "Root").

## Shape
Rectangles, not pills, for slots, keys and buttons (radius 2-4px). Pills only for the style chips and status tags, so "choose one" reads differently from "press". Hairlines 1px. Bar slots are the memorable object: big chord names, flat colour when filled.

## Motion
Unchanged from `motion-spec.md`, minus all glow pulses (queued bar uses a dashed vermilion ring that steps, not glows).

## Art (done)
- Mark: four bars on bottle green, bar 1 saffron with lock dot, bar 3 vermilion (the peak), bars 2 and 4 bone. `assets/brand/favicon.svg` and `logo.svg` are the same mark; the wordmark is live HTML (an SVG in `<img>` cannot load Archivo).
- Badges: flat enamel pins, one silhouette each (diamond, arch, circle, hexagon, 8-point star, squircle, radio slab, shield), tier colour rim, dark disc, one glyph. SVG sources in `assets/badges/`; the 512 masters and `web/` 132px PNGs are rendered from them.
- og-image: headline, four bar slots with tier tags.

## Docs
`design/tokens.json`, `brand-bible.md`, `ux-spec.md` and `design/preview/` now describe v2. `motion-spec.md` still mentions amber glow pulses (superseded by the Motion section above). Screens not yet restyled: share modal, how-to modal, receiver spoiler-safe mode, desktop reveal and receiver.
