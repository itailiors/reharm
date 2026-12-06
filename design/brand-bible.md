# REHARM: Brand Identity & Art Direction (v2, "Pressing plant")

> **Tagline:** *Four bars. One melody. Endless harmony.*
> **Thesis:** A jazz label's record sleeve and test-pressing sheet. Flat ink on bottle-green stock, hard-edged colour blocks, one hot signal colour, type doing the heavy lifting. `DESIGN.md` is the short brief; `tokens.css` is the runtime source of every value below.

v1 ("tactile studio hardware x NYT Games": charcoal, amber glow, bevelled keycaps, Space Grotesk / Jakarta / JetBrains Mono) is retired. It matched common AI-default tells. Do not polish it back in.

---

## 1. Visual philosophy

1. **Flat print, not hardware.** No gradients, glows, bevels, grain or glass. Depth is one hard offset "print" shadow (`6px 6px 0`) on modals and the primary button, plus a 2px flat lip on keys.
2. **One signal colour.** Vermilion marks selection, the playhead, the queued bar and active piano keys. Never a fill for large areas.
3. **Type carries it.** Big chord names in the bar slots are the memorable object. Sentence-case labels; no tracked all-caps eyebrows, no middle-dot meta strings, no numbered section markers ("Root", not "1 · Root Note").
4. **Rectangles for things you press, pills for things you read.** Slots, keys and buttons use 2-4px radii. Pills only for style chips and status tags.
5. **Warm feedback, not alarms.** A clash is a quiet warm-red slot with a plain-English tip, never a "WRONG" state.
6. **Colour + shape + label.** Every tier and bar state pairs its colour with a glyph or border pattern.

---

## 2. Colour

### 2.1 Dark "Bottle" (default)

| Role | Token | Hex | Usage |
| :--- | :--- | :--- | :--- |
| Canvas | `--bg-canvas` | `#0D1F1B` | Bottle-green stock |
| Surface | `--bg-surface` | `#132A25` | Cards, drawer, modals |
| Elevated | `--bg-elevated` | `#1B3731` | Keys, chips, buttons |
| Well | `--bg-well` | `#08130F` | Melody timeline, meter tracks |
| Border subtle / strong | `--border-subtle` / `--border-strong` | `#264840` / `#4A7468` | Hairlines / focus and hover |
| Ink | `--text-primary` | `#F0EADB` | Bone |
| Ink secondary | `--text-secondary` | `#BCC8BF` | Subtitles |
| Ink muted | `--text-muted` | `#8FA699` | Bar numbers, hints |
| Signal | `--accent-primary` | `#FF5A36` | Vermilion: selection, playhead, queued |
| Primary button | `--accent-primary-solid-bg` / `-ink` | `#F0EADB` / `#0D1F1B` | Bone fill, green ink, with the offset shadow |
| Anchor | `--accent-brass` | `#E9C46A` | Saffron-brass: locked bar 1 |

### 2.2 Light "Celadon"

| Role | Token | Hex |
| :--- | :--- | :--- |
| Canvas / surface | `--bg-canvas` / `--bg-surface` | `#DDE8DC` / `#F3F7F0` |
| Elevated / well | `--bg-elevated` / `--bg-well` | `#CFDDCF` / `#C3D4C5` |
| Ink / secondary / muted | `--text-*` | `#0D1F1B` / `#33473F` / `#4A6157` |
| Signal | `--accent-primary` | `#C23A19` |
| Primary button | solid bg / ink | `#0D1F1B` / `#F0EADB` (inverted) |
| Anchor | `--accent-brass` on `#F6EDCB` | `#6B5410` |

### 2.3 Spice tiers

| Tier | Name | Glyph | Dark fg | Light fg | Meaning |
| :---: | :--- | :---: | :--- | :--- | :--- |
| 1 | Radio Safe | ● | `#8FD6AE` mint | `#0B5C3A` | Diatonic triads, clean pop moves |
| 2 | Jazz Standard | ◆ | `#F2C14E` saffron | `#7A4F00` | Sevenths, ii-V, secondary dominants |
| 3 | Modal Interchange | ◐ | `#A9B8FF` periwinkle | `#3B4BB8` | Borrowed bVI, iv, bIII |
| 4 | Deep Reharm | ▲ | `#FF7AA8` pink | `#B3154F` | Tritone sub, backdoor, chromatic mediant, #11 |

Each tier also has `-bg` (13-15% alpha tint), `-border` (45-50% alpha) and `-solid-ink` tokens in `tokens.css`.

### 2.4 Bar and feedback states

| State | Cue | Dark fg / bg / border |
| :--- | :--- | :--- |
| Anchored | Saffron lock dot, `--accent-brass-bg` | `#E9C46A` / `#1A2A1E` / `#86733A` |
| Queued | Dashed vermilion ring that steps with the beat (no glow pulse) | `#FF7452` / `rgba(255,90,54,.16)` / `#FF5A36` |
| Legal snap | Brief mint edge flash | `#8FE0A8` / `rgba(143,224,168,.14)` / `rgba(143,224,168,.5)` |
| Clash | Horizontal shake, warm tip | `#FFB9A8` / `#34160F` / `#FF6A4D` |
| Consonant helper | 6px mint dot, no glow | `#8FD6AE` |

### 2.5 Contrast

The v1 ratio table is withdrawn: it was computed for the amber/charcoal palette. Re-run the WCAG check on the v2 pairs (text on surface/elevated, tier fg on blended tint, vermilion on well) before the next design change. Targets stay at 4.5:1 for text and 3:1 for UI graphics.

---

## 3. Typography

```html
<link href="https://fonts.googleapis.com/css2?family=Archivo:wdth,wght@85..125,400..800&family=Instrument+Sans:wght@400..700&display=swap" rel="stylesheet" />
```

1. **Archivo, display and data (variable width and weight).**
   - Wordmark and score: wdth 112-125, wght 800, tight tracking.
   - Chord symbols and readouts (`CMaj7`, `Db7#11`, `96 BPM`, `46/50`): wdth 85-90, wght 700, `font-variant-numeric: tabular-nums`. Chords are lead-sheet text, not code, so there is no monospace. The narrow width keeps `Db7#11` inside an 86px mobile slot.
2. **Instrument Sans, UI copy (400-700).** Clash tips, how-to text, button labels at 13-17px.

Accidentals: plain ASCII `#` and `b`, and `ø` for half-diminished (`F#m7`, `Eø7`).

---

## 4. Brand mark, icons and badges

- **Mark (`assets/brand/`):** four bars on bottle green. Bar 1 saffron with a lock dot, bar 3 vermilion (the peak), bars 2 and 4 bone. `favicon.svg` and `logo.svg` are the same mark. The wordmark is live HTML because an SVG in an `<img>` cannot load Archivo.
- **Icons (`assets/icons/`):** 24x24 grid, 1.75px stroke, `currentColor`.
- **Badges (`assets/badges/`):** flat enamel pins, one silhouette each (diamond, arch, circle, hexagon, 8-point star, squircle, radio slab, shield), tier-colour rim, dark disc, one glyph. SVG is the source; the 512 masters and the 132px `web/` PNGs are rendered from it.
- **og-image:** headline plus four bar slots with tier tags. Re-export `og-image.jpg` from the PNG master when the art changes.
