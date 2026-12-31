# Final Task — Musab Tahir (BSDSF24A015)

## Task

**Make D5 match the integration we actually built, and write the step-by-step demo script for Monday.**

## Why

D5 (`Deliverables/SE_Deliverable_D5_Group_05.pdf`) promises endpoints and field names that the code doesn't use. An evaluator comparing D5 with the code will notice.

| D5 says | What the code actually does |
|---|---|
| `POST /games` | `POST /api/v1/game-records` (header `Idempotency-Key` required) |
| `GET /games` | `GET /api/v1/game-records` → `{ success: true, data: { records: [...] } }` |
| `GET /stats` | `GET /api/v1/game-records/stats`. The frontend Statistics screen calculates its numbers itself from history (`domain/statistics.ts`), so it works offline. |
| Field mapping `idempotencyKey→request_id`, `boardSize→grid_size`, `mode→game_mode`, `result→outcome`, `winner→winner_symbol`, `completedAt→created_at` | **No mapping.** The backend stores the frontend `GameRecord` fields under the same names (see `backend/src/models/GameRecord.ts` and `backend/src/lib/records/schema.ts`). |
| Duplicate returns 409 | First save → **201**, duplicate → **200** with the existing record. The client also still treats 409 as saved. |

Reason for the change (put this in the document): Group 07's backend is a full online platform that only stores 3x3 online games. Rather than change their existing routes, we **added** separate record routes that accept our `GameRecord` exactly as it is (3x3/4x4, friend/AI). That removed the need for a field-mapping layer and left their routes untouched.

Branch: `musab/d5-reconcile-demo`

## Steps

### 1. D5 changelog

- If an editable D5 source exists (ask the coordinator; only the PDF is committed), update the Annex "Backend API Endpoints", "Field Mapping" and "Expected API Behaviour" sections, and add a changelog row:
  `V2 | 2027-01-0X | Endpoints changed to /api/v1/game-records(+/stats); field mapping removed; duplicate returns 200 — reason: additive compatibility API`.
- If there is no editable source, write `Deliverables/SE_Deliverable_D5_Group_05_Addendum.md` (and export it as a PDF) with the table above, the reason, and the changelog row. Do **not** edit the original PDF.
- Check each claim against the code files named above before writing it.

### 2. Demo script

Create `final_tasks/DEMO_SCRIPT.md`: a numbered script for about 10 minutes that any member can follow on Monday. It must work **with or without** the backend (Moawiz will say whether the live backend works):

1. `npm install && npm run dev` (and the backend, if live)
2. Setup screen: friend/AI, 3x3/4x4, X/O, board preview
3. Friend game: win on a diagonal (show the winning line), then try clicking a taken cell (shows a notice)
4. AI game on 4x4: "AI is thinking", blocked input, AI plays a legal move
5. Restart with confirmation; refresh mid-game to show the session is restored
6. History filters plus Statistics win rate; the offline demo (DevTools Offline → pending → back online → synced)
7. `npm test` (151 tests) + `npm run test:coverage`
8. Where each deliverable is (D1–D6)

For each step, say who presents it. Add a "likely evaluator questions" section with short answers: why minimax on 3x3 but depth-limited on 4x4, how duplicate saves are prevented (idempotency key + `resultRecorded`), what happens offline, how the reducer ignores an AI move that arrives after a restart (`aiToken`).

### 3. Rehearse

Run the script once yourself, start to finish, on a fresh clone. Fix the script wherever reality differs.

## Files to add or change

- `Deliverables/SE_Deliverable_D5_Group_05_Addendum.md` (+ `.pdf`), or an updated D5 source and PDF
- `final_tasks/DEMO_SCRIPT.md`
- No code changes. Report code problems to the coordinator.

## Done when

- Every statement in the addendum matches the code.
- The demo script was rehearsed once from a fresh clone.
- PR opened into `main` and the completion report posted.

## Completion report (post in group chat)

PR link · addendum done (Y/N) · demo rehearsed, duration · problems found during rehearsal
