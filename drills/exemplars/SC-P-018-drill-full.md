---
drill_id: DR-SC-P-018-FULL
source_atom: SC-P-018
difficulty: beginner
time_box_minutes: 15
modality: drill
application: [COC]
---

# Split a Multi-Session Blocker

## Setup

The library in this drill, Stavora, is fictional. The situation is of a kind that real reviews find.

The practitioner receives a dependency graph for a feature release of Stavora. The release has 12 work items across 3 phases.

**Phase 1 — Foundation (must complete before Phase 2 starts):**

| Item | Description                                                                                                            | Estimate   | Blocks                       |
| ---- | ---------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------- |
| P1-A | Generate CRUD functions for database models                                                                            | 1 session  | P2-D, P2-E                   |
| P1-B | Refactor the gateway transport layer into pluggable registry + transport abstractions + event bus + background service | 4 sessions | P2-F, P2-G, P2-H, P2-I, P2-J |
| P1-C | Update CLI argument parser for new command structure                                                                   | 1 session  | P2-K                         |

**Phase 2 — Features (can start when their Phase 1 dependency completes):**

| Item | Description                                 | Depends on                                            | Estimate   |
| ---- | ------------------------------------------- | ----------------------------------------------------- | ---------- |
| P2-D | Build a database migration tool             | P1-A (CRUD functions)                                 | 1 session  |
| P2-E | Add database bulk operations                | P1-A (CRUD functions)                                 | 1 session  |
| P2-F | HTTP transport with route-style endpoints   | P1-B (needs: pluggable registry)                      | 2 sessions |
| P2-G | CLI transport with argument parsing         | P1-B (needs: pluggable registry)                      | 1 session  |
| P2-H | MCP transport with stdio/SSE sub-transports | P1-B (needs: pluggable registry + event bus)          | 2 sessions |
| P2-I | Plugin hot-reload system                    | P1-B (needs: pluggable registry + background service) | 2 sessions |
| P2-J | WebSocket transport with pub/sub            | P1-B (needs: all four parts)                          | 2 sessions |
| P2-K | Help texts for the new CLI commands         | P1-C (CLI argument parser)                            | 1 session  |

**Phase 3 — Integration (starts when all Phase 2 items complete):**

| Item | Description                                        | Depends on        | Estimate   |
| ---- | -------------------------------------------------- | ----------------- | ---------- |
| P3-L | End-to-end integration tests across all transports | All Phase 2 items | 2 sessions |

**Current critical path (sequential):**

```
P1-B (4 sessions) → P2-J (2 sessions) → P3-L (2 sessions) = 8 sessions total
```

P1-A and P1-C are not on the critical path (1 session each, their downstream items finish before P2-J).

## Task

1. **Identify the blocker.** Which Phase 1 item is the critical-path blocker? What is its fan-out (how many Phase 2 items does it block)?

2. **Map partial dependencies.** For each of the 5 Phase 2 items blocked by the blocker, list exactly which sub-components of the blocker they actually need. Which items need only a subset? Which items need the full scope?

3. **Propose a split.** Divide the blocker into two independently-completable deliverables:
   - **Fast half:** The minimum sub-components that unblock the most downstream items. State the estimate.
   - **Full half:** The remaining sub-components. State the estimate.
   - Verify: the two halves must be independently completable (no circular dependency between them).

4. **Define gates.** Write a one-sentence acceptance criterion for each half. The gate must be verifiable (not "looks good" — a specific test or property).

5. **Redraw the critical path.** Show the new critical path after the split. Compute the time saved.

## Model Answer

**1. Blocker identification:**

P1-B (gateway transport refactor) is the critical-path blocker. It is estimated at 4 sessions and blocks 5 Phase 2 items: P2-F, P2-G, P2-H, P2-I, P2-J. Its fan-out is 5.

**2. Partial dependency map:**

| Phase 2 Item             | Needs from P1-B                         | Full scope needed?                          |
| ------------------------ | --------------------------------------- | ------------------------------------------- |
| P2-F (HTTP transport)    | Pluggable registry only                 | NO — subset                                 |
| P2-G (CLI transport)     | Pluggable registry only                 | NO — subset                                 |
| P2-H (MCP transport)     | Pluggable registry + event bus          | NO — subset                                 |
| P2-I (Plugin hot-reload) | Pluggable registry + background service | NO — subset, but different subset than P2-H |
| P2-J (WebSocket pub/sub) | All four parts                          | YES — needs all sub-components              |

Three items (P2-F, P2-G, P2-H) need only the pluggable registry (plus event bus for P2-H). Only P2-J needs the full scope. P2-I needs the registry plus background service but not the event bus.

**3. Proposed split:**

**Fast half — P1-B1: Pluggable registry + event bus (1 session)**

Extract `CallTable` (trait definition, handler registration, type-safe lookup) and `EventHub` (broadcast channel, subscribe, listen_matching, publish) as standalone modules. These two components have no dependency on background service or transport abstractions — they are infrastructure primitives that the transports consume.

Estimate: 1 session. The registry and event bus are self-contained abstractions.

**Full half — P1-B2: Transport abstractions + background service (2-3 sessions)**

Extract `Transport` trait, `HTTPTransport`, `BackgroundJob` (task spawning, shutdown coordination, health checking). The transport abstractions use the registry only through its interface, so this half can start at the same time as P1-B1.

Estimate: 2-3 sessions. Transport abstractions involve I/O patterns and shutdown coordination.

**Independence check:** P1-B1 (registry + event bus) does not depend on P1-B2 (transports + background service). P1-B2 uses the registry, but it does not have to wait for it. Both halves start in session 1 with an agreed interface (the function names and types of the registry). P1-B2 works with a small stand-in for the registry until P1-B1 is merged. If you make P1-B2 wait for P1-B1, the split saves no time: 1 + 3 + 2 + 2 = 8.

**4. Gates:**

- **P1-B1 gate:** The `CallTable` can register, look up, and invoke handlers by name with type-checked parameters, and the `EventHub` can broadcast to filtered subscribers — demonstrated by unit tests with at least 3 handler types and 2 subscriber filters, all passing.
- **P1-B2 gate:** The `Transport` trait is implemented by at least one concrete transport (HTTP), `BackgroundJob` can spawn and gracefully shut down tasks — demonstrated by an integration test that starts a background task, sends a shutdown signal, and verifies clean termination within 5 seconds.

**5. Redrawn critical path:**

**Before split:**

```
P1-B (4 sessions) → P2-J (2 sessions) → P3-L (2 sessions) = 8 sessions
```

**After split:**

```
P1-B1 (1s) → P2-F (2s), P2-G (1s), P2-H (2s)     done after session 3
P1-B2 (3s) → P2-I (2s), P2-J (2s) → P3-L (2s)    = 7 sessions

New critical path: P1-B2 (3s) → P2-J (2s) → P3-L (2s) = 7 sessions
```

With 3 sessions for P1-B2, the sessions look like this:

- Session 1: P1-B1 and P1-B2 start; P1-B1 completes
- Sessions 2-3: P2-F, P2-G, P2-H run in parallel with the rest of P1-B2
- Session 3: P1-B2 completes; P2-I and P2-J can start
- Sessions 4-5: P2-I and P2-J complete
- Sessions 6-7: P3-L

**Time saved:** The critical path drops from 8 sessions to 7 (1 session saved), or to 6 if P1-B2 needs only 2 sessions. The second gain is early results: P2-F, P2-G, and P2-H start after session 1 and not after session 4, so three transports are ready for review 3 sessions earlier.

## Scoring

| Criterion                                                                                        | Points |
| ------------------------------------------------------------------------------------------------ | ------ |
| P1-B correctly identified as the blocker with fan-out of 5                                       | 1      |
| Partial dependencies mapped: at least 3 of 5 items correctly traced to sub-components            | 2      |
| Split separates registry+event bus from transports+background service (or equivalent clean seam) | 2      |
| Two halves are independently completable (no circular dependency)                                | 1      |
| Gates are verifiable (specific tests or properties, not "looks good")                            | 2      |
| Critical path redrawn with correct time computation                                              | 2      |
| **Total**                                                                                        | **10** |

## Extensions

- **Variant A (no clean seam):** Modify the setup so that the event bus depends on the background service for its subscription cleanup thread. Now the registry can be extracted alone, but the event bus cannot be separated from the background service. How does this change the split? Which items can still be unblocked early, and which must wait?
- **Variant B (estimate disagreement):** Add a detail: the original plan estimated P1-B at 4 sessions, but a detailed breakdown of the four sub-components (registry: 0.5s, event bus: 0.5s, transports: 2s, background service: 1.5s) totals 4.5 sessions. The 0.5-session disagreement suggests either the plan assumed overlap or the breakdown double-counts shared work. Say what you would check to find out which one is correct, and give the split estimates for both cases.
