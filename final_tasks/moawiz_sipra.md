# Final Task — Muhammad Moawiz Sipra (BSDSF24A036)

## Task

**Run the frontend and Group 07's backend together for real, check every record flow end to end, and write up the results.**

## Why

Your backend records API (`/api/v1/game-records`) and the frontend API client are merged, and all of their tests pass. But those tests use mocked requests. No one has started the backend against a real MongoDB database with the frontend pointed at it. D5 task **I6 (Verify Integration and Resolve Issues)** promises this check, and the evaluator may ask to see it.

Branch: `sipra/live-integration`

## Steps

### 1. Get the full backend from a fresh clone

Only `backend.zip` and your compatibility files are committed. Unzip the rest **without overwriting** the committed files:

```bash
git checkout main && git pull
git checkout -b sipra/live-integration
unzip -n backend.zip        # -n = never overwrite; keeps the committed game-records files and backend/.env.example
cd backend && npm install
```

### 2. Create a database and backend env file

1. Create a free MongoDB Atlas cluster (or use `mongodb://localhost:27017` if you have MongoDB installed locally).
2. In Atlas, under Network Access, allow your IP.
3. Create `backend/.env.local` (**never commit it**):

```
MONGODB_URI=<your connection string>
MONGODB_DB=tictactoe_dev
APP_ENV=development
SESSION_SECRET=<any long random string>
CORS_ORIGIN=http://localhost:5173
```

4. Run `npm run dev` inside `backend/` (it serves on http://localhost:3000).

### 3. Backend checks with curl

Save the output of each command for your report.

```bash
curl -s http://localhost:3000/api/v1/health
curl -s http://localhost:3000/api/v1/game-records
curl -s http://localhost:3000/api/v1/game-records/stats

# POST a valid record (3x3, X wins on the top row)
curl -s -i -X POST http://localhost:3000/api/v1/game-records \
  -H 'Content-Type: application/json' -H 'Idempotency-Key: test-key-1' \
  -d '{"id":"test-1","idempotencyKey":"test-key-1","boardSize":3,"mode":"friend","result":"win","winner":"X","humanSymbol":"X","aiSymbol":null,"completedAt":"2026-12-31T10:00:00.000Z","moves":[{"index":0,"row":0,"col":0,"symbol":"X"},{"index":3,"row":1,"col":0,"symbol":"O"},{"index":1,"row":0,"col":1,"symbol":"X"},{"index":4,"row":1,"col":1,"symbol":"O"},{"index":2,"row":0,"col":2,"symbol":"X"}]}'
```

If the record shape is rejected, compare it with `backend/src/lib/records/schema.ts` and `src/domain/types.ts` and fix the curl body, not the schema.

Expected results to confirm:
- [ ] health returns `success: true`
- [ ] first POST returns **201**
- [ ] the same POST again returns **200** with the same record (no duplicate in the DB)
- [ ] a broken body (e.g. `"boardSize":5`) returns 400 with `VALIDATION_ERROR`
- [ ] a POST without the `Idempotency-Key` header is rejected
- [ ] GET lists records newest first; `/stats` counts match
- [ ] CORS preflight works:
  `curl -s -i -X OPTIONS http://localhost:3000/api/v1/game-records -H 'Origin: http://localhost:5173' -H 'Access-Control-Request-Method: POST' -H 'Access-Control-Request-Headers: Content-Type, Idempotency-Key'`
  → 204 with `Access-Control-Allow-Origin: http://localhost:5173`

### 4. Frontend pointed at the backend

In the project root create `.env.local` (**never commit**):

```
VITE_API_URL=http://localhost:3000/api/v1
```

Run `npm run dev` in the root (http://localhost:5173), then check:

- [ ] Play and finish one friend game and one AI game (one 3x3, one 4x4). Both appear in History, are stored in MongoDB (`GET /game-records`), and are counted in Statistics.
- [ ] The browser Network tab shows exactly **one** POST per finished game (React StrictMode must not send two).
- [ ] Refresh the page during a game: the game is restored. Refresh after a win: no second POST.
- [ ] **Offline flow:** DevTools → Network → Offline. Finish a game. The header shows Offline and "Pending sync: 1", and History shows "Pending sync". Switch back to Online. The record is sent once, the pending count goes to 0, and there is no duplicate in the DB.
- [ ] **Backend down:** stop the backend server. History shows "Showing locally cached history." and the app still works. Start it again. Everything syncs.
- [ ] Remove `VITE_API_URL` (local-only mode). The app works and the Network tab shows no backend calls.

### 5. Fix or report

If something fails, fix it only inside your own files (`src/services/apiClient.ts`, `src/hooks/useGamePersistence.ts`, `backend/src/lib/records/*`, `backend/src/app/api/v1/game-records/*`, `backend/src/lib/api/cors.ts`) and add a test for the bug. Report anything outside those files to the coordinator.

## Files to add or change

- **Add** `integration_assignments/muhammad_moawiz_sipra_live_integration_report.md`. It should contain: date, environment (Atlas or local Mongo, Node version), every checklist item above marked pass/fail, the curl outputs (**hide the connection string**), screenshots or a short note for the offline flow, and any bugs found and fixed.
- Code fixes only if a check fails.

## Done when

- Every checkbox above is ticked, or marked failed with the reason written down.
- The report is committed. No `.env.local` and no secrets are in the PR.
- `npm test`, `npx tsc --noEmit`, `npm run build` pass in the root, and `npm test` passes in `backend/`.
- PR opened into `main` and the completion report posted.

## Completion report (post in group chat)

PR link · pass/fail count · bugs found/fixed · can Monday's demo use the live backend? (yes/no + why)
