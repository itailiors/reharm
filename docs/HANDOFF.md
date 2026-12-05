# REHARM — Handoff (2026-12-05)

## Goal
Production REHARM daily web game (Vite + vanilla TS + Tone.js), built from `design/` and `assets/`. Live at https://itailiors.github.io/reharm/. Commands and conventions: see CLAUDE.md.

## Done
- b648af9 full build; deploy via GitHub Pages Actions (every push to main).
- Playtest, share-card and asset-audit fixes (0418492, c47f978, e8a3596, 25875a0, 73f84da).
- #1 PR check in CI; #2 Reharm Daily bridge (daily:v1:reharm record, bridge bar, next card); #3 puzzles roll over at local midnight.
- #4 Reharm Lab move chip in the score reveal; #5 sampled keys/melody sounds, chord play styles, MIDI download.
- 19dad8d blind-playtest fixes; a64d57c chord style no longer wipes clash fix chips.
- #6 SEO (canonical, sitemap, noscript intro, docs/SEO.md); #7 Pages actions on Node 24 majors; 17bbe8f project CLAUDE.md.
- #8 (037a9cd) melody bank 33 -> 66, launch days 1-33 frozen so existing share links and streaks stay valid.

## In progress
Nothing. Working tree clean; no open PRs.

## Next 3 steps
1. Search Console: verify the URL-prefix property and submit sitemap.xml (Itai; see docs/SEO.md).
2. Tune the percentile curve once there is real player data.
3. Playtest leftovers (product calls): jazz-jargon score reasons, unlabelled 4 dots on bar cards, chord names truncating at 320px, gap above the drawer on tall phones.

## Decisions and why
- Vanilla TS over React: smallest bundle for mobile Safari.
- Rarity = tier base + device kinds (cap 6) + chain bonus - penalties; salad scores 0. Loop wrap counts for devices.
- Percentile is a fixed curve (no backend).
- Puzzle #1 = 2026-11-25 (EPOCH_ISO). Bank entries 1-33 must never change order or content; append only.
- Queued chord commit runs inside the barline scheduleRepeat with a Draw + setTimeout backstop (a separate scheduleOnce never fired).

## Gotchas
- Tone.Draw drops callbacks >250 ms late when rAF is throttled; keep the backstop for one-shot visuals.
- Share codec: `#`->`s` only when not closing sus; roots always flat-spelled.
- `renderOled` replaces `#oled-screen` children; query `.playhead-beam`, not the id.
- `.bar-slot[data-slot-state=empty]` overrides the selected ring in prototype CSS; fixed in app.css.
- og:image rewrite matches the exact `<meta property="og:image" content="og-image.jpg" />` line; keep it.
- `vite.config.ts` is outside tsconfig include; IDE noise only.
- Parked: real-iPhone test with the silent switch on (no device available).
- Dev preview: `.claude/launch.json` "reharm-dev", port 5173.
