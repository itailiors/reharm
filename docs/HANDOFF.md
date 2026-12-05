# REHARM — Handoff (2026-12-05)

## Goal
Production REHARM daily web game (Vite + vanilla TS + Tone.js). Live at https://itailiors.github.io/reharm/. Commands and conventions: see CLAUDE.md. Visual direction: see DESIGN.md (v2 "Pressing plant") and PRODUCT.md.

## Done
- Build, SEO, Daily bridge, Lab chip, sampled sounds, 66-puzzle melody bank: see git log (#1-#9).
- v2 redesign pilot (this PR): bottle-green/bone/vermilion tokens, Archivo + Instrument Sans, flat hardware (no glow, bevel, grain), sentence-case labels, bridge strip and Daily card on Reharm tokens.
- New art rendered from SVG: mark/favicon/icons, 8 enamel-pin badges (one silhouette each), og-image.
- Pilot for the wider "make the apps look less AI-generated" push; Reharm Lab Dailys, Mend, ChordTrench, StepWise are next.

## In progress
Nothing. Not yet looked at with v2: share modal, how-to modal, receiver spoiler-safe mode, desktop reveal and receiver.

## Next 3 steps
1. Itai: look at the live site on a phone; say if the bone/vermilion look is right before the other four games copy it.
2. Update design/tokens.json, brand-bible.md, ux-spec.md and design/preview/ (still describe v1), then restyle the remaining screens above.
3. Search Console: verify the property and submit sitemap.xml (docs/SEO.md). Then tune the percentile curve with real data.

## Decisions and why
- Replace, not polish: the v1 look matched common AI-default tells (charcoal + amber glow, Space Grotesk, mono caps labels).
- Reharm owns bottle green and vermilion; The Woodshed owns cobalt/cream, BandOfMe owns brass/espresso.
- Wordmark is live HTML, not in the logo SVG: an SVG in an img tag cannot load web fonts.
- The Daily bridge strip now follows Reharm tokens; the other Daily games share it and must match when redesigned.

## Gotchas
- Art is generated: no scripts are kept in the repo. To change a badge, edit its SVG in assets/badges and re-export the 512 master and web/132 PNG (Playwright + system Edge worked; the bundled Chromium would not launch).
- Playtest leftovers still open: jazz-jargon score reasons, unlabelled beat dots on bar cards, chord names truncating at 320px, gap above the drawer on tall phones.
- `renderOled` replaces `#oled-screen` children; query `.playhead-beam`, not the id. Tone.Draw drops callbacks >250 ms late when rAF is throttled.
- Parked: real-iPhone test with the silent switch on (no device).
- Dev preview: `.claude/launch.json` "reharm-dev", port 5173.
