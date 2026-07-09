# Scenario & Test Catalog

Companion to `prd.md` (post-review version). Every behavior the system must get right, written as Given / When / Then so each row converts directly into a test in Stage 2 (`implementation.md` will reference these IDs).

**Tags** — `[engine]` unit test of the pure decision function · `[api]` integration test over HTTP + DB · `[ui]` manual or component check · `[conc]` concurrency test.
**★** = "most important behavior" per the brief — these ship first and gate the implementation.

Removed from the pre-review version (features cut in PR #1 review): dated leave (old D-series), dry-run mode (old C8/F4, simulate button), full candidate snapshots (old G1), and the second refusal code (all-capacity-0 now folds into the single no-assignable-agents refusal).

---

## A. Fallback ladder (tier selection) — prd §3, §5.5

- **A1 ★ [engine] Tier-1 happy path.** Given two on-shift agents under capacity with loads 1 and 3 → the new ticket goes to the load-1 agent, reason `LEAST_LOADED`.
- **A2 ★ [engine] Tier 2 — all at/over capacity.** Given all on-shift agents at capacity → least-loaded among them is chosen, reason `OVER_CAPACITY`.
- **A3 [engine] Overflow rotates evenly.** Given all on-shift agents at max+1 → next tickets keep rotating among them (nobody hits max+2 before everyone is at max+1); an off-shift agent with zero load is never chosen while anyone is awake.
- **A4 ★ [engine] Tier 3 — nobody on shift.** Given all agents off-shift, next shifts starting in 2h / 26h → the 2h agent is chosen, reason `NO_ONE_ON_SHIFT`, and the response carries `next_available_at` = their shift start (owner + ETA is a contract field, prd §4).
- **A5 [engine] Tier-3 tie.** Two agents share the same next-shift instant → fairness chain (load → rate → recency) breaks the tie.
- **A6 [engine+ui] Tier 4 — no schedules.** Given assignable agents but zero schedule rows → fairness chain over all assignable agents, reason `NO_SCHEDULES`; the response and UI surface it as a **setup warning** (configure schedules), not silent routine routing (prd §5.5).
- **A7 [engine] Tier 4 via horizon.** Given every next shift beyond the 14-day horizon → falls through to the `NO_SCHEDULES` path.
- **A8 ★ [api] The only refusal.** Given a company with no assignable agents (two fixtures: zero active agents; all active agents at capacity 0) → explicit machine-readable error; no assignment row is created.
- **A9 [engine] Capacity-0 opt-out is absolute.** Given a capacity-0 agent on shift alongside a maxed teammate → the maxed teammate gets the ticket (tier 2); the capacity-0 agent is never chosen in any tier.
- **A10 [engine] Single-agent company.** Given one active agent → they receive everything; reasons transition correctly (`LEAST_LOADED` → `OVER_CAPACITY` as they pass capacity, `NO_ONE_ON_SHIFT` when off-shift).
- **A11 [engine] Capacity gates every tier, not just on-shift.** Two off-shift agents share the same next-shift instant: A (capacity 3, 3 open) and B (capacity 5, 4 open) → B is chosen despite the higher load, because A is at capacity and B has slack (prd §5.4). Once B is also maxed, the chain runs over both and overflow rotates. Same rule in tier 4's no-schedules pool.

## B. Fairness chain — prd §5.3

- **B1 ★ [engine] Load is primary.** Agent A: 2 open, high weekly rate; Agent B: 3 open, rate 0 → A wins. Rate never overrides current load.
- **B2 ★ [engine] Hours-normalized rate breaks load ties.** Equal loads; part-timer scheduled 10h with 8 recent tickets (0.8/h) vs full-timer 40h with 20 (0.5/h) → full-timer wins.
- **B3 [engine] Recency breaks rate ties.** Equal load and rate → least-recently-assigned wins; a never-assigned agent counts as oldest and wins first.
- **B4 [engine] Determinism.** Two brand-new identical agents → same winner on every run (stable order by creation).
- **B5 [engine] Rate window mechanics.** An assignment 8 days old is outside the 7-day window; a ticket assigned 2 days ago and already closed still counts (created-in-window).
- **B6 [engine] Zero-scheduled-hours floor.** Agents with no scheduled hours in the window compare on raw recent counts (divisor floored at 1h) — no divide-by-zero.
- **B7 [engine] Window clipped at agent creation.** An agent created yesterday isn't penalized or advantaged by hours before they existed.
- **B8 [engine] Re-activation is a fresh start.** Agent inactive for a week, re-activated → their rate window starts at re-activation (inactive time excluded), the same clipping rule as B7. Time away earns no artificial catch-up credit: after their first assignment or two their rate reflects only post-return work. Per prd §5.3.
- **B9 [engine] Self-correction without prediction.** Agent stuck on one long ticket keeps open load 1 while teammates cycle to 0 → teammates receive new work; after the long ticket closes, flow returns.

## C. Time & timezones — prd §5.1

- **C1 ★ [engine] Half-hour offset.** Priya, `Asia/Kolkata`, Mon 09:00–17:00 → available at Mon 05:00 UTC, not at Mon 03:00 UTC (+05:30 is the fixture that catches whole-hour assumptions).
- **C2 ★ [engine] DST spring-forward.** `America/New_York` agent, 09:00–17:00, on the transition day → wall clock wins (their UTC window shifts); a rule touching the nonexistent 02:xx hour resolves via library policy without crashing.
- **C3 [engine] DST fall-back.** Ambiguous local times resolve to first occurrence; the shift is still 9–5 local that day.
- **C4 [engine] Overnight shift.** Fri 22:00–06:00 → available Sat 03:00 local, not Fri 12:00; week wrap works (Sun 23:00 rule covers Mon 05:00).
- **C5 [engine] Split shifts.** Mon 09:00–12:00 + 14:00–18:00 → available at 10:00 and 15:00, NOT at 13:00.
- **C6 [engine] Overlap = union.** Duplicate/overlapping rules don't double-count availability or coverage.
- **C7 [engine] Boundary instants.** Start inclusive, end exclusive: at exactly 17:00:00 the agent is off shift (definition pinned here so implementation and tests agree).
- **C8 [engine] Injectable clock.** All of the above run against a frozen "now" — the decision function takes time as an input, never reads the wall clock itself.

## D. Roster states — prd §5.2

- **D1 [engine] Inactive is never a candidate.** An inactive agent with zero load is skipped in every tier, even while on-shift teammates are maxed.
- **D2 [api] Deactivation with open tickets.** Agent set inactive with 4 open → receives no new work; their 4 stay visible in the log and remain closable.
- **D3 [api] Re-activation is immediate.** Toggling an agent back to active makes them eligible on the very next assign call (no background job involved); their tie-break behavior is B8.
- **D4 [engine] Whole roster inactive** → A8's refusal.

## E. Concurrency & consistency — prd §4 (commits) 

- **E1 ★ [conc] Parallel burst spreads fairly.** 10 simultaneous assign calls against 3 equal agents → final loads within 1 of each other (e.g. 4/3/3), exactly 10 assignment rows, no lost updates.
- **E2 ★ [conc] Same-ticket race.** Two simultaneous calls with the same `ticket_id` → exactly one assignment row; both callers receive the same owner.
- **E3 [conc] Assign/close race.** Closing a ticket while a new assign call runs → load never goes negative and the new decision sees a consistent count.

## F. Ticket lifecycle & idempotency — prd §4, §2

- **F1 ★ [api] Idempotent replay.** Assign ticket T → agent X. Assign T again while open → same X returned, no new row, load unchanged.
- **F2 [api] Reopen semantics.** Assign T, close T, assign T again → a fresh assignment (possibly a different agent); history keeps both records.
- **F3 [api] Close is idempotent & safe.** Closing an already-closed or unknown ticket → clean 4xx/no-op, load untouched.
- **F4 [api+ui] Manual close is the staleness mitigation.** A ticket the caller never closed can be closed from the UI → load decrements and the agent becomes eligible again (prd §2's failure-mode answer).

## G. Explainability — prd §5.6

- **G1 ★ [api] Reason on every response.** Response carries the reason code, a plain-language sentence, and the compact passed-over note (e.g. "3 off shift, 1 at capacity") — note matches a hand-computed fixture.
- **G2 [api] Stored, not recomputed.** The same explanation is retrievable from the log later and is unchanged by subsequent roster edits (e.g. the chosen agent later deactivated).
- **G3 [engine] Every reason code is reachable.** A fixture per code: `LEAST_LOADED`, `OVER_CAPACITY`, `NO_ONE_ON_SHIFT`, `NO_SCHEDULES`, plus the refusal error.

## H. Coverage view — prd §4

- **H1 [engine] Slot counts are correct across timezones.** Kolkata + New York agents render correct per-slot counts in a Berlin viewer timezone (half-hour offset lands on slot boundaries).
- **H2 [engine] Zero-coverage slots are correct.** Slots where nobody is scheduled match a hand-computed fixture; the view renders them as descriptive facts (visually distinct), not required-coverage alarms (prd §4, §6).
- **H3 [engine] Inactive agents excluded** from coverage counts.
- **H4 [ui] Overnight rendering.** A Fri 22:00–06:00 shift paints Friday-night and Saturday-morning cells, in the viewer's timezone.

## I. Management API & validation — prd §4

- **I1 [api] Agent validation.** Timezone must be a valid IANA id; capacity must be an integer ≥ 0 (omitted → defaults to 5); bad input → 400 with field-level errors.
- **I2 [api] Rule validation.** `start == end` rejected; invalid weekday rejected; `end < start` accepted as overnight (not an error).
- **I3 [api] Replace-set schedule editing.** Updating an agent's rule set replaces atomically — no partial application on failure.
- **I4 [engine] Mid-shift schedule edit.** Rules changed while an agent is on shift → the next evaluation uses the new rules; existing assignments are untouched (no retroactive effects).
- **I5 ★ [api] Tenant isolation.** Same `ticket_id` in two companies → two independent assignments; company A's agents never appear in company B's candidates; unknown company → 404.

## J. Demo walkthrough (seed data, manual)

- **J1** Company "Globex" (follow-the-sun: Kolkata, Berlin, New York, weekend-only agent): coverage grid fully green; create a test ticket → it goes to whoever is on shift right now, `LEAST_LOADED`.
- **J2** Company "Initech" (gappy): coverage shows a highlighted gap (e.g. weekend nights); create a test ticket during the gap → `NO_ONE_ON_SHIFT` with who + when in the explanation.
- **J3** In Initech, close tickets from the log and watch loads drop (F4 path); deactivate an agent and create a ticket → they're skipped; re-activate → eligible again (D3/B8).

---

### Priority order for Stage 3

1. ★ rows (ladder, fairness, refusal, idempotency, concurrency, DST basics, explanation, isolation) — the "most important behavior" tests the brief asks for.
2. Remaining `[engine]` rows — cheap once the decision function is pure (injectable clock, C8).
3. `[api]` validation + lifecycle rows.
4. `[ui]`/manual walkthrough (J-series) — doubles as the reviewer demo script.
