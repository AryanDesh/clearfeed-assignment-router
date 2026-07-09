# Support Ticket Auto-Assignment — Technical Design (Stage 2)

Implements the Stage-1 PRD as approved. One deployable: a Next.js (App Router) app serving both the UI and the API, backed by PostgreSQL via Drizzle. TypeScript throughout; zod validates inputs; Luxon handles timezones; Vitest runs tests. **No background jobs, queues, or websockets** — every state transition happens inside a request, which keeps the system inspectable and the trial reviewable.

*Why this stack:* one repo and one process to run locally (the brief's bar); Postgres over SQLite specifically for row locking, which the concurrency design below depends on; Drizzle over a heavier ORM because the two mechanisms the DB must own — the partial unique index below and `FOR UPDATE` row locking — are first-class in it (schema-declared index, `sql` fragments inside typed queries) rather than raw-SQL escape hatches; Luxon because availability math is IANA-timezone math and hand-rolling DST is how this project fails.

*Local setup:* `docker compose up` (Postgres) → `npm run db:setup` (migrate + seed the two demo companies) → `npm run dev`. Full instructions ship with the Stage-3 README.

## 1. Data model

Four tables (Drizzle schema; `drizzle-kit` generates the SQL migrations from it). Times inside a shift rule are stored as **minutes since local midnight** in the agent's own timezone — the PRD's "wall-clock wins" decision made literal: a 9-to-5 is stored as 540–1020 regardless of DST. (Foreign-key and default noise trimmed from the sketch.)

```ts
export const assignmentStatus = pgEnum("assignment_status", ["OPEN", "CLOSED"]);
export const reasonCode = pgEnum("reason_code",
  ["LEAST_LOADED", "OVER_CAPACITY", "NO_ONE_ON_SHIFT", "NO_SCHEDULES"]);

export const companies = pgTable("companies", {
  id: text().primaryKey().$defaultFn(createId),
  name: text().notNull(),
});

export const agents = pgTable("agents", {
  id: text().primaryKey().$defaultFn(createId),
  companyId: text().notNull().references(() => companies.id),
  name: text().notNull(),
  timezone: text().notNull(),                      // IANA id, validated against Luxon at the edge
  capacity: integer().notNull().default(5),        // 0 = opted out of assignment
  active: boolean().notNull().default(true),
  activatedAt: timestamp().notNull().defaultNow(), // reset whenever active flips true; rate window clips here (B7/B8)
  createdAt: timestamp().notNull().defaultNow(),
}, (t) => [index().on(t.companyId)]);

export const shiftRules = pgTable("shift_rules", {
  id: text().primaryKey().$defaultFn(createId),
  agentId: text().notNull().references(() => agents.id, { onDelete: "cascade" }),
  weekday: integer().notNull(),  // 0 = Monday … 6 = Sunday, in the agent's local week
  startMin: integer().notNull(), // 0..1439, minutes since local midnight
  endMin: integer().notNull(),   // endMin < startMin wraps past midnight (start == end is rejected at validation)
}, (t) => [index().on(t.agentId)]);

export const assignments = pgTable("assignments", {
  id: text().primaryKey().$defaultFn(createId),
  companyId: text().notNull(),
  ticketId: text().notNull(),
  agentId: text().notNull(),
  status: assignmentStatus().notNull(),
  reasonCode: reasonCode().notNull(),
  explanation: jsonb().$type<Explanation>().notNull(), // { sentence, passedOver: { offShift, atCapacity, higherLoad, tieBroken, ... }, nextAvailableAt? }
  createdAt: timestamp().notNull().defaultNow(),
  closedAt: timestamp(),
}, (t) => [
  index().on(t.companyId, t.agentId, t.status),
  index().on(t.companyId, t.createdAt),
  // idempotency, declared in the schema itself: at most one OPEN row per ticket
  uniqueIndex("assignments_open_ticket_key")
    .on(t.companyId, t.ticketId)
    .where(sql`${t.status} = 'OPEN'`),
]);
```

Two structural decisions:

- **Idempotency lives in the database**, not application code: the partial unique index `UNIQUE (company_id, ticket_id) WHERE status = 'OPEN'` means at most one open assignment per ticket. It's declared directly in the schema above and lands in the generated migration — half the reason for choosing Drizzle, since most ORMs can't express partial indexes and force a hand-edited raw-SQL migration. Reopen semantics fall out for free: closing releases the constraint, a later assign creates a fresh row, history keeps both.
- **`explanation` is a snapshot column**, written at decision time and never recomputed (PRD §5.6) — the answer to "why Priya, last Tuesday?" survives any roster edit. For `NO_ONE_ON_SHIFT` it includes `nextAvailableAt`, so the ETA the caller was promised is also the ETA the log shows later (G2).
- No Ticket table: a ticket is just the `ticketId` string on its assignments (PRD §2).

## 2. The decision engine

All assignment logic is one **pure function** — no I/O, clock injected:

```ts
decide(input: {
  agents: (Agent & { rules: ShiftRule[] })[],  // active agents of the company
  openLoad: Map<agentId, number>,
  recent:   Map<agentId, { assigned: number; scheduledHours: number }>, // trailing 7d, clipped at activatedAt (covers both creation and re-activation)
  lastAssignedAt: Map<agentId, DateTime | null>,
  now: DateTime,
}): { agentId: string; reasonCode: Reason; explanation: Explanation; nextAvailableAt?: DateTime } | { refusal: true }
```

Evaluation order, mirroring PRD §5.5:

1. **Assignable pool** = capacity > 0 (callers pass only active agents). Empty → refusal.
2. **On-shift check** per agent: convert `now` to the agent's zone with Luxon, get local weekday + minute, test each rule — including yesterday's rules whose `endMin < startMin` wrap into today. Start inclusive, end exclusive (scenario C7).
3. **Tier selection:** on-shift under capacity → on-shift (all at/over capacity) → nobody on shift: scan each agent's rule set day-by-day up to 14 days for the earliest next shift start, pick the soonest → no shift found in horizon → fairness over all assignable.
4. **Fairness chain inside the tier:** fewest open → lowest `assigned / max(scheduledHours, 1)` → least recently assigned (never-assigned sorts first) → `createdAt, id` for determinism. Before the chain runs in tier 3's tie group or tier 4's pool, under-capacity agents are preferred — PRD §5.4's capacity gate holds in every tier, and the chain covers the whole pool only when everyone in it is at/over capacity (A11).

The engine takes ~50 agents × 14 days worst case — microseconds; no pre-computation or caching is justified at trial scale (PRD §6).

DST is delegated: Luxon resolves nonexistent local times (spring-forward) forward to the next valid instant and ambiguous times (fall-back) to the first offset. We test the behavior (C2, C3) rather than re-implement it.

## 3. Concurrency

The assign endpoint wraps selection + insert in **one transaction**:

```
BEGIN;
SELECT id FROM agents WHERE company_id = $1 FOR UPDATE;   -- serialize per company
-- read open loads + 7-day stats, run decide(), INSERT the assignment
COMMIT;
```

Locking the company's agent rows serializes concurrent assigns *within* a company, so a 10-call burst lands 4/3/3, not 10 on the least-loaded snapshot (E1). Companies don't contend with each other. In Drizzle this is `db.transaction` with a `FOR UPDATE` select — a typed query, not an escape hatch. The same-ticket race (E2) needs no locking at all: the partial unique index rejects the second insert, and the loser re-reads and returns the winner's row — both callers see the same owner. Close uses a single `UPDATE … WHERE status = 'OPEN'`, so an assign/close race can't drive load negative (E3).

## 4. API contract

All under `/api`. zod rejects bad shapes with 400 + field-level errors (I1, I2).

| Endpoint | Behavior |
| --- | --- |
| `GET /companies` | Company list for the UI selector (companies are seed-only; this is read, not CRUD) |
| `POST /companies/:cid/tickets/:tid/assign` | 200 `{ agent, reasonCode, explanation }`; `NO_ONE_ON_SHIFT` responses additionally carry `nextAvailableAt` (the assignee's shift start — owner + ETA is contract, PRD §4). Idempotent: open ticket → same owner, no new row, `idempotentReplay: true` in the response. 404 unknown company · 422 `{ error: "NO_ASSIGNABLE_AGENTS" }` — the only refusal |
| `POST /companies/:cid/tickets/:tid/close` | 200 and load decrements; already-closed → 200 no-op; never-assigned → 404 |
| `GET /companies/:cid/agents` · `POST` · `PATCH /companies/:cid/agents/:aid` | Roster CRUD (name, timezone, capacity, active). Flipping `active` to true resets `activatedAt` |
| `PUT /companies/:cid/agents/:aid/schedule` | Replace-set: the full rule list swaps atomically in one transaction (I3) |
| `GET /companies/:cid/assignments` | Log, newest first, with stored explanations |
| `GET /companies/:cid/coverage?tz=Europe/Berlin` | 7 × 48 grid (30-min slots) of on-shift counts for the current week — concrete dates, not an abstract week, so DST days render truthfully — computed in the requested display timezone |

Every route is nested under `/companies/:cid`, so tenant isolation is structural — a handler physically can't touch another company's rows (I5). A `NO_SCHEDULES` assign response is self-describing: the reason code is the machine-readable setup warning (PRD §5.5) and the explanation sentence tells the lead to configure schedules.

Example assign response:

```json
{
  "agent": { "id": "ag_1", "name": "Priya" },
  "reasonCode": "LEAST_LOADED",
  "explanation": {
    "sentence": "Priya is on shift with 2 open tickets — fewest on the team.",
    "passedOver": { "offShift": 3, "atCapacity": 1, "higherLoad": 2 }
  }
}
```

A `NO_ONE_ON_SHIFT` response adds `"nextAvailableAt": "2026-07-11T03:30:00Z"` — both top-level and inside the stored explanation (A4, G2). The passed-over note is honest about ties: `higherLoad` counts only agents with strictly more open tickets; an equal-load agent who lost further down the fairness chain is reported as `tieBroken`, never as busier than the winner.

## 5. Main UI flow

One page per company (companies come from seed data; a plain selector switches). Three tabs, matching PRD §4:

1. **Team & schedules** — agent list with add/edit (name, timezone dropdown from the runtime's IANA list via `Intl.supportedValuesOf`, capacity, active toggle); expanding an agent shows their weekly rule rows with add/remove, times entered and shown in the agent's local time (PRD §4). Saving a schedule sends the whole rule set (replace-set).
2. **Coverage** — the weekly grid rendered from the coverage endpoint; zero-coverage slots visually distinct but framed as facts, not alarms (PRD §6: no required-coverage concept in v1); a timezone selector re-renders the same data in any zone. Overnight shifts paint across the midnight boundary (H4).
3. **Assignments** — the log with reason chips and the stored sentence; per-row **Close** button (the PRD §2 staleness mitigation); a **New test ticket** button that generates a `ticketId` and calls the real assign endpoint — the demo path is the production path.

When a company has assignable agents but zero schedule rules, every tab shows a **setup warning banner** ("routing is running without schedules — add them under Team & schedules"): `NO_SCHEDULES` is a configuration problem surfaced loudly, per PRD §5.5 (A6).

The walkthrough the reviewer can run: create agents in two timezones → add schedules → watch the coverage grid fill → create test tickets and see reasons change as agents hit capacity or go off shift → close from the log and watch load free up.

## 6. Edge cases

The full catalog is `scenarios-and-tests.md` (53 scenarios, IDs referenced below). The ones that shape the implementation:

- **Timezones:** half-hour offsets (C1, the `Asia/Kolkata` fixture), DST transition days (C2, C3), overnight + week wrap (C4), split shifts (C5), overlap = union (C6), boundary instants start-inclusive/end-exclusive (C7).
- **Ladder corners:** overflow rotates evenly past capacity (A3), the 5-minutes-to-shift agent loses to an awake-but-maxed one (§5.5 of the PRD — deliberate), no-schedules teams still get assignments (A6), the single refusal covers both zero-active and all-capacity-0 (A8).
- **Fairness:** rate window clips at agent creation (B7), zero scheduled hours falls back to raw counts (B6), low volume degrades to rotation (B3), re-activation resets the rate window — inactive time earns no catch-up credit (B8).
- **Lifecycle:** idempotent replay (F1), reopen (F2), close idempotence (F3), manual close as the missing-close-event mitigation (F4).
- **Isolation:** same `ticketId` in two companies is two independent assignments (I5).

## 7. Test plan

Vitest, three layers, in ship order:

1. **Engine unit tests** (pure, frozen clock — C8 makes this trivial): one fixture per scenario in series A, B, C plus G3's reason-code sweep. These are the brief's "most important behavior" tests; the engine ★ rows — A1, A2, A4, A8, B1, B2, C1, C2 — gate everything else (the remaining ★ rows, E1/E2/F1/G1/I5, land in layer 2). One nuance: the rate-window clipping (B5, B7, B8) lives in the stats loader that builds `recent`, not in `decide()` — one grouped query whose window starts at `GREATEST(window_start, activated_at)` per agent (SQL-proximity is the other half of the Drizzle argument), kept as its own function with its own tests so the clipping rules are verifiable in isolation.
2. **API integration tests** against a dedicated `<dbname>_test` database that `npm test` creates and migrates automatically — the tests truncate between cases, so they must never point at dev data. They need real Postgres because they're testing the locks and the partial index, not application code: lifecycle (F1–F4), validation (I1–I3), isolation (I5), explanation persistence (G1, G2), and the concurrency trio (E1–E3) via `Promise.all` bursts.
3. **Manual demo script** (J1–J3) over seed data: **Globex** (follow-the-sun: Kolkata / Berlin / New York + a weekend-only agent → fully green coverage) and **Initech** (gappy coverage → a visible hole, `NO_ONE_ON_SHIFT` inside it). Doubles as the reviewer walkthrough.

Build order: schema + migration + seed → engine + unit tests → assign/close routes + integration tests → remaining routes → UI tabs → demo polish.

## 8. Simplifications, stated

- No auth (per brief), no pagination on the log, coverage computed per request (no caching) — all fine at ~50 agents.
- Companies exist only via seed; there is no company CRUD.
- `weekday` uses the agent's local week; a rule never spans more than 24h (longer coverage = multiple rules).
- Load counts only work assigned through this service (PRD §2).
