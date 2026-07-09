# Support Ticket Auto-Assignment — Product Requirements (Stage 1)

**One-liner.** Support tickets today wait for a human to route them. This product assigns every new ticket automatically — to whoever is available and least loaded when possible, otherwise to the next person to become available, explicitly flagged with an ETA.

## 1. Problem

A support team's agents work different hours and timezones; today a team lead assigns each ticket by hand. As the team grows, tickets arriving while the lead is offline sit unassigned, the lead becomes a bottleneck, and work spreads unevenly. The product removes the human router: every new ticket is assigned automatically, and the lead can always see why. The user is the support team lead; agents receive the work; the ticketing system integrates via API.

## 2. Product boundary

This is a routing **service**, not a ticketing system.

- **We own:** the roster (agents, schedules, capacity), the assignment decision and its stored reason, the coverage view.
- **The ticketing system owns:** ticket content, lifecycle, notifying agents.
- **What crosses the API:** on creation, the caller sends `company_id` + `ticket_id` and gets back an assignee plus a reason; on resolution, a close signal that frees the agent's load. A ticket, to us, is only an id with an open → closed lifecycle — no content, so routing is availability- and load-based only. If the caller never sends closes, agents look permanently busy — v1 mitigates with a manual close in the UI.



## 3. The decisions a reviewer must approve

The brief's two expectations — *"a new ticket is never left without an owner"* and *"agents shouldn't keep receiving work when busy or off-shift"* — contradict each other when the whole team is off-shift or maxed out. Our resolution:

1. **We always assign rather than refuse** (the only refusal: a company with no *assignable* agents — active with capacity > 0). An unowned ticket is invisible; a flagged assignment is visible and actionable.
2. **When every on-shift agent is at capacity, we assign beyond capacity** — an explicit *overload policy*. The response carries the `OVER_CAPACITY` state, overflow rotates evenly, and the flag tells the lead this is a staffing problem, not a routing one.
3. **When nobody is on shift, we assign to the agent whose next shift starts soonest.** Rejecting instead would leave the ticket with no owner and no ETA; this way it has both (`NO_ONE_ON_SHIFT` + who + when). The wait until that shift is a consequence of the empty roster, not of this policy.



## 4. Scope

**Availability management UI** (no login/roles per the brief):

- **Team & schedules** — create/edit agents (name, timezone, capacity, active toggle) and their weekly (day, start, end) rows in the agent's local time.
- **Coverage** — a week-view of how many agents are available at each time, in a chosen timezone. Descriptive, not alarming: it shows where coverage is thin or zero without claiming which hours the team is *required* to cover.
- **Assignments** — a log with each assignment's reason, plus minimal controls to exercise the lifecycle (create a test ticket, close a ticket).

**Assignment API:**

- **Assign:** given `company_id` + `ticket_id`, returns the chosen agent and the reason. When nobody is on shift, the response also carries `next_available_at` (the assignee's next shift start) — the owner-plus-ETA promise is part of the contract, not prose. The call **commits** and is **idempotent** per ticket (retries return the same owner without double-counting).
- **Close:** frees the agent's capacity; a closed ticket assigned again gets a fresh assignment.
- Supporting endpoints for the UI (roster CRUD, log, coverage).



## 5. Core decisions, with reasoning



### 5.1 Availability = weekly recurring shifts, in the agent's own timezone

Any number of (weekday, start, end) rules in local time; split and overnight shifts allowed; overlaps are a harmless union. *Why:* a weekly rota is the smallest model that answers both "who's on now?" and "where are the coverage holes?", and local wall-clock storage keeps a New York 9-to-5 a 9-to-5 across DST (daylight saving time).

### 5.2 Roster states: active / inactive only

Per the brief's cut of one-off overrides, a lead marks a vacationing agent inactive and re-activates them on return; dated leave is future work.

### 5.3 Fairness = a chain of tie-breakers

1. **Fewest open tickets** — protects whoever is busy right now.
2. Tie → **lowest recent rate** (assignments ÷ scheduled hours, trailing 7 days) — evens out part-timers vs full-timers.
3. Tie → **least recently assigned**; final tie → stable order (determinism).

Edge cases for the rate (step 2): a brand-new agent is measured only from the day they joined; an agent with no scheduled hours in the week is compared on raw assignment counts; when ticket volume is low, everyone's rate is zero and the least-recently-assigned rule decides instead; an agent returning from inactivity is measured only from re-activation (inactive time is excluded from the window, the same fresh-start rule as a new agent) — time away earns no artificial catch-up credit.

*Why this order:* current workload must always outrank history — otherwise an agent who is "behind" for the week would keep receiving tickets while visibly buried. We also don't try to predict how long a ticket will take: we never see ticket content, and the open-ticket count corrects itself — an agent stuck on one long ticket keeps a high count and stops receiving new work.

### 5.4 Capacity (default 5 per agent, editable)

An at-capacity agent is never chosen while a teammate in the same candidate pool has slack — on shift (tiers 1–2), among agents tied on the next shift start (tier 3), or in a no-schedules team (tier 4). Only when the whole pool is maxed does the overload policy (decision 2 in §3) apply. Capacity `0` opts an agent out of assignment entirely (leads who monitor but don't take tickets).

### 5.5 The fallback ladder (strict precedence; §5.3 picks the winner inside each tier)


| Tier | Condition                                                 | Choose                     | Reason code       |
| ---- | --------------------------------------------------------- | -------------------------- | ----------------- |
| 1    | On-shift agents under capacity exist                      | fairness chain             | `LEAST_LOADED`    |
| 2    | On-shift agents exist, all at/over capacity               | fairness chain among them  | `OVER_CAPACITY`   |
| 3    | Nobody on shift; someone has a shift within 14 days       | soonest next shift start   | `NO_ONE_ON_SHIFT` |
| 4    | Assignable agents exist, none with a shift in the horizon | fairness chain over all    | `NO_SCHEDULES`    |
| 5    | No assignable agents at all                               | refuse with explicit error | —                 |


Two corners: an awake-but-maxed agent beats one whose shift starts in five minutes (strict ordering keeps decisions deterministic), and a team with no schedules still gets load-based assignment (tier 4) — but `NO_SCHEDULES` is a configuration problem, not routine routing: the API response and the UI surface it as a setup warning telling the lead to add schedules.

### 5.6 Explainability = a stored reason

Every assignment persists its reason code, a plain sentence ("Priya is on shift with 2 open tickets — fewest on the team"), and a compact note on why others were passed over ("3 off shift, 1 at capacity"). Stored, not recomputed, so it survives roster changes.

## 6. Assumptions

- ~3–50 agents per company: the roster fits one screen; the engine evaluates every agent per call.
- There is no required-coverage concept in v1 (the brief has none): the coverage view describes availability rather than alarming on gaps; configurable required hours are future work.
- One team per company; companies and tickets are created outside this product.
- Availability is evaluated at call time; DST edge cases follow the timezone library's standard behavior.



## 7. Future improvements (directional)

- Dated leave with automatic return; manual reassignment, then rebalancing when an agent comes on shift.
- Webhook on assignment events (enables notifications); effort/priority-weighted load; imminent-shift blending; configurable coverage hours.
- Considered and cut from v1: ticket priorities, presence toggle, notifications, dry-run mode.

