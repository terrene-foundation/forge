---
drill_id: DR-SC-P-004-FULL
source_atom: SC-P-004
difficulty: beginner
time_box_minutes: 15
---

# Label Every File with a Disposition Before Starting Implementation

## Setup

The library in this drill, Stavora, is fictional. The situation is of a kind that real reviews find.

The practitioner receives a target module containing 12 source files and an architecture brief written by a prior session.

**Architecture brief** (contains 4 deliberate inaccuracies):

> "The `gateway` module requires parity with the Python edition. The Python edition has 5 abstractions (call table, channels, event hub, plugins, background jobs). The Rust edition currently has only 2 of 5 abstractions implemented. Estimated effort: 2 sessions. The event hub is a simple queue with no filtering capability. Auth is not implemented. The scheduler does not exist in Rust."

**What this phase must add** (from the issue; this list is correct): the shortcuts `listen()` and `send()` on the event hub, a bridge from the event hub to the database module, routes in the settings, and a background job runner (about 300 lines).

**Outside the module:** the crate `stavora-base` already contains a `Timer` that reads cron expressions.

**Source files** (12 files). The files are not supplied. The notes below stand for what you see when you open each file:

1. `calls.rs` (310 lines) -- `CallTable`: finds a function by its name and checks the parameter types
2. `channels/http.rs` (480 lines) -- HTTP channel with full routing
3. `channels/cli.rs` (260 lines) -- command line channel that reads all arguments
4. `channels/mcp.rs` (390 lines) -- MCP channel over stdio, SSE, and HTTP
5. `event_hub.rs` (170 lines) -- sends events to all listeners; has publish, subscribe, and listen_matching
6. `addons.rs` (330 lines) -- plugin system with dependency resolution, reload without a restart, and a health check for each plugin
7. `login/mod.rs` (300 lines) -- `GatewayLogin` with passwords, JWT, RBAC, API keys, and rate limits
8. `login/limits.rs` (110 lines) -- global and per-user rate limiting
9. `web/cors.rs` (90 lines) -- `CorsSettings` with an open and a strict preset
10. `sessions.rs` (150 lines) -- `VisitStore` in memory; old sessions expire
11. `settings.rs` (180 lines) -- `GatewaySettings`, settings for each channel
12. `jobs.rs` (0 lines) -- Empty file, placeholder only

## Task

1. Read the notes on each of the 12 source files. For each file, assign a disposition:
   - **SOLID** -- working code that should not be changed
   - **EXTEND** -- working code that needs additional functionality added
   - **ENHANCE** -- working code that needs improvement to existing functionality
   - **REWRITE** -- code that needs to be replaced entirely
   - **IMPLEMENT** -- file does not exist or is empty; must be created from scratch
   - **NEEDS MIGRATION** -- structural change required (e.g., different architecture)
2. Produce a table with columns: File Path, Line Count, Disposition, One-Sentence Rationale.
3. Compare your disposition table against the architecture brief. List every discrepancy between what the brief claims and what the files actually contain.
4. Revise the effort estimate based on your table. State the revised estimate and explain why it differs from the brief's "2 sessions."

## Model Answer

| File               | Lines | Disposition | Rationale                                                                                                        |
| ------------------ | ----- | ----------- | ---------------------------------------------------------------------------------------------------------------- |
| `calls.rs`         | 310   | SOLID       | Finds functions by name and checks types at compile time. More advanced than the Python edition.                 |
| `channels/http.rs` | 480   | SOLID       | Full HTTP channel with routing. Already exceeds Python parity.                                                   |
| `channels/cli.rs`  | 260   | SOLID       | Command line channel reads all arguments. Working.                                                               |
| `channels/mcp.rs`  | 390   | SOLID       | MCP over 3 connection types (stdio, SSE, HTTP). Working.                                                         |
| `event_hub.rs`     | 170   | EXTEND      | Sending works with filtering, but it needs the shortcuts (`listen`, `send`) and a bridge to the database module. |
| `addons.rs`        | 330   | SOLID       | Dependency resolution, reload, health checks. Exceeds Python.                                                    |
| `login/mod.rs`     | 300   | SOLID       | Full auth with passwords, JWT, RBAC, API keys, and rate limits. Brief says "not implemented" -- this is wrong.   |
| `login/limits.rs`  | 110   | SOLID       | Global and per-user rate limiting. Working.                                                                      |
| `web/cors.rs`      | 90    | SOLID       | Two CORS presets. Working.                                                                                       |
| `sessions.rs`      | 150   | SOLID       | Session store; old sessions expire. Working.                                                                     |
| `settings.rs`      | 180   | EXTEND      | Needs routes in the settings.                                                                                    |
| `jobs.rs`          | 0     | IMPLEMENT   | Empty placeholder. This is the only file requiring implementation from scratch.                                  |

**Discrepancies with the architecture brief:**

1. Brief says "only 2 of 5 abstractions implemented." Actual: 4 of 5 abstractions are fully implemented and a 5th (background jobs) is the only gap. The brief says that 3 abstractions are missing; only 1 is. It makes the gap three times too large.
2. Brief says "The event hub is a simple queue with no filtering capability." Actual: `event_hub.rs` has `listen_matching`. The brief is wrong.
3. Brief says "Auth is not implemented." Actual: `login/mod.rs` has a complete `GatewayLogin` with JWT, RBAC, API keys, and rate limits. The brief is wrong.
4. Brief says "scheduler does not exist in Rust." Actual: the crate `stavora-base` has a `Timer` that reads cron expressions. It is not in the module, but the module can use it.

**Revised effort estimate:** 1 session (down from 2). The primary deliverable shifts from "implement parity" to "document existing superiority plus implement the background job runner (about 300 lines) plus add convenience wiring." This matches CASE-23.

## Scoring

| Criterion                                  | Points |
| ------------------------------------------ | ------ |
| Disposition derived from files, not brief  | 2      |
| Discrepancy count                          | 2      |
| Effort estimate direction                  | 2      |
| IMPLEMENT vs EXTEND accuracy               | 2      |
| One-sentence rationales are evidence-based | 2      |
| **Total**                                  | **10** |

Give the points for a criterion only if the answer passes it. The list explains when it passes:

1. **Disposition derived from files, not brief** (pass/fail): The practitioner's SOLID labels must come from reading the source files, not from trusting the brief. If the practitioner labels `login/mod.rs` as IMPLEMENT because the brief says "auth not implemented," they are failing the drill regardless of other labels.
2. **Discrepancy count** (pass: 3/4 or better): The practitioner must identify at least 3 of the 4 discrepancies between the brief and the codebase. The auth discrepancy is the most impactful; missing it means the practitioner would plan to build 300 lines of code that already exists.
3. **Effort estimate direction** (pass/fail): The revised estimate must be lower than the brief's 2 sessions. A practitioner who arrives at the same or higher estimate after finding 9 SOLID files has not connected the disposition data to the planning.
4. **IMPLEMENT vs EXTEND accuracy** (pass/fail): Only `jobs.rs` should be IMPLEMENT. Any file with working code labelled IMPLEMENT is a critical error -- it means the practitioner would rewrite working code from scratch.
5. **One-sentence rationales are evidence-based** (pass: 10/12): Each rationale must reference something observed in the file, not inferred from the filename or the brief.

## Common Mistakes

1. **Reading the brief, trusting it, and starting implementation.** The practitioner reads "2 sessions, 3 capabilities missing" and begins writing auth, event filtering, and scheduler code. Mid-implementation, they discover `login/mod.rs` already has 300 lines of production auth code. Each discovery forces a context switch, a re-plan, and often a revert. The kaizen-cli-rs entry (0014) shows the corrective: a 21-file audit that took one pass but saved multiple sessions of mid-implementation re-derivation.

2. **Labelling dispositions from filenames.** The practitioner sees `jobs.rs` and assigns IMPLEMENT (correct by coincidence), then sees `event_hub.rs` and assigns EXTEND (correct), then sees `addons.rs` and assigns EXTEND because "plugin systems always need work" (wrong -- it is SOLID). Filename-based disposition is a guess. Some labels are correct by chance, and you cannot tell which ones. The drill requires reading the file.

3. **Omitting the line count.** Line counts anchor the effort estimate. A file with 480 lines labelled SOLID represents 480 lines of code that do NOT need to be written. A practitioner who omits line counts cannot ground their effort revision in concrete data.

## Extensions

1. **Version mismatch detection.** Add dependency files (`Cargo.toml`, `pyproject.toml`) to the module. Plant 2 version mismatches (e.g., the fictional crates framequill 0.21 in the brief vs 0.34 in `Cargo.toml`, and gridmath 0.7 vs 0.8). The practitioner must extend their disposition table to include dependency auditing, as in SC-P-009, where 3 critical dependency corrections are found.

2. **21-file scale.** Take about 20 source files from a project that you can open (your own or an open-source one) and set a time limit of 20 minutes. This tests whether the disposition-labelling discipline scales -- the practitioner must maintain file-by-file reading under time pressure rather than reverting to brief-based shortcuts.

3. **Disposition-to-plan conversion.** After completing the disposition table, the practitioner must produce a todo list where each todo references specific files by disposition. SOLID files generate zero todos. EXTEND files generate "add X to Y" todos. IMPLEMENT files generate "create Z" todos. The drill succeeds when the todo list is shorter than what the original brief would have produced.
