# Support Ticket Auto-Assignment — Product Requirements (Stage 1)

**One-liner.** A multi-tenant routing service that, given a company and a new ticket, instantly returns the team member who should own it — respecting each agent's schedule and timezone, spreading work fairly, and explaining every decision.

---

## 1. Problem

A support team's agents work different hours, days, and timezones. Today a team lead watches the queue and assigns each ticket by hand. As the team grows this breaks down in three ways:

- Tickets arriving while the lead is offline sit unassigned for hours.
- The lead becomes a bottleneck — triaging instead of doing their own work.
- Work is spread unevenly: some agents get buried while others sit idle.

The product removes the human router: every new ticket is assigned automatically, immediately, to someone who is actually working, with the workload spread fairly — and every decision is inspectable.

## 2. Target users

- **Primary — the support team lead** at a B2B company with a distributed team (~3–50 agents). They configure schedules, monitor fairness and coverage, and need to trust (and verify) every assignment.
- **Secondary — the agents**: recipients of the work and the stakeholders of fairness.
- **Tertiary — the integrating developer** who wires the company's ticketing system to the assignment API.



## 3. Where the product sits

A routing **service**. The surrounding ticketing system calls our API when a ticket is created and mirrors the returned assignment in its own system; humans use our UI to manage the roster and inspect decisions. Consequences, stated up front:

- A **ticket** is simply an id with a two-state lifecycle (open → closed). We never see subject, body, or channel — so routing is availability- and load-based, never content-based.
- We do not ingest tickets or notify agents; the caller owns both.



## 4. Goals & success metrics

- **Time-to-assignment:** hours → effectively zero (synchronous API call).
- **Fairness:** open-ticket counts across on-shift agents stay within 1 of each other in steady state, and trailing-week assignments *per scheduled hour* converge across unequal schedules.
- **Ownership:** 100% of tickets get an owner; the only refusal is a company with no assignable agents.
- **Diagnosability:** every assignment carries a reason; overload and coverage gaps are quantified on screen, so the lead manages the system instead of working the queue.



## 5. Customer expectations → product answers


| Expectation (from the brief)                           | How the product answers it                                                                               |
| ------------------------------------------------------ | -------------------------------------------------------------------------------------------------------- |
| A new ticket is never left without an owner            | Fallback ladder (@8.5): someone is always chosen; refusal only when no assignable agent exists           |
| Lead can see when availability doesn't cover all times | Coverage heatmap with zero-coverage highlighting and a weekly gap-hours total (@7.1)                     |
| Agents don't keep receiving work when overloaded       | Capacity as an eligibility gate; at-capacity agents are skipped while any teammate has slack (@8.4)      |
| Lead can understand why a ticket went to a person      | Every assignment persists a reason code, a plain-language sentence, and a full candidate snapshot (@8.8) |


**The built-in tension.** "No ticket without an owner" and "don't overload busy agents" contradict each other exactly when the whole team is off-shift or maxed out. Any complete policy must break one of them in that corner. We resolve toward **ownership with loud flags**: an unowned ticket is invisible, while an over-capacity assignment is visible and actionable.

## 6. Glossary


| Term           | Meaning                                                                              |
| -------------- | ------------------------------------------------------------------------------------ |
| **Active**     | On the roster (`active = true`); may be on shift, off shift, or on leave             |
| **On leave**   | Active, with a future `unavailable_until`; treated as off-shift until it passes      |
| **Inactive**   | `active = false`; indefinitely off the roster, never a candidate                     |
| **On shift**   | Active, not on leave, and the current moment falls inside their weekly shift pattern |
| **Open load**  | Count of open assignments made through this service                                  |
| **Capacity**   | Max concurrent open tickets per agent; `0` = absolute opt-out from auto-assignment   |
| **Assignable** | Active with capacity > 0 — the population the ladder draws from                      |




## 7. Scope — what this product ships



### 7.1 Availability management UI (one app, three screens + company switcher)

- **Team & Schedules** — add/edit agents (name, IANA timezone, capacity, active flag, dated leave); per-agent weekly schedule as rows of (day, start, end) in the agent's local time; split shifts and overnight (cross-midnight) shifts supported.
- **Coverage** — week × 24h heatmap (30-minute slots) of how many agents are available, rendered in a viewer-selected timezone; zero-coverage slots highlighted; weekly gap-hours total; current leaves shown as a badge (the grid itself is a recurring week, so dated leaves don't repaint cells).
- **Assignments** — live log with reason chips and an expandable "why" panel (full candidate snapshot); per-agent load bars against capacity; a close button per row; a **Simulate ticket** button that runs the real decision in dry-run mode.

No login/roles — per the brief, anyone using the UI is assumed authorized.

### 7.2 Assignment API

- **Assign:** given `company_id` + `ticket_id`, returns the chosen agent, the reason, and the candidate snapshot. The call **commits** the assignment and is **idempotent** per ticket. A dry-run flag evaluates without persisting.
- **Close:** marks a ticket's assignment closed, freeing the agent's capacity.
- Supporting endpoints for the UI: agents & schedules CRUD, assignment log, coverage data.



## 8. Core decisions, with reasoning



### 8.1 Availability = weekly recurring shifts, in the agent's own timezone

Each agent has any number of (weekday, start, end) rules in their local time; multiple intervals per day (split shifts) and overnight rules (end ≤ start wraps to the next day) are allowed; overlaps are harmless (availability is the union).
*Why:* the brief's language is rota-shaped ("mornings, afternoons, weekends") and its scope cuts remove every exception mechanism; a weekly rota is the smallest model that answers both "who's on now?" and "where are the coverage holes?". Local wall-clock storage means a New York agent's 9-to-5 stays 9-to-5 across DST( Daylight Saving Time ) — the IANA tz database does the conversion work.

### 8.2 Roster states: dated leave instead of a bare toggle

`Inactive` = indefinitely out. `On leave` = out until a stated return time; auto-expires at read time (no background jobs), and re-toggling clears it early.
*Why:* an on/off toggle can't answer "out for a day" — the system needs to know whether someone will *predictably* be back. A single dated leave per agent is a deliberately bounded exception to the brief's "no one-off overrides" cut, taken because an indefinite toggle is operationally incomplete; we state the deviation openly.

### 8.3 Fairness = a four-step chain, checked in order

1. **Fewest open tickets** wins — protects whoever is busy right now (the brief's explicit expectation).
2. Tie → **lowest recent rate**: assignments in the trailing 7 days ÷ scheduled hours in the trailing 7 days — evens out part-timers vs full-timers and quiet shifts vs busy ones (the brief's "some get buried while others sit idle").
3. Tie → **least recently assigned** — guarantees rotation among true equals.
4. Tie → stable order (agent creation) — determinism.

*Why this order:* the rate must stay subordinate to open load — if historical catch-up ranked first, an agent "behind" for the week would keep receiving tickets while visibly buried. *Why not predicted handling time:* it needs ticket content and history (we have neither, by design), and open-load already absorbs duration differences dynamically — an agent stuck on a monster keeps a high count and stops receiving work. We *do* store assignment/close timestamps, so effort-weighted load is a data-ready v2. *Why not round-robin or random:* rotation ignores ticket effort; random is unexplainable.

### 8.4 Capacity is an eligibility gate, soft only at the systemic boundary

An at-capacity agent is never chosen while any on-shift teammate has slack. When the *entire* on-shift team is maxed, assignment continues (flagged `OVER_CAPACITY`) rather than orphaning tickets — overflow rotates evenly, so nobody reaches max+2 before everyone is at max+1. Capacity `0` is an absolute opt-out honored in every tier (for leads who monitor but don't take tickets).
*Why:* capacity protects agents from *unequal* distribution; it cannot solve *systemic* overload, which is a staffing problem — the flags and red load bars exist to hand that problem to the lead.

### 8.5 The fallback ladder (strict precedence; the fairness chain picks the winner inside every tier)


| Tier | Condition                                                             | Choose                             | Reason code       |
| ---- | --------------------------------------------------------------------- | ---------------------------------- | ----------------- |
| 1    | On-shift agents under capacity exist                                  | fairness chain                     | `LEAST_LOADED`    |
| 2    | On-shift agents exist, all at/over capacity                           | fairness chain among them          | `OVER_CAPACITY`   |
| 3    | Nobody on shift; someone has a shift (or leave return) within 14 days | soonest **next-available time**    | `NO_ONE_ON_SHIFT` |
| 4    | Assignable agents exist, none with a shift in the horizon             | fairness chain over all assignable | `NO_SCHEDULES`    |
| 5    | No assignable agents at all                                           | refuse with explicit error         | —                 |


*Why this order:* awake-but-busy beats asleep-but-free — an on-shift agent can at least acknowledge or escalate now (tier 2 before 3). Next-available beats least-loaded when everyone's off — it minimizes the time until a human actually sees the ticket, and on-leave agents compete through their return time (tier 3). Tier 5 exists because returning a name when no future owner exists would fabricate accountability; it is the only refusal, and the UI shows the state prominently. Tiers are mutually exclusive by construction. Known, accepted corner: an awake-but-maxed agent beats a zero-load agent whose shift starts in five minutes — strict ordering keeps decisions deterministic and explainable; a blended "imminent shift" score is listed for v2.

### 8.6 The API commits, and is idempotent

The assign call creates the assignment of record (that's the memory fairness is built on — a stateless suggester can't be fair); calling it again for the same open ticket returns the same owner without double-counting, so caller retries are safe. Dry-run gives the pure-question flavor and powers the UI's simulate button.

### 8.7 Load goes down via a close signal

The brief never says how "active work" stops being active, but without a decrement every counter grows forever and capacity becomes meaningless within a day. The close endpoint (called by the ticketing system on resolve, or from the UI) is therefore a hard requirement we surface rather than a nice-to-have. Closed tickets can be re-assigned fresh (reopen semantics). Only work assigned through this service counts as load — stated as a limitation.

### 8.8 Explainability is a stored artifact, not a log line

Every assignment persists: the reason code, a human-readable sentence ("Priya is on shift with 2 open tickets — fewest on the team"), and a **candidate snapshot** — every agent with their shift/leave status, open load, capacity, recent rate, and the verdict for why they weren't chosen. Returned in the API response, rendered in the UI.
*Why:* "the lead can understand why" is a first-class expectation.

### 8.9 Coverage is measured against 24×7

The heatmap treats all 168 hours as needing coverage, since tickets can arrive anytime and the brief defines no business-hours concept. A configurable required-hours window is an obvious v2. Stated assumption.

### 8.10 Considered and deliberately deferred

- **Ticket priorities** — priority lives in ticket content we never see; it also muddies the fairness currency ("are 3 urgent tickets more than 5 normal ones?"). The assignment record keeps an extensible field so priority-weighted load is a migration-free for future.
- **Presence toggle ("I'm online") as the availability model** — defeats coverage planning; you can't see future gaps in a live toggle.
- **Notifications** — the caller owns them in v1; an `assignment.created` webhook is the sketched v2 enabler.



## 9. Assumptions

- One support team per company; agents belong to exactly one company (the brief consistently says "that company's team").
- Companies and tickets are created outside this product (companies seeded; tickets arrive as ids via the API). Agents and schedules are managed in our UI, since "keeping availability up to date" is inseparable from the roster.
- "Available at that moment" is evaluated at API-call time, server clock, UTC internally.
- DST edge cases (nonexistent/ambiguous local times) resolve to the tz library's standard behavior — documented, tested, not custom-handled.
- Trial scale: tens of agents, thousands of tickets per company; no auth, per the brief.



## 10. Possible Future Improvements (v2)

1. **Manual reassign**, then **rebalance-on-arrival**: when an agent's shift starts or leave ends, move excess open tickets from over-capacity teammates to them — with a churn guard (never move a ticket the owner has engaged with), its own reason code, and the webhook below (the external system must learn ownership changed — which is exactly why this isn't v1).
2. `assignment.created` **/ ownership-change webhook** — enables automated agent notification (e.g. Slack DM) owned by the subscriber.
3. **Effort- and priority-weighted load** — using the duration data v1 already stores.
4. **Imminent-shift blending + end-of-shift buffer** — soften the two documented boundary cases.
5. **Configurable required-coverage hours**, multi-team companies, per-company API keys.
6. **AI based routing:** If this router is made available with Ticket descriptions and Agent descriptions we can further introduce an LLM based decision making.

