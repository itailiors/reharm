# REHARM

Daily chord-reharmonisation web game. Vite + vanilla TypeScript + Tone.js, zero backend. Live at
https://itailiors.github.io/reharm/ (repo `itailiors/reharm`); every push to `main` runs the check and deploys `dist/`.
Read `docs/HANDOFF.md` for current state.

## Commands

- `npm run dev`: dev server.
- `npm run check`: typecheck + Vitest + production build.
- `npm test` / `npm run typecheck`: the parts on their own.

## Conventions

- `design/` is the visual source of truth (tokens, ux-spec, motion-spec). Change the code to match it, not the reverse.
- `styles.css` is the verbatim prototype CSS; put new rules in `app.css`, token-only.
- `SITE_URL` makes og:image/og:url absolute in CI; local builds stay relative.
- If the share-card art changes, re-export `og-image.jpg` from the PNG master.
- Audio: iOS needs a user-gesture unlock (`src/audio/engine.ts`); changes there need a real-device or in-app-browser check.

## Definition of done

- `npm run check` passes (tsc, all tests, vite build). Report the test count.
- UI change: look at it in the browser at 390x844 and 1280x800.
