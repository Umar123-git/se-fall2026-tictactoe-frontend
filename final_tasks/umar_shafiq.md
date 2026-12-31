# Final Task — Muhammad Umar Shafiq (BSDSF24A050)

## Task

**Check by hand that the app works on every screen size and with keyboard only, and fix any layout or accessibility problems in the styles.**

## Why

Acceptance item #6 of your integration assignment (360–1920 px with no horizontal scroll; every control reachable by keyboard with a visible focus outline) and D3's usability/accessibility requirements (NFR-USE-01/02, NFR-ACC-01, which you wrote) are not covered by any automated test. Only a manual pass can confirm them.

Branch: `umar/ui-verification`

## Steps

```bash
git checkout main && git pull
git checkout -b umar/ui-verification
npm install
npm run dev          # http://localhost:5173 (no backend needed)
```

### 1. Screen widths

In Chrome DevTools → Toggle device toolbar, check widths **360, 768, 1024, 1920 px**. On each width open: Setup, Game 3x3, Game 4x4, a finished game (win banner and winning line), History (with at least 3 games), Statistics.

- [ ] No horizontal scrollbar on any screen
- [ ] The 4x4 board fits at 360 px and cells are still easy to tap
- [ ] Header navigation doesn't overflow or overlap; the Online/Offline label is visible
- [ ] The restart/cancel confirmation and notices don't cover the board

### 2. Keyboard only (unplug or ignore the mouse)

- [ ] Tab reaches every control on every screen in a sensible order
- [ ] The focus outline is always visible
- [ ] Enter/Space places a mark on a board cell, starts a game and confirms a restart
- [ ] The restart/cancel confirmation moves focus to its buttons and returns focus after it closes
- [ ] History and Statistics filters can be changed with the keyboard

### 3. Not colour-only, and contrast

- [ ] Active player, winning line, Online/Offline and "Pending sync" all have **text**, not just colour
- [ ] Run Lighthouse → Accessibility on the Setup and Game pages, and note the scores. Fix any contrast failures.
- [ ] Optional: turn on a screen reader (NVDA / Orca / VoiceOver) and check that a cell reads as "row 1, column 2, empty" or similar.

### 4. Fix

Fix problems in **your files only**: `src/styles.css`, `src/components/layout/*`, `src/components/ui/*`, `src/views/SetupView.tsx`, `src/App.tsx`. If the problem is inside Musab's game components (`src/components/game/*.module.css`) or Abdullah Rashid's views, tell them and the coordinator rather than editing their files.

## Files to add or change

- **Add** `integration_assignments/muhammad_umar_shafiq_ui_verification.md`: the checklist above with pass/fail, the screen widths tested, the browser, Lighthouse scores, and a list of fixes. Add 2–4 screenshots (e.g. 360 px and 1920 px game screens) under `integration_assignments/screenshots/`. The evaluator can use these.
- Style/markup fixes in your own files, if needed.

## Done when

- Every check passes, or failures are written down with the reason and a fix.
- Existing tests still pass (`npm test`), plus `npx tsc --noEmit` and `npm run build`.
- PR opened into `main` and the completion report posted.

## Completion report (post in group chat)

PR link · widths tested · Lighthouse accessibility scores · issues fixed · issues handed to others
