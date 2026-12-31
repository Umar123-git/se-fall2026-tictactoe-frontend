# Final Task — Abdullah Rashid (BSDSF24A007)

## Task

**Rewrite `README.md` and `PHASES.md` so they describe the finished, playable app.**

## Why

The README is the first thing the evaluator opens, and right now it says the app doesn't exist:

- "The engine is done. The interface is not written yet."
- "`npm run build` fails … `src/main.tsx` does not exist yet"
- "There is no screen to open in a browser"
- "103 unit tests" (the real number is **151**)
- Phases 6–9 marked "Not started"; Known limitations says "No user interface yet"

`PHASES.md` has the same outdated status.

Branch: `rashid/docs-final`

## Steps

```bash
git checkout main && git pull
git checkout -b rashid/docs-final
npm install
npm test && npm run test:coverage && npx tsc --noEmit && npm run build
```

Use the **real numbers** these commands print. Don't copy numbers from this file.

### README.md: update these sections

1. **Current status**: phases 1–9 Done. Phase 10 "Verification and documentation" is Done or In progress, depending on what Moawiz and Umar report. Replace the "What this means in practice" bullets with the current truth (build works, app is playable).
2. **How to run**: add `npm run dev` → http://localhost:5173 and `npm run build`. Add an "Optional backend" subsection: copy `.env.example` to `.env.local`, set `VITE_API_URL=http://localhost:3000/api/v1`, and run the backend from `backend/` (`unzip -n backend.zip`, `npm install`, `backend/.env.local` with `MONGODB_URI` and `CORS_ORIGIN`, `npm run dev`). Without `VITE_API_URL` everything is stored in the browser.
3. **Project layout**: add `src/App.tsx`, `src/main.tsx`, `src/views/` (Setup, Game, History, Statistics), `src/components/{layout,ui,game}/`, `src/styles.css`, `backend/` compatibility files, `integration_assignments/`, `final_tasks/`.
4. **How the pieces fit**: remove "The views that connect these pieces are the remaining work". Add how `App.tsx` + `useGamePersistence` restore the session, submit each finished game once, and sync pending games when back online.
5. **Testing**: the real test count, the coverage table from `npm run test:coverage`, and the backend `npm test` count (run inside `backend/` after `unzip -n backend.zip && npm install`).
6. **Backend integration**: a short section on the endpoints `/api/v1/game-records`, `/game-records/stats` and `/health`. Link to Musab's D5 addendum and Moawiz's live-integration report once they exist.
7. **Who built what**: a table of member → screens/modules (from `integration_assignments/INTEGRATION_COORDINATION.md` section 4).
8. **Known limitations**: remove "No user interface yet". Keep the 4x4 AI depth limit, localStorage, and no-auth items. Add: the backend records API is public with no authentication (course scope), and the score strip loads history once when the game screen opens.

### PHASES.md

Mark phases 6–9 Done with one line each on what was delivered and which PR (#2 shell/setup, #3 game/AI, #4 history/statistics, `f845fa3` backend records + persistence hook). Phase 10 matches the README.

### Check

- Every command in the README works when copy-pasted on a fresh clone.
- Every link in the README opens.

## Files to change

- `README.md`, `PHASES.md` only.

## Done when

- No sentence in either file contradicts the code.
- All numbers come from real command output on today's `main`.
- PR opened into `main` and the completion report posted. If Moawiz's or Musab's reports land after your PR, open a small follow-up PR to add the links.

## Completion report (post in group chat)

PR link · test count and coverage numbers used · sections changed
