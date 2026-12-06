# REHARM: Brand Identity and Art Direction (v2, "Pressing plant")

> **Tagline:** *Four bars. One melody. Endless harmony.*
> **Design thesis:** a jazz label's record sleeve and test-pressing sheet. Flat ink on bottle-green stock, hard-edged colour blocks, one hot signal colour, type doing the heavy lifting.
> `DESIGN.md` is the short summary, `tokens.css` is the runtime source of truth, `tokens.json` mirrors it. v1 ("tactile studio hardware", charcoal and amber) is retired.

---

## 1. Visual philosophy

1. **Flat ink, not hardware.** No gradients, glows, bevels, grain or glass. Depth is one hard offset "print" shadow (`6px 6px 0`) on modals and the primary button, plus a 2px flat lip on keys.
2. **One signal colour.** Vermilion marks selection, the playhead and the queued bar. It is never a fill for big areas.
3. **Editorial calm.** Generous space around the four bar slots. No staff notation or conservatory jargon. Melody notes are clean pitch-contour pills on a dark well; chords are lead-sheet text.
4. **Warm feedback over punishing errors.** A clash is a friendly tap on the glass (warm umber `#34160F` with `#FFB9A8` copy), not a "WRONG" alarm.
5. **Dual-code everything (colour + shape + label).** Every tier and bar state pairs its colour with a glyph or border pattern.
6. **Sentence-case labels.** No tracked all-caps eyebrows, no middle-dot meta strings, no numbered section markers ("Root", not "1 · Root Note").

---

## 2. Colour

### 2.1 Dark "Bottle" (default)

| Role | Token | Value | Usage |
| :--- | :--- | :--- | :--- |
| Canvas | `--bg-canvas` | `#0D1F1B` | Bottle-green stock |
| Surface | `--bg-surface` | `#132A25` | Cards, drawer, modals |
| Elevated | `--bg-elevated` | `#1B3731` | Keys, buttons, chips |
| Well | `--bg-well` | `#08130F` | Melody timeline, meter tracks, share card |
| Border subtle / strong | `--border-subtle` / `--border-strong` | `#264840` / `#4A7468` | Hairlines (1px), focus frames |
| Ink primary / secondary / muted | `--text-*` | `#F0EADB` / `#BCC8BF` / `#8FA699` | Bone ink on green |
| Signal | `--accent-primary` | `#FF5A36` | Selection, playhead, queued bar |
| Primary button | `--accent-primary-solid-bg` / `-ink` | `#F0EADB` / `#0D1F1B` | Bone fill, green ink, offset shadow |
| Anchor | `--accent-brass` | `#E9C46A` | Locked bar 1 (saffron-brass) on `#1A2A1E` |

### 2.2 Light "Celadon"

| Role | Token | Value |
| :--- | :--- | :--- |
| Canvas / surface | `--bg-canvas` / `--bg-surface` | `#DDE8DC` / `#F3F7F0` |
| Elevated / well | `--bg-elevated` / `--bg-well` | `#CFDDCF` / `#C3D4C5` |
| Ink primary / secondary / muted | `--text-*` | `#0D1F1B` / `#33473F` / `#4A6157` |
| Signal | `--accent-primary` | `#C23A19` |
| Primary button | `--accent-primary-solid-bg` / `-ink` | `#0D1F1B` / `#F0EADB` (green fill, bone ink) |
| Anchor | `--accent-brass` | `#6B5410` on `#F6EDCB` |

### 2.3 Spice tiers

| Tier | Name | Glyph | Dark fg | Light fg | Harmonic meaning |
| :---: | :--- | :--- | :--- | :--- | :--- |
| 1 | Radio Safe | ● circle | `#8FD6AE` | `#0B5C3A` | Diatonic triads, clean pop moves |
| 2 | Jazz Standard | ◆ diamond | `#F2C14E` | `#7A4F00` | Sevenths, `ii7 → V7`, secondary dominants |
| 3 | Modal Interchange | ◐ half circle | `#A9B8FF` | `#3B4BB8` | Borrowed `bVI`, `iv`, `bIII` |
| 4 | Deep Reharm | ▲ triangle | `#FF7AA8` | `#B3154F` | Tritone sub, backdoor, chromatic mediant, `#11` |

Tints are the fg at 13-15% alpha for backgrounds and 45-50% for borders (dark), 9-10% and 36-38% (light). Full values live in `tokens.css`.

### 2.4 Bar and live-feedback states

| State | Visual cue | Dark fg / bg / border |
| :--- | :--- | :--- |
| Anchored | Saffron lock dot, `--accent-brass-bg` well | `#E9C46A` / `#1A2A1E` / `#86733A` |
| Queued swap | Dashed vermilion ring that steps (no glow pulse) | `#FF7452` / `rgba(255,90,54,.16)` / `#FF5A36` |
| Legal snap | Mint edge flash, check | `#8FE0A8` / `rgba(143,224,168,.14)` / `rgba(143,224,168,.5)` |
| Clash | Horizontal shake, soft chip | `#FFB9A8` / `#34160F` / `#FF6A4D` |
| Consonant helper | 6px mint dot, no glow | `#8FD6AE` |

### 2.5 Contrast

Pairs must stay at >= 4.5:1 for text and >= 3:1 for UI graphics in both themes. The v1 ratio table was computed for the old palette and has been dropped; re-run the check against `tokens.css` whenever a colour changes rather than trusting numbers written here.

---

## 3. Typography (Google Fonts)

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@62..125,500..900&family=Instrument+Sans:wght@400;500;600;700&display=swap" rel="stylesheet" />
```

1. **Display and data: Archivo** (variable width and weight). Wordmark and score at wdth 112-125, wght 800, tight tracking. Chord symbols and readouts (`CMaj7`, `Db7#11`, `96 BPM`, `46/50`) at wdth 85-90, wght 700, `font-variant-numeric: tabular-nums`. It replaces the v1 mono: chords are lead-sheet text, not code.
2. **UI copy: Instrument Sans** 400-700 for explanations, clash guidance, how-to-play and button labels.
3. `--font-mono` is kept as an alias of Archivo so older rules keep working.
4. **Accidentals and extensions:** plain ASCII `#` and `b`, or `ø` (`F#m7`, `Db7#11`, `Eø7`). The condensed width lets `Db7#11` fit an 86px mobile bar slot without truncation; below 360px chord names shrink and may wrap.

---

## 4. Shape

Rectangles, not pills, for slots, keys and buttons (radius 2-4px, 6px max on modals). Pills only for style chips and status tags, so "choose one" reads differently from "press". Hairlines are 1px. The bar slots are the memorable object: big chord names, flat colour when filled.

## 5. Brand mark, icons and badges

- **Logo and app icon (`assets/brand/`):** four bars on bottle green. Bar 1 saffron with a lock dot, bar 3 vermilion (the peak), bars 2 and 4 bone. `favicon.svg` and `logo.svg` are the same mark; the wordmark is live HTML because an SVG in `<img>` cannot load Archivo.
- **UI icons (`assets/icons/`):** 24x24 grid, rounded stroke in `currentColor`, minimal geometric silhouettes.
- **Badges (`assets/badges/`):** flat enamel pins with one silhouette each (diamond, arch, circle, hexagon, 8-point star, squircle, radio slab, shield), tier-colour rim, dark disc, one glyph. SVG sources are the master; the 512px masters and `web/` 132px PNGs are rendered from them. They must stay distinct at 32px (share card) and 64px (trophy case).
- **Share image (`og-image.jpg`):** headline plus four bar slots with tier tags. Re-export from the PNG master if the art changes.
