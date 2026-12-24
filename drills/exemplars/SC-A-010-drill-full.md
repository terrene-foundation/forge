---
drill_id: DR-SC-A-010-FULL
source_atom: SC-A-010
difficulty: intermediate
time_box_minutes: 30
modality: case
application: [COC]
---

# Decide the Baked-vs-External Boundary for a Token-Heavy Artifact Set

## Setup

The practitioner receives a token budget analysis from a custom AI agent CLI called `kz`. The CLI uses an external-artifact model: all rules, agents, and skills are loaded from markdown files in a `.kz/` directory at the start of every session. The analysis was conducted after users reported that conversations became shallow and repetitive earlier than expected — compaction was firing within 8-10 turns instead of the expected 25-30.

**Token budget analysis:**

```
SYSTEM PROMPT COMPOSITION — kz v0.4.2
=======================================

Baked-in base prompt:           2,800 tokens  (compiled into binary)

External artifacts loaded per session:
  .kz/CLAUDE.md                  2,200 tokens  [project identity + directives]
  .kz/rules/ (22 files total)  35,500 tokens  [all loaded globally]
  .kz/agents/ (4 files)         6,800 tokens  [agent definitions]
  .kz/skills/ (8 files)         4,600 tokens  [skill definitions]
  ─────────────────────────────────────────
  External subtotal:           49,100 tokens

Always-loaded total:           51,900 tokens
Context window:               200,000 tokens
Always-loaded share:              26.0%
```

**The 22 external rules, with line counts and descriptions:**

| #   | Rule File                 | Lines | Tokens | Description                                                    |
| --- | ------------------------- | ----- | ------ | -------------------------------------------------------------- |
| 1   | `zero-tolerance.md`       | 85    | 2,100  | No stubs, no placeholders, no workarounds, no silent fallbacks |
| 2   | `communication.md`        | 70    | 1,750  | Plain language defaults, explain choices in business terms     |
| 3   | `agents.md`               | 95    | 2,400  | Specialist delegation, quality gates, parallel execution       |
| 4   | `security.md`             | 80    | 2,000  | No hardcoded secrets, parameterized queries, input validation  |
| 5   | `git-workflow.md`         | 50    | 1,250  | Conventional commits, branch naming, atomic commits            |
| 6   | `testing-policy.md`       | 90    | 2,250  | 3-tier testing, regression tests, coverage requirements        |
| 7   | `error-handling.md`       | 40    | 1,000  | Structured errors, correlation IDs, no stack trace exposure    |
| 8   | `naming-conventions.md`   | 35    | 875    | Variable naming, file naming, module naming standards          |
| 9   | `documentation.md`        | 30    | 750    | Version numbers match, no dead links, no placeholders          |
| 10  | `autonomous-execution.md` | 60    | 1,500  | No human-team framing, estimate in sessions not days           |
| 11  | `react-patterns.md`       | 110   | 2,750  | Component composition, hook patterns, state management         |
| 12  | `api-design.md`           | 95    | 2,375  | REST conventions, pagination, error responses                  |
| 13  | `database-patterns.md`    | 85    | 2,125  | ORM usage, migration patterns, query optimization              |
| 14  | `deployment.md`           | 75    | 1,875  | CI/CD pipeline, staging gates, rollback procedures             |
| 15  | `graphql-schema.md`       | 70    | 1,750  | Schema design, resolver patterns, subscription handling        |
| 16  | `auth-patterns.md`        | 65    | 1,625  | JWT handling, refresh tokens, session management               |
| 17  | `caching-strategy.md`     | 45    | 1,125  | Cache invalidation, TTL policies, cache-aside pattern          |
| 18  | `monitoring.md`           | 40    | 1,000  | Metrics collection, alerting thresholds, log aggregation       |
| 19  | `accessibility.md`        | 55    | 1,375  | WCAG compliance, ARIA patterns, keyboard navigation            |
| 20  | `i18n-patterns.md`        | 50    | 1,250  | Internationalization, locale handling, RTL support             |
| 21  | `performance.md`          | 60    | 1,500  | Bundle optimization, lazy loading, render performance          |
| 22  | `feature-flags.md`        | 35    | 875    | Flag lifecycle, rollout percentages, cleanup policy            |

**Architecture note:** The `kz` binary is compiled from Rust source. The baked-in base prompt is compiled into it (`system_prompt.rs`). External rules are read from disk when the session starts. After that, both parts stay the same during the session.

**How caching works here:** `kz` sends the full text again on every turn. The model provider caches the part that did not change since the last turn. This is true for the baked-in prompt **and** for the external rules. A cached token is cheaper than a new one, but it is not free. It also still takes up space in the context window. (Claude Code works in the same way: see [its public documentation](https://code.claude.com/docs/en/prompt-caching).)

## Task

1. Classify each of the 22 rules using the three-axis test. For each rule, evaluate:
   - **Project variance:** Does this rule change between projects, or is it universal to every `kz` user? (High variance = external. Low variance = bake candidate.)
   - **Load need:** Must the model see this rule in every session, or only when it works on some files?
   - **Editability need:** Do users need to read, modify, or override this rule? Or is it the agent's core personality that users should not see or change?

   Assign each rule a verdict: **BAKE** (move to `system_prompt.rs`), **KEEP EXTERNAL** (stays in `.kz/rules/`), or **SCOPE** (stays external but add `paths:` frontmatter to avoid loading globally).

2. Calculate the token budget under your proposed hybrid model. Report: (a) new baked-in total, (b) new external always-loaded total, (c) new external scoped total (loaded only when relevant), and (d) the context window that each model uses, compared to the current 51,900. Which of your moves saves tokens: baking or scoping?

3. Identify the rules that sit on the boundary — cases where the three-axis test does not give a clear answer. For each boundary case, explain the tension and make a judgment call with reasoning.

4. Address the counter-argument: "Baking rules into the binary makes them invisible and uneditable. This violates CO's principle that institutional knowledge should be living documents. Everything should stay external." In 2-3 sentences, explain why this argument is partially right and partially wrong, and where the boundary falls.

## Model Answer

**1. Three-axis classification:**

| #   | Rule                      | Project Variance                      | Load Need       | Editability Need                             | Verdict           |
| --- | ------------------------- | ------------------------------------- | --------------- | -------------------------------------------- | ----------------- |
| 1   | `zero-tolerance.md`       | Low — universal policy                | Every session   | Low — users should not weaken this           | **BAKE**          |
| 2   | `communication.md`        | Low — universal style                 | Every session   | Low — core personality                       | **BAKE**          |
| 3   | `agents.md`               | Low — universal orchestration         | Every session   | Low — framework behavior                     | **BAKE**          |
| 4   | `security.md`             | Low — universal policy                | Every session   | Low — users should not weaken security rules | **BAKE**          |
| 5   | `git-workflow.md`         | Low — universal conventions           | Every session   | Low — standard practice                      | **BAKE**          |
| 6   | `testing-policy.md`       | Medium — coverage thresholds vary     | Every session   | Medium — teams adjust thresholds             | **BOUNDARY**      |
| 7   | `error-handling.md`       | Low — universal pattern               | Every session   | Low — standard practice                      | **BAKE**          |
| 8   | `naming-conventions.md`   | Medium — some teams override          | Every session   | Medium — style preference                    | **BOUNDARY**      |
| 9   | `documentation.md`        | Low — universal hygiene               | Every session   | Low — standard practice                      | **BAKE**          |
| 10  | `autonomous-execution.md` | Low — universal framing               | Every session   | Low — core personality                       | **BAKE**          |
| 11  | `react-patterns.md`       | High — not all projects use React     | Only some files | High — framework-specific                    | **SCOPE**         |
| 12  | `api-design.md`           | Medium — conventions vary             | Most sessions   | High — team-specific conventions             | **KEEP EXTERNAL** |
| 13  | `database-patterns.md`    | High — ORM and DB vary                | Only some files | High — project-specific                      | **SCOPE**         |
| 14  | `deployment.md`           | High — CI/CD pipelines differ         | Only some files | High — environment-specific                  | **SCOPE**         |
| 15  | `graphql-schema.md`       | High — not all projects use GraphQL   | Only some files | High — schema-specific                       | **SCOPE**         |
| 16  | `auth-patterns.md`        | Medium — auth approaches vary         | Only some files | High — security model specific               | **SCOPE**         |
| 17  | `caching-strategy.md`     | High — caching varies by architecture | Only some files | High — infrastructure-specific               | **SCOPE**         |
| 18  | `monitoring.md`           | High — monitoring stacks differ       | Only some files | High — infrastructure-specific               | **SCOPE**         |
| 19  | `accessibility.md`        | Medium — required for web, not CLI    | Only some files | Medium — compliance requirements vary        | **SCOPE**         |
| 20  | `i18n-patterns.md`        | High — many projects are English-only | Only some files | High — project-specific                      | **SCOPE**         |
| 21  | `performance.md`          | Medium — patterns vary by stack       | Only some files | High — architecture-specific                 | **SCOPE**         |
| 22  | `feature-flags.md`        | High — not all projects use flags     | Only some files | High — tooling-specific                      | **SCOPE**         |

**Summary:** 8 BAKE, 1 KEEP EXTERNAL, 11 SCOPE, 2 BOUNDARY.

**2. Token budget under hybrid model:**

**(a) New baked-in total:**

Current baked: 2,800 tokens. Add 8 baked rules:

| Baked Rule                   | Tokens     |
| ---------------------------- | ---------- |
| `zero-tolerance.md`          | 2,100      |
| `communication.md`           | 1,750      |
| `agents.md`                  | 2,400      |
| `security.md`                | 2,000      |
| `git-workflow.md`            | 1,250      |
| `error-handling.md`          | 1,000      |
| `documentation.md`           | 750        |
| `autonomous-execution.md`    | 1,500      |
| **Subtotal new baked rules** | **12,750** |

New baked-in total: 2,800 + 12,750 = **15,550 tokens**. These rules are still sent on every turn. Baking moves them. It does not remove them.

**(b) New external always-loaded total:**

| Always-Loaded External                           | Tokens     |
| ------------------------------------------------ | ---------- |
| `.kz/CLAUDE.md`                                  | 2,200      |
| `api-design.md` (keep external, unscoped)        | 2,375      |
| Agents (4 files)                                 | 6,800      |
| Skills (8 files)                                 | 4,600      |
| Boundary decisions (see §3): `testing-policy.md` | 2,250      |
| Boundary decisions: `naming-conventions.md`      | 875        |
| **Subtotal**                                     | **19,100** |

**(c) New external scoped total (loaded only when relevant):**

| Scoped External | Tokens |
| --------------- | ------ |
| 11 scoped rules | 17,250 |

These 17,250 tokens load only when the user is editing files in the relevant directory. A session editing React components loads `react-patterns.md` (2,750) and `accessibility.md` (1,375) — an additional 4,125, not the full 17,250.

**(d) Context window used:**

| Model                                  | Calculation             | Always in context | Share of 200,000 |
| -------------------------------------- | ----------------------- | ----------------- | ---------------- |
| Current (all external, nothing scoped) | 2,800 + 49,100          | 51,900            | 26.0%            |
| Baked only (8 rules moved, no scoping) | 15,550 + 36,350         | 51,900            | 26.0%            |
| Hybrid + scoped, no scoped rule loaded | 15,550 + 19,100         | 34,650            | 17.3%            |
| Hybrid + scoped, React session         | 15,550 + 19,100 + 4,125 | 38,775            | 19.4%            |

**Scoping saves the tokens, not baking.** Moving 8 rules into the binary changes nothing in the total. Scoping 11 rules removes 17,250 tokens (33%) when none of them is needed, and 13,125 tokens (25%) in the React session.

**Money:** the saving in cost is also about 25-33%, because the same tokens are written to the cache once and read from it on later turns. Use the current price page of your provider for the exact cost. Example with the Claude prices of 24 December 2026: a cache write costs 1.25 times the normal input price, and a cache read costs between 0.025 and 0.1 times that price ([current prices](https://platform.claude.com/docs/en/about-claude/pricing)).

**Compaction:** the space for the conversation grows from 148,100 to 161,225 tokens in the React session. That is 9% more. So compaction comes a little later, but not three times later. The users reported turn 8-10 instead of turn 25-30. The rules alone cannot explain that difference. Look also at what else fills the window, for example large files and tool results.

**So why bake at all?** For control. Baked rules are the same for every user, and nobody can delete or weaken them by accident. The price is that a change needs a new release.

**3. Boundary cases:**

**`testing-policy.md` (2,250 tokens):**

- **Tension:** Testing policy is largely universal (3-tier testing, regression tests required), but coverage thresholds (80% general, 100% for security-critical) are project-specific. Some projects adjust these.
- **Judgment:** KEEP EXTERNAL (unscoped). The rule takes 2,250 tokens in either place, and the editability need is real — teams that ship to regulated environments raise coverage to 100% across the board, and teams in rapid prototyping phases temporarily lower it. Baking the thresholds would require recompilation to adjust. The universal parts (regression test policy, no mocking in integration tests) could theoretically be split out and baked, but splitting one rule into two files saves no tokens and adds maintenance work.

**`naming-conventions.md` (875 tokens):**

- **Tension:** Naming conventions feel universal (snake_case for Python, camelCase for JS), but some teams override them (a Java shop using `kz` might want PascalCase for classes). The rule is small (875 tokens), and baking it would save nothing.
- **Judgment:** KEEP EXTERNAL (unscoped). Teams can adjust naming without recompilation, and there is no token saving to weigh against that. If the file grew to 3,000+ tokens, the right move would be to shorten it or to scope it by language.

**4. Counter-argument response:**

The argument that baking violates CO's living-documents principle is right about external rules and wrong about universal rules. CO §13 (Layer 2 — Context) requires institutional knowledge to be living documents — but not all rules are institutional knowledge in the CO sense. Rules like `zero-tolerance.md` and `communication.md` are the agent's **core personality** — they define what the agent IS, not what a specific project needs. Users of one project do not need to edit it. The boundary falls at project variance: rules that change between projects are institutional knowledge (living, external, editable); rules that are universal across every project are personality (compiled, the same for everyone). The binary should still be able to print its baked rules, so that users can read them. Baking personality is not hiding knowledge — it is recognizing that some knowledge has graduated from "per-project convention" to "platform invariant."

## Scoring

| Criterion                                                                                             | Points |
| ----------------------------------------------------------------------------------------------------- | ------ |
| At least 6 of the 8 universal rules correctly classified as BAKE with low-variance rationale          | 2      |
| At least 8 of the 11 domain-specific rules correctly classified as SCOPE with high-variance rationale | 2      |
| Three-axis test applied consistently (each rule evaluated on all three axes, not just one)            | 1      |
| Token budget calculated with before/after comparison, and the saving is credited to scoping           | 2      |
| At least one boundary case identified with explicit tension and judgment call                         | 1      |
| Counter-argument addressed with nuance (not dismissed entirely or accepted entirely)                  | 1      |
| Answer states that cached tokens are cheaper, but not free, and still fill the context window         | 1      |
| **Total**                                                                                             | **10** |

## Extensions

- **Variant A (multi-model envelope):** The `kz` CLI supports both Claude (200K context) and a smaller model (32K context). On the smaller model, the 51,900 always-loaded tokens are 162% of the context window — they do not fit. Baking does not help, because baked rules also take space. The practitioner must design a smaller rule set for this model: scope more rules, shorten the rules that stay, and drop what a hook can enforce. This forces the practitioner to re-run the three-axis test with a fourth axis: model-context-budget pressure. Rules that were KEEP EXTERNAL for the 200K model may flip to SCOPE for the 32K model.
- **Variant B (bake-then-override architecture):** Instead of the binary bake-or-external decision, design a layered architecture where baked rules serve as defaults that external rules can override. A project that needs different naming conventions places a `naming-conventions.md` in `.kz/rules/` that takes precedence over the baked default. The practitioner must design the override semantics (full replacement? merge? conflict detection?) and calculate whether the override mechanism itself adds more complexity than it is worth.
