# FORGE Drill Library

**82 drill specs** extracted from the skill atom catalog. Each drill spec captures the "How to drill it" section from its source atom as a structured, reusable practice unit.

**Which file do I use?** To practise, open the full drill in `exemplars/`. It has everything you need: setup, task, model answer, and scoring. The files in `specs/` are short design notes for course builders. Some of them name journal entries that are not public.

## Directory structure

```
drills/
  specs/          # 82 drill spec files (57 COC + 10 COR + 15 COE, frontmatter + drill text)
  exemplars/      # 82 fully expanded exemplar drills (57 COC + 10 COR + 15 COE)
  README.md       # This index
```

## Index by craft area

### attend-how (35 drills)

| Drill ID    | Name                                                              | Modality      | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------ | ---- |
| DR-SC-A-002 | Frontend mock data detection                                      | build         | advanced     | 45m  |
| DR-SC-A-003 | Defense-in-depth codification across multiple artifact locations  | drill         | intermediate | 30m  |
| DR-SC-A-004 | Layer 3 hook security audit                                       | case          | intermediate | 30m  |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs              | case          | intermediate | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                                | drill         | intermediate | 30m  |
| DR-SC-A-007 | Zero-config security audit                                        | drill         | intermediate | 30m  |
| DR-SC-A-011 | Framework-first check before building new functionality           | drill         | intermediate | 30m  |
| DR-SC-B-008 | Convergence-as-validation across independent reds                 | observation   | intermediate | 30m  |
| DR-SC-B-010 | Cross-repo divergence audit with numbered drift-gap list          | brokerage-rep | intermediate | 30m  |
| DR-SC-B-013 | Map cross-workspace dependency surface before parallelizing       | brokerage-rep | intermediate | 30m  |
| DR-SC-B-016 | Audit cross-language parity bidirectionally — the other SDK may b | brokerage-rep | intermediate | 30m  |
| DR-SC-P-001 | Identify adjacent-but-disconnected modules as spec conformance ga | case          | intermediate | 30m  |
| DR-SC-P-002 | Run empirical model-vs-rule ablation in a clean-room environment  | build         | advanced     | 45m  |
| DR-SC-P-003 | Write cross-feature interaction tests before individual feature t | drill         | beginner     | 15m  |
| DR-SC-P-004 | Label every file with a disposition before starting implementatio | drill         | beginner     | 15m  |
| DR-SC-P-005 | Diagnose friction-gradient inversions where the best API has the  | case          | intermediate | 30m  |
| DR-SC-P-007 | Define session completion state before starting, not after conver | drill         | intermediate | 30m  |
| DR-SC-P-008 | Trace deep dependency chains to find where a single broken link b | case          | intermediate | 30m  |
| DR-SC-P-009 | Treat architecture documents as testable claims against the actua | drill         | beginner     | 15m  |
| DR-SC-P-010 | Red team CI, auth, and release processes for timing-dependent fai | drill         | beginner     | 15m  |
| DR-SC-P-011 | Detect when an audit categorization method is structurally blind  | case          | intermediate | 30m  |
| DR-SC-P-013 | Treat internal estimate inconsistency as a high-confidence signal | drill         | beginner     | 15m  |
| DR-SC-P-016 | Detect overcorrection in both directions as a single contaminatio | case          | intermediate | 30m  |
| DR-SC-P-017 | Detect false-positive learning pipelines that report healthy metr | case          | intermediate | 30m  |
| DR-SC-P-022 | Author rules for the weakest model in the deployment envelope, no | case          | intermediate | 30m  |
| DR-SC-P-025 | Tier-ranked literature search                                     | drill         | intermediate | 30m  |
| DR-SC-P-029 | Post-publication gap check                                        | drill         | intermediate | 30m  |
| DR-SC-P-030 | Academic register calibration                                     | case          | intermediate | 30m  |
| DR-SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)                | drill         | advanced     | 45m  |
| DR-SC-P-038 | Design a meta-assessment for knowledge transfer (Level 4)         | drill         | advanced     | 45m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels            | drill         | intermediate | 30m  |
| DR-SC-P-040 | Design an assessment agent ensemble with model tier selection     | drill         | intermediate | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline                  | drill         | beginner     | 30m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design                  | drill         | intermediate | 30m  |
| DR-SC-P-049 | Define observation targets for educational knowledge growth       | drill         | advanced     | 45m  |

### attend-when (7 drills)

| Drill ID    | Name                                                              | Modality      | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------ | ---- |
| DR-SC-B-005 | Spec-to-code conformance audit                                    | brokerage-rep | intermediate | 30m  |
| DR-SC-B-006 | Multi-round red team to numeric convergence                       | brokerage-rep | intermediate | 30m  |
| DR-SC-B-008 | Convergence-as-validation across independent reds                 | observation   | intermediate | 30m  |
| DR-SC-P-017 | Detect false-positive learning pipelines that report healthy metr | case          | intermediate | 30m  |
| DR-SC-P-019 | Verify session-start continuity reaches the model, not just the t | drill         | intermediate | 30m  |
| DR-SC-P-020 | Treat the second occurrence of a drift class as a structural sign | case          | intermediate | 30m  |
| DR-SC-P-024 | Intervene when a temporary workaround accumulates its second cons | case          | intermediate | 30m  |

### behaviour (2 drills)

| Drill ID    | Name                                                              | Modality | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | -------- | ------------ | ---- |
| DR-SC-P-016 | Detect overcorrection in both directions as a single contaminatio | case     | intermediate | 30m  |
| DR-SC-P-022 | Author rules for the weakest model in the deployment envelope, no | case     | intermediate | 30m  |

### institutional-memory (22 drills)

| Drill ID    | Name                                                              | Modality      | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------ | ---- |
| DR-SC-A-001 | Codify-with-explicit-NOT-codified                                 | drill         | beginner     | 15m  |
| DR-SC-A-003 | Defense-in-depth codification across multiple artifact locations  | drill         | intermediate | 30m  |
| DR-SC-A-009 | Progressive disclosure architecture for CC artifacts              | drill         | beginner     | 15m  |
| DR-SC-A-010 | Token budget — baked-in vs external boundary decision             | case          | intermediate | 30m  |
| DR-SC-A-012 | Author CLAUDE.md as the Layer 2 master directive                  | build         | advanced     | 45m  |
| DR-SC-A-013 | Design agent specialisation routing as explicit Layer 1 Intent    | build         | advanced     | 45m  |
| DR-SC-A-014 | Decompose milestones with hard-blocking approval gates            | drill         | intermediate | 30m  |
| DR-SC-A-015 | Structure the Layer 2 institutional knowledge corpus by artifact  | build         | advanced     | 45m  |
| DR-SC-B-001 | Read-then-merge sync semantics                                    | brokerage-rep | intermediate | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted           | brokerage-rep | intermediate | 30m  |
| DR-SC-B-003 | Variant classification — single-sentence test rule                | drill         | beginner     | 15m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework work)     | brokerage-rep | intermediate | 30m  |
| DR-SC-B-005 | Spec-to-code conformance audit                                    | brokerage-rep | intermediate | 30m  |
| DR-SC-B-007 | Worktree-per-agent for safe parallel execution                    | build         | advanced     | 45m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                                      | brokerage-rep | intermediate | 30m  |
| DR-SC-B-010 | Cross-repo divergence audit with numbered drift-gap list          | brokerage-rep | intermediate | 30m  |
| DR-SC-B-011 | Version tracking cascade across the repo chain                    | brokerage-rep | intermediate | 30m  |
| DR-SC-B-012 | Automate manifest-to-filesystem parity check and halt on stalenes | drill         | beginner     | 15m  |
| DR-SC-B-014 | Journal decision reversals with explicit supersession references  | brokerage-rep | intermediate | 30m  |
| DR-SC-B-017 | Assign verification-gradient zone explicitly before delegating to | brokerage-rep | intermediate | 30m  |
| DR-SC-P-019 | Verify session-start continuity reaches the model, not just the t | drill         | intermediate | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions            | drill         | intermediate | 30m  |

### intervene-how (25 drills)

| Drill ID    | Name                                                              | Modality      | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------ | ---- |
| DR-SC-A-002 | Frontend mock data detection                                      | build         | advanced     | 45m  |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs              | case          | intermediate | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                                | drill         | intermediate | 30m  |
| DR-SC-A-007 | Zero-config security audit                                        | drill         | intermediate | 30m  |
| DR-SC-A-008 | Rule classification — critical vs advisory                        | drill         | beginner     | 15m  |
| DR-SC-A-013 | Design agent specialisation routing as explicit Layer 1 Intent    | build         | advanced     | 45m  |
| DR-SC-A-014 | Decompose milestones with hard-blocking approval gates            | drill         | intermediate | 30m  |
| DR-SC-B-007 | Worktree-per-agent for safe parallel execution                    | build         | advanced     | 45m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                                      | brokerage-rep | intermediate | 30m  |
| DR-SC-B-018 | Separate the policy decision point from the policy enforcement po | brokerage-rep | intermediate | 30m  |
| DR-SC-P-018 | Split a multi-session blocker into fast-unblock and parallel-comp | drill         | beginner     | 15m  |
| DR-SC-P-021 | Grep the entire repo for dangling references immediately after ev | drill         | beginner     | 15m  |
| DR-SC-P-023 | Insert a gating workspace at integration seams rather than adding | drill         | beginner     | 15m  |
| DR-SC-P-035 | Configure a full-constraint assessment (Spectrum Level 1)         | drill         | beginner     | 30m  |
| DR-SC-P-036 | Design a partial-freedom assessment (Spectrum Level 2)            | drill         | intermediate | 30m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels            | drill         | intermediate | 30m  |
| DR-SC-P-040 | Design an assessment agent ensemble with model tier selection     | drill         | intermediate | 30m  |
| DR-SC-P-041 | Run the four-phase instructor assessment workflow                 | drill         | intermediate | 45m  |
| DR-SC-P-042 | Configure approval gates with evidence requirements               | drill         | intermediate | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline                  | drill         | beginner     | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions            | drill         | intermediate | 30m  |
| DR-SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment         | drill         | intermediate | 30m  |
| DR-SC-P-046 | Implement hash chain integrity for academic assessment            | drill         | advanced     | 45m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design                  | drill         | intermediate | 30m  |
| DR-SC-P-048 | Assess by deliberation log, not final output                      | drill         | intermediate | 30m  |

### intervene-when (14 drills)

| Drill ID    | Name                                                              | Modality      | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------ | ---- |
| DR-SC-A-004 | Layer 3 hook security audit                                       | case          | intermediate | 30m  |
| DR-SC-A-011 | Framework-first check before building new functionality           | drill         | intermediate | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted           | brokerage-rep | intermediate | 30m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework work)     | brokerage-rep | intermediate | 30m  |
| DR-SC-B-006 | Multi-round red team to numeric convergence                       | brokerage-rep | intermediate | 30m  |
| DR-SC-B-015 | Reinterpret MUST rules from "human performs" to "human approves"  | brokerage-rep | intermediate | 30m  |
| DR-SC-B-017 | Assign verification-gradient zone explicitly before delegating to | brokerage-rep | intermediate | 30m  |
| DR-SC-P-005 | Diagnose friction-gradient inversions where the best API has the  | case          | intermediate | 30m  |
| DR-SC-P-006 | Decide whether new functionality is a module inside an existing p | case          | intermediate | 30m  |
| DR-SC-P-007 | Define session completion state before starting, not after conver | drill         | intermediate | 30m  |
| DR-SC-P-012 | Decide whether to demote or strengthen a rule when ablation shows | case          | intermediate | 30m  |
| DR-SC-P-014 | Distinguish pre-existing failures from pre-existing gaps when app | case          | intermediate | 30m  |
| DR-SC-P-024 | Intervene when a temporary workaround accumulates its second cons | case          | intermediate | 30m  |
| DR-SC-P-041 | Run the four-phase instructor assessment workflow                 | drill         | intermediate | 45m  |

### prompt (1 drills)

| Drill ID    | Name                                                              | Modality | Difficulty | Time |
| ----------- | ----------------------------------------------------------------- | -------- | ---------- | ---- |
| DR-SC-P-015 | End complex prompts with "what would invalidate this?" rather tha | drill    | beginner   | 15m  |

### judge (4 drills)

| Drill ID    | Name                        | Modality | Difficulty   | Time |
| ----------- | --------------------------- | -------- | ------------ | ---- |
| DR-SC-P-026 | Citation integrity audit    | case     | intermediate | 30m  |
| DR-SC-P-027 | Hostile reviewer simulation | drill    | intermediate | 30m  |
| DR-SC-P-033 | Reflexivity diagnosis       | case     | intermediate | 30m  |
| DR-SC-P-034 | Overclaim prevention        | drill    | intermediate | 30m  |

### decide (4 drills)

| Drill ID    | Name                                                      | Modality | Difficulty   | Time |
| ----------- | --------------------------------------------------------- | -------- | ------------ | ---- |
| DR-SC-P-028 | Multi-perspective synthesis                               | case     | intermediate | 30m  |
| DR-SC-P-031 | Venue strategy as constraint envelope                     | case     | intermediate | 30m  |
| DR-SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)        | drill    | advanced     | 45m  |
| DR-SC-P-038 | Design a meta-assessment for knowledge transfer (Level 4) | drill    | advanced     | 45m  |

### act-communicate (1 drills)

| Drill ID    | Name                                 | Modality | Difficulty   | Time |
| ----------- | ------------------------------------ | -------- | ------------ | ---- |
| DR-SC-P-032 | Margin note as deliberation artifact | drill    | intermediate | 30m  |

### attend-what (4 drills)

| Drill ID    | Name                                                        | Modality | Difficulty   | Time |
| ----------- | ----------------------------------------------------------- | -------- | ------------ | ---- |
| DR-SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment   | drill    | intermediate | 30m  |
| DR-SC-P-046 | Implement hash chain integrity for academic assessment      | drill    | advanced     | 45m  |
| DR-SC-P-048 | Assess by deliberation log, not final output                | drill    | intermediate | 30m  |
| DR-SC-P-049 | Define observation targets for educational knowledge growth | drill    | advanced     | 45m  |

## COR Application — Research Craft (10 drills)

Full drill specs and exemplar drills for the COR (CO for Research) application pass. These cover academic writing and research craft skills. Drill specs in `drills/specs/`, exemplars in `drills/exemplars/`.

| Drill ID    | Name                                  | Craft area      | Modality | Difficulty   | Time |
| ----------- | ------------------------------------- | --------------- | -------- | ------------ | ---- |
| DR-SC-P-025 | Tier-ranked literature search         | attend-how      | drill    | intermediate | 30m  |
| DR-SC-P-026 | Citation integrity audit              | judge           | case     | intermediate | 30m  |
| DR-SC-P-027 | Hostile reviewer simulation           | judge           | drill    | intermediate | 30m  |
| DR-SC-P-028 | Multi-perspective synthesis           | decide          | case     | intermediate | 30m  |
| DR-SC-P-029 | Post-publication gap check            | attend-how      | drill    | intermediate | 30m  |
| DR-SC-P-030 | Academic register calibration         | attend-how      | case     | intermediate | 30m  |
| DR-SC-P-031 | Venue strategy as constraint envelope | decide          | case     | intermediate | 30m  |
| DR-SC-P-032 | Margin note as deliberation artifact  | act-communicate | drill    | intermediate | 30m  |
| DR-SC-P-033 | Reflexivity diagnosis                 | judge           | case     | intermediate | 30m  |
| DR-SC-P-034 | Overclaim prevention                  | judge           | drill    | intermediate | 30m  |

**Spec lineage**: All 10 drills derive from CO §13 (Layer 2 — Context) via COR application. Primary spec concepts: CO §17 (Single Source of Truth — applied to citation integrity), CO §49 (Enforcement Reliability — applied to claim verification), CARE §6 (Trust Verification Bridge — applied to peer review).

## COE Application — Education Craft (15 drills)

Full drill specs and exemplar drills for the COE (CO for Education) application pass. These cover assessment design, educational agent configuration, academic integrity, and knowledge growth observation skills. Drill specs in `drills/specs/`, exemplars in `drills/exemplars/`. The source atoms are all `draft`, the scenarios are fictional, and numbers are examples unless a source is credited.

| Drill ID    | Name                                                          | Craft area                    | Modality | Difficulty   | Time |
| ----------- | ------------------------------------------------------------- | ----------------------------- | -------- | ------------ | ---- |
| DR-SC-P-035 | Configure a full-constraint assessment (Spectrum Level 1)     | intervene-how                 | drill    | beginner     | 30m  |
| DR-SC-P-036 | Design a partial-freedom assessment (Spectrum Level 2)        | intervene-how                 | drill    | intermediate | 30m  |
| DR-SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)            | decide, attend-how            | drill    | advanced     | 45m  |
| DR-SC-P-038 | Design a meta-assessment for knowledge transfer (Level 4)     | decide, attend-how            | drill    | advanced     | 45m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels        | attend-how, intervene-how     | drill    | intermediate | 30m  |
| DR-SC-P-040 | Design an assessment agent ensemble with model tier selection | intervene-how, attend-how     | drill    | intermediate | 30m  |
| DR-SC-P-041 | Run the four-phase instructor assessment workflow             | intervene-how, intervene-when | drill    | intermediate | 45m  |
| DR-SC-P-042 | Configure approval gates with evidence requirements           | intervene-how                 | drill    | intermediate | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline              | intervene-how, attend-how     | drill    | beginner     | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions        | intervene-how                 | drill    | intermediate | 30m  |
| DR-SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment     | intervene-how, attend-what    | drill    | intermediate | 30m  |
| DR-SC-P-046 | Implement hash chain integrity for academic assessment        | intervene-how, attend-what    | drill    | advanced     | 45m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design              | attend-how, intervene-how     | drill    | intermediate | 30m  |
| DR-SC-P-048 | Assess by deliberation log, not final output                  | intervene-how, attend-what    | drill    | intermediate | 30m  |
| DR-SC-P-049 | Define observation targets for educational knowledge growth   | attend-what, attend-how       | drill    | advanced     | 45m  |

**Spec lineage**: All 15 drills derive from CO § Step 1 Domain Analysis (COE Spectrum) and CO § Layer 3-5 via COE application. Primary spec concepts: CO § COE Spectrum (4-level student freedom progression), CO § Layer 3 Guardrails (anti-amnesia, hash chain integrity), CO § Layer 4 Instructions (instructor assessment workflow, approval gates), CO § Layer 5 Learning (observation targets), CARE § Dual Plane (recursive application to education), EATP § Trust Lineage Chain (audit anchors, genesis records).

## Index by practice modality

### brokerage-rep (14 drills)

| Drill ID    | Name                                                              | Craft area                           | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ------------------------------------ | ------------ | ---- |
| DR-SC-B-001 | Read-then-merge sync semantics                                    | institutional-memory                 | intermediate | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted           | institutional-memory, intervene-when | intermediate | 30m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework work)     | intervene-when, institutional-memory | intermediate | 30m  |
| DR-SC-B-005 | Spec-to-code conformance audit                                    | attend-when, institutional-memory    | intermediate | 30m  |
| DR-SC-B-006 | Multi-round red team to numeric convergence                       | attend-when, intervene-when          | intermediate | 30m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                                      | intervene-how, institutional-memory  | intermediate | 30m  |
| DR-SC-B-010 | Cross-repo divergence audit with numbered drift-gap list          | attend-how, institutional-memory     | intermediate | 30m  |
| DR-SC-B-011 | Version tracking cascade across the repo chain                    | institutional-memory                 | intermediate | 30m  |
| DR-SC-B-013 | Map cross-workspace dependency surface before parallelizing       | attend-how                           | intermediate | 30m  |
| DR-SC-B-014 | Journal decision reversals with explicit supersession references  | institutional-memory                 | intermediate | 30m  |
| DR-SC-B-015 | Reinterpret MUST rules from "human performs" to "human approves"  | intervene-when                       | intermediate | 30m  |
| DR-SC-B-016 | Audit cross-language parity bidirectionally — the other SDK may b | attend-how                           | intermediate | 30m  |
| DR-SC-B-017 | Assign verification-gradient zone explicitly before delegating to | intervene-when, institutional-memory | intermediate | 30m  |
| DR-SC-B-018 | Separate the policy decision point from the policy enforcement po | intervene-how                        | intermediate | 30m  |

### build (6 drills)

| Drill ID    | Name                                                             | Craft area                          | Difficulty | Time |
| ----------- | ---------------------------------------------------------------- | ----------------------------------- | ---------- | ---- |
| DR-SC-A-002 | Frontend mock data detection                                     | attend-how, intervene-how           | advanced   | 45m  |
| DR-SC-A-012 | Author CLAUDE.md as the Layer 2 master directive                 | institutional-memory                | advanced   | 45m  |
| DR-SC-A-013 | Design agent specialisation routing as explicit Layer 1 Intent   | intervene-how, institutional-memory | advanced   | 45m  |
| DR-SC-A-015 | Structure the Layer 2 institutional knowledge corpus by artifact | institutional-memory                | advanced   | 45m  |
| DR-SC-B-007 | Worktree-per-agent for safe parallel execution                   | institutional-memory, intervene-how | advanced   | 45m  |
| DR-SC-P-002 | Run empirical model-vs-rule ablation in a clean-room environment | attend-how                          | advanced   | 45m  |

### case (20 drills)

| Drill ID    | Name                                                              | Craft area                  | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | --------------------------- | ------------ | ---- |
| DR-SC-A-004 | Layer 3 hook security audit                                       | attend-how, intervene-when  | intermediate | 30m  |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs              | attend-how, intervene-how   | intermediate | 30m  |
| DR-SC-A-010 | Token budget — baked-in vs external boundary decision             | institutional-memory        | intermediate | 30m  |
| DR-SC-P-001 | Identify adjacent-but-disconnected modules as spec conformance ga | attend-how                  | intermediate | 30m  |
| DR-SC-P-005 | Diagnose friction-gradient inversions where the best API has the  | attend-how, intervene-when  | intermediate | 30m  |
| DR-SC-P-006 | Decide whether new functionality is a module inside an existing p | intervene-when              | intermediate | 30m  |
| DR-SC-P-008 | Trace deep dependency chains to find where a single broken link b | attend-how                  | intermediate | 30m  |
| DR-SC-P-011 | Detect when an audit categorization method is structurally blind  | attend-how                  | intermediate | 30m  |
| DR-SC-P-012 | Decide whether to demote or strengthen a rule when ablation shows | intervene-when              | intermediate | 30m  |
| DR-SC-P-014 | Distinguish pre-existing failures from pre-existing gaps when app | intervene-when              | intermediate | 30m  |
| DR-SC-P-016 | Detect overcorrection in both directions as a single contaminatio | behaviour, attend-how       | intermediate | 30m  |
| DR-SC-P-017 | Detect false-positive learning pipelines that report healthy metr | attend-how, attend-when     | intermediate | 30m  |
| DR-SC-P-020 | Treat the second occurrence of a drift class as a structural sign | attend-when                 | intermediate | 30m  |
| DR-SC-P-022 | Author rules for the weakest model in the deployment envelope, no | behaviour, attend-how       | intermediate | 30m  |
| DR-SC-P-024 | Intervene when a temporary workaround accumulates its second cons | attend-when, intervene-when | intermediate | 30m  |
| DR-SC-P-026 | Citation integrity audit                                          | judge                       | intermediate | 30m  |
| DR-SC-P-028 | Multi-perspective synthesis                                       | decide                      | intermediate | 30m  |
| DR-SC-P-030 | Academic register calibration                                     | attend-how                  | intermediate | 30m  |
| DR-SC-P-031 | Venue strategy as constraint envelope                             | decide                      | intermediate | 30m  |
| DR-SC-P-033 | Reflexivity diagnosis                                             | judge                       | intermediate | 30m  |

### drill (41 drills)

| Drill ID    | Name                                                              | Craft area                          | Difficulty   | Time |
| ----------- | ----------------------------------------------------------------- | ----------------------------------- | ------------ | ---- |
| DR-SC-A-001 | Codify-with-explicit-NOT-codified                                 | institutional-memory                | beginner     | 15m  |
| DR-SC-A-003 | Defense-in-depth codification across multiple artifact locations  | institutional-memory, attend-how    | intermediate | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                                | attend-how, intervene-how           | intermediate | 30m  |
| DR-SC-A-007 | Zero-config security audit                                        | attend-how, intervene-how           | intermediate | 30m  |
| DR-SC-A-008 | Rule classification — critical vs advisory                        | intervene-how                       | beginner     | 15m  |
| DR-SC-A-009 | Progressive disclosure architecture for CC artifacts              | institutional-memory                | beginner     | 15m  |
| DR-SC-A-011 | Framework-first check before building new functionality           | intervene-when, attend-how          | intermediate | 30m  |
| DR-SC-A-014 | Decompose milestones with hard-blocking approval gates            | intervene-how, institutional-memory | intermediate | 30m  |
| DR-SC-B-003 | Variant classification — single-sentence test rule                | institutional-memory                | beginner     | 15m  |
| DR-SC-B-012 | Automate manifest-to-filesystem parity check and halt on stalenes | institutional-memory                | beginner     | 15m  |
| DR-SC-P-003 | Write cross-feature interaction tests before individual feature t | attend-how                          | beginner     | 15m  |
| DR-SC-P-004 | Label every file with a disposition before starting implementatio | attend-how                          | beginner     | 15m  |
| DR-SC-P-007 | Define session completion state before starting, not after conver | attend-how, intervene-when          | intermediate | 30m  |
| DR-SC-P-009 | Treat architecture documents as testable claims against the actua | attend-how                          | beginner     | 15m  |
| DR-SC-P-010 | Red team CI, auth, and release processes for timing-dependent fai | attend-how                          | beginner     | 15m  |
| DR-SC-P-013 | Treat internal estimate inconsistency as a high-confidence signal | attend-how                          | beginner     | 15m  |
| DR-SC-P-015 | End complex prompts with "what would invalidate this?" rather tha | prompt                              | beginner     | 15m  |
| DR-SC-P-018 | Split a multi-session blocker into fast-unblock and parallel-comp | intervene-how                       | beginner     | 15m  |
| DR-SC-P-019 | Verify session-start continuity reaches the model, not just the t | attend-when, institutional-memory   | intermediate | 30m  |
| DR-SC-P-021 | Grep the entire repo for dangling references immediately after ev | intervene-how                       | beginner     | 15m  |
| DR-SC-P-023 | Insert a gating workspace at integration seams rather than adding | intervene-how                       | beginner     | 15m  |
| DR-SC-P-025 | Tier-ranked literature search                                     | attend-how                          | intermediate | 30m  |
| DR-SC-P-027 | Hostile reviewer simulation                                       | judge                               | intermediate | 30m  |
| DR-SC-P-029 | Post-publication gap check                                        | attend-how                          | intermediate | 30m  |
| DR-SC-P-032 | Margin note as deliberation artifact                              | act-communicate                     | intermediate | 30m  |
| DR-SC-P-034 | Overclaim prevention                                              | judge                               | intermediate | 30m  |
| DR-SC-P-035 | Configure a full-constraint assessment (Spectrum Level 1)         | intervene-how                       | beginner     | 30m  |
| DR-SC-P-036 | Design a partial-freedom assessment (Spectrum Level 2)            | intervene-how                       | intermediate | 30m  |
| DR-SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)                | decide, attend-how                  | advanced     | 45m  |
| DR-SC-P-038 | Design a meta-assessment for knowledge transfer (Level 4)         | decide, attend-how                  | advanced     | 45m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels            | attend-how, intervene-how           | intermediate | 30m  |
| DR-SC-P-040 | Design an assessment agent ensemble with model tier selection     | intervene-how, attend-how           | intermediate | 30m  |
| DR-SC-P-041 | Run the four-phase instructor assessment workflow                 | intervene-how, intervene-when       | intermediate | 45m  |
| DR-SC-P-042 | Configure approval gates with evidence requirements               | intervene-how                       | intermediate | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline                  | intervene-how, attend-how           | beginner     | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions            | intervene-how                       | intermediate | 30m  |
| DR-SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment         | intervene-how, attend-what          | intermediate | 30m  |
| DR-SC-P-046 | Implement hash chain integrity for academic assessment            | intervene-how, attend-what          | advanced     | 45m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design                  | attend-how, intervene-how           | intermediate | 30m  |
| DR-SC-P-048 | Assess by deliberation log, not final output                      | intervene-how, attend-what          | intermediate | 30m  |
| DR-SC-P-049 | Define observation targets for educational knowledge growth       | attend-what, attend-how             | advanced     | 45m  |

### observation (1 drills)

| Drill ID    | Name                                              | Craft area              | Difficulty   | Time |
| ----------- | ------------------------------------------------- | ----------------------- | ------------ | ---- |
| DR-SC-B-008 | Convergence-as-validation across independent reds | attend-how, attend-when | intermediate | 30m  |

## Index by difficulty

### beginner (16 drills)

| Drill ID    | Name                                                              | Modality | Craft area                | Time |
| ----------- | ----------------------------------------------------------------- | -------- | ------------------------- | ---- |
| DR-SC-A-001 | Codify-with-explicit-NOT-codified                                 | drill    | institutional-memory      | 15m  |
| DR-SC-A-008 | Rule classification — critical vs advisory                        | drill    | intervene-how             | 15m  |
| DR-SC-A-009 | Progressive disclosure architecture for CC artifacts              | drill    | institutional-memory      | 15m  |
| DR-SC-B-003 | Variant classification — single-sentence test rule                | drill    | institutional-memory      | 15m  |
| DR-SC-B-012 | Automate manifest-to-filesystem parity check and halt on stalenes | drill    | institutional-memory      | 15m  |
| DR-SC-P-003 | Write cross-feature interaction tests before individual feature t | drill    | attend-how                | 15m  |
| DR-SC-P-004 | Label every file with a disposition before starting implementatio | drill    | attend-how                | 15m  |
| DR-SC-P-009 | Treat architecture documents as testable claims against the actua | drill    | attend-how                | 15m  |
| DR-SC-P-010 | Red team CI, auth, and release processes for timing-dependent fai | drill    | attend-how                | 15m  |
| DR-SC-P-013 | Treat internal estimate inconsistency as a high-confidence signal | drill    | attend-how                | 15m  |
| DR-SC-P-015 | End complex prompts with "what would invalidate this?" rather tha | drill    | prompt                    | 15m  |
| DR-SC-P-018 | Split a multi-session blocker into fast-unblock and parallel-comp | drill    | intervene-how             | 15m  |
| DR-SC-P-021 | Grep the entire repo for dangling references immediately after ev | drill    | intervene-how             | 15m  |
| DR-SC-P-023 | Insert a gating workspace at integration seams rather than adding | drill    | intervene-how             | 15m  |
| DR-SC-P-035 | Configure a full-constraint assessment (Spectrum Level 1)         | drill    | intervene-how             | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline                  | drill    | intervene-how, attend-how | 30m  |

### intermediate (56 drills)

| Drill ID    | Name                                                              | Modality      | Craft area                           | Time |
| ----------- | ----------------------------------------------------------------- | ------------- | ------------------------------------ | ---- |
| DR-SC-A-003 | Defense-in-depth codification across multiple artifact locations  | drill         | institutional-memory, attend-how     | 30m  |
| DR-SC-A-004 | Layer 3 hook security audit                                       | case          | attend-how, intervene-when           | 30m  |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs              | case          | attend-how, intervene-how            | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                                | drill         | attend-how, intervene-how            | 30m  |
| DR-SC-A-007 | Zero-config security audit                                        | drill         | attend-how, intervene-how            | 30m  |
| DR-SC-A-010 | Token budget — baked-in vs external boundary decision             | case          | institutional-memory                 | 30m  |
| DR-SC-A-011 | Framework-first check before building new functionality           | drill         | intervene-when, attend-how           | 30m  |
| DR-SC-A-014 | Decompose milestones with hard-blocking approval gates            | drill         | intervene-how, institutional-memory  | 30m  |
| DR-SC-B-001 | Read-then-merge sync semantics                                    | brokerage-rep | institutional-memory                 | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted           | brokerage-rep | institutional-memory, intervene-when | 30m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework work)     | brokerage-rep | intervene-when, institutional-memory | 30m  |
| DR-SC-B-005 | Spec-to-code conformance audit                                    | brokerage-rep | attend-when, institutional-memory    | 30m  |
| DR-SC-B-006 | Multi-round red team to numeric convergence                       | brokerage-rep | attend-when, intervene-when          | 30m  |
| DR-SC-B-008 | Convergence-as-validation across independent reds                 | observation   | attend-how, attend-when              | 30m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                                      | brokerage-rep | intervene-how, institutional-memory  | 30m  |
| DR-SC-B-010 | Cross-repo divergence audit with numbered drift-gap list          | brokerage-rep | attend-how, institutional-memory     | 30m  |
| DR-SC-B-011 | Version tracking cascade across the repo chain                    | brokerage-rep | institutional-memory                 | 30m  |
| DR-SC-B-013 | Map cross-workspace dependency surface before parallelizing       | brokerage-rep | attend-how                           | 30m  |
| DR-SC-B-014 | Journal decision reversals with explicit supersession references  | brokerage-rep | institutional-memory                 | 30m  |
| DR-SC-B-015 | Reinterpret MUST rules from "human performs" to "human approves"  | brokerage-rep | intervene-when                       | 30m  |
| DR-SC-B-016 | Audit cross-language parity bidirectionally — the other SDK may b | brokerage-rep | attend-how                           | 30m  |
| DR-SC-B-017 | Assign verification-gradient zone explicitly before delegating to | brokerage-rep | intervene-when, institutional-memory | 30m  |
| DR-SC-B-018 | Separate the policy decision point from the policy enforcement po | brokerage-rep | intervene-how                        | 30m  |
| DR-SC-P-001 | Identify adjacent-but-disconnected modules as spec conformance ga | case          | attend-how                           | 30m  |
| DR-SC-P-005 | Diagnose friction-gradient inversions where the best API has the  | case          | attend-how, intervene-when           | 30m  |
| DR-SC-P-006 | Decide whether new functionality is a module inside an existing p | case          | intervene-when                       | 30m  |
| DR-SC-P-007 | Define session completion state before starting, not after conver | drill         | attend-how, intervene-when           | 30m  |
| DR-SC-P-008 | Trace deep dependency chains to find where a single broken link b | case          | attend-how                           | 30m  |
| DR-SC-P-011 | Detect when an audit categorization method is structurally blind  | case          | attend-how                           | 30m  |
| DR-SC-P-012 | Decide whether to demote or strengthen a rule when ablation shows | case          | intervene-when                       | 30m  |
| DR-SC-P-014 | Distinguish pre-existing failures from pre-existing gaps when app | case          | intervene-when                       | 30m  |
| DR-SC-P-016 | Detect overcorrection in both directions as a single contaminatio | case          | behaviour, attend-how                | 30m  |
| DR-SC-P-017 | Detect false-positive learning pipelines that report healthy metr | case          | attend-how, attend-when              | 30m  |
| DR-SC-P-019 | Verify session-start continuity reaches the model, not just the t | drill         | attend-when, institutional-memory    | 30m  |
| DR-SC-P-020 | Treat the second occurrence of a drift class as a structural sign | case          | attend-when                          | 30m  |
| DR-SC-P-022 | Author rules for the weakest model in the deployment envelope, no | case          | behaviour, attend-how                | 30m  |
| DR-SC-P-024 | Intervene when a temporary workaround accumulates its second cons | case          | attend-when, intervene-when          | 30m  |
| DR-SC-P-025 | Tier-ranked literature search                                     | drill         | attend-how                           | 30m  |
| DR-SC-P-026 | Citation integrity audit                                          | case          | judge                                | 30m  |
| DR-SC-P-027 | Hostile reviewer simulation                                       | drill         | judge                                | 30m  |
| DR-SC-P-028 | Multi-perspective synthesis                                       | case          | decide                               | 30m  |
| DR-SC-P-029 | Post-publication gap check                                        | drill         | attend-how                           | 30m  |
| DR-SC-P-030 | Academic register calibration                                     | case          | attend-how                           | 30m  |
| DR-SC-P-031 | Venue strategy as constraint envelope                             | case          | decide                               | 30m  |
| DR-SC-P-032 | Margin note as deliberation artifact                              | drill         | act-communicate                      | 30m  |
| DR-SC-P-033 | Reflexivity diagnosis                                             | case          | judge                                | 30m  |
| DR-SC-P-034 | Overclaim prevention                                              | drill         | judge                                | 30m  |
| DR-SC-P-036 | Design a partial-freedom assessment (Spectrum Level 2)            | drill         | intervene-how                        | 30m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels            | drill         | attend-how, intervene-how            | 30m  |
| DR-SC-P-040 | Design an assessment agent ensemble with model tier selection     | drill         | intervene-how, attend-how            | 30m  |
| DR-SC-P-041 | Run the four-phase instructor assessment workflow                 | drill         | intervene-how, intervene-when        | 45m  |
| DR-SC-P-042 | Configure approval gates with evidence requirements               | drill         | intervene-how                        | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions            | drill         | intervene-how                        | 30m  |
| DR-SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment         | drill         | intervene-how, attend-what           | 30m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design                  | drill         | attend-how, intervene-how            | 30m  |
| DR-SC-P-048 | Assess by deliberation log, not final output                      | drill         | intervene-how, attend-what           | 30m  |

### advanced (10 drills)

| Drill ID    | Name                                                             | Modality | Craft area                          | Time |
| ----------- | ---------------------------------------------------------------- | -------- | ----------------------------------- | ---- |
| DR-SC-A-002 | Frontend mock data detection                                     | build    | attend-how, intervene-how           | 45m  |
| DR-SC-A-012 | Author CLAUDE.md as the Layer 2 master directive                 | build    | institutional-memory                | 45m  |
| DR-SC-A-013 | Design agent specialisation routing as explicit Layer 1 Intent   | build    | intervene-how, institutional-memory | 45m  |
| DR-SC-A-015 | Structure the Layer 2 institutional knowledge corpus by artifact | build    | institutional-memory                | 45m  |
| DR-SC-B-007 | Worktree-per-agent for safe parallel execution                   | build    | institutional-memory, intervene-how | 45m  |
| DR-SC-P-002 | Run empirical model-vs-rule ablation in a clean-room environment | build    | attend-how                          | 45m  |
| DR-SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)               | drill    | decide, attend-how                  | 45m  |
| DR-SC-P-038 | Design a meta-assessment for knowledge transfer (Level 4)        | drill    | decide, attend-how                  | 45m  |
| DR-SC-P-046 | Implement hash chain integrity for academic assessment           | drill    | intervene-how, attend-what          | 45m  |
| DR-SC-P-049 | Define observation targets for educational knowledge growth      | drill    | attend-what, attend-how             | 45m  |

## Index by spec lineage (primary standard)

### CO (81 drills)

| Drill ID    | Name                                                    | Spec lineage                                                                      | Difficulty   | Time |
| ----------- | ------------------------------------------------------- | --------------------------------------------------------------------------------- | ------------ | ---- |
| DR-SC-A-001 | Codify-with-explicit-NOT-codified                       | CO §39 — Layer 5 — Learning; CO §47 — Knowledge Curator; CO §17 — Single Source   | beginner     | 15m  |
| DR-SC-A-002 | Frontend mock data detection                            | CO §3.3 — Safety Blindness; CO §29 — Evidence-Based Completion; CO §19 — Layer 3  | advanced     | 45m  |
| DR-SC-A-003 | Defense-in-depth codification across multiple artifact  | CO §5.4 — Defense in Depth; CO §19 — Layer 3 — Guardrails                         | intermediate | 30m  |
| DR-SC-A-004 | Layer 3 hook security audit                             | CO §3.3 — Safety Blindness; CO §19 — Layer 3 — Guardrails                         | intermediate | 30m  |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs    | CO §5 — Deterministic Enforcement Over Probabilistic Compliance                   | intermediate | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                      | CO §49 — Quality Criteria — Enforcement Reliability                               | intermediate | 30m  |
| DR-SC-A-007 | Zero-config security audit                              | CO §3.3 — Safety Blindness; CO §19 — Layer 3 — Guardrails                         | intermediate | 30m  |
| DR-SC-A-008 | Rule classification — critical vs advisory              | CO §19 — Layer 3 — Guardrails; CO §5 — Deterministic Enforcement Over Probabilis  | beginner     | 15m  |
| DR-SC-A-009 | Progressive disclosure architecture for CC artifacts    | CO §15 — Progressive Disclosure; CO §13 — Layer 2 — Context; CO §14 — Master Dir  | beginner     | 15m  |
| DR-SC-A-010 | Token budget — baked-in vs external boundary decision   | CO §13 — Layer 2 — Context; CO §14 — Master Directive; CO §15 — Progressive Disc  | intermediate | 30m  |
| DR-SC-A-011 | Framework-first check before building new functionality | CO §16 — Framework-First; CO §17 — Single Source of Truth                         | intermediate | 30m  |
| DR-SC-A-012 | Author CLAUDE.md as the Layer 2 master directive        | CO §13 — Layer 2 — Context; CO §14 — Master Directive; CO §15 — Progressive Disc  | advanced     | 45m  |
| DR-SC-A-013 | Design agent specialisation routing as explicit Layer 1 | CO §9 — Layer 1 — Intent; CO §11 — Routing Rules                                  | advanced     | 45m  |
| DR-SC-A-014 | Decompose milestones with hard-blocking approval gates  | CO §26 — Layer 4 — Instructions; CO §27 — Structured Workflow; CO §28 — Approval  | intermediate | 30m  |
| DR-SC-A-015 | Structure the Layer 2 institutional knowledge corpus by | CO §13 — Layer 2 — Context; CO §14 — Master Directive; CO §39 — Layer 5 — Learni  | advanced     | 45m  |
| DR-SC-B-001 | Read-then-merge sync semantics                          | CO §17 — Single Source of Truth; CO §28 — Approval Gate                           | intermediate | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted | CO §17 — Single Source of Truth                                                   | intermediate | 30m  |
| DR-SC-B-003 | Variant classification — single-sentence test rule      | CO §17 — Single Source of Truth; CO §16 — Framework-First                         | beginner     | 15m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework | CO §9 — Layer 1 — Intent; CO §11 — Routing Rules                                  | intermediate | 30m  |
| DR-SC-B-005 | Spec-to-code conformance audit                          | CO §49 — Quality Criteria — Enforcement Reliability                               | intermediate | 30m  |
| DR-SC-B-006 | Multi-round red team to numeric convergence             | CO §28 — Approval Gate; CO §49 — Quality Criteria — Enforcement Reliability       | intermediate | 30m  |
| DR-SC-B-007 | Worktree-per-agent for safe parallel execution          | CO §71 — COC Observation-Instinct-Evolution Pipeline                              | advanced     | 45m  |
| DR-SC-B-008 | Convergence-as-validation across independent reds       | CO §5.4 — Defense in Depth; CO §49 — Quality Criteria — Enforcement Reliability   | intermediate | 30m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                            | CO §17 — Single Source of Truth                                                   | intermediate | 30m  |
| DR-SC-B-010 | Cross-repo divergence audit with numbered drift-gap lis | CO §17 — Single Source of Truth; CO §49 — Quality Criteria — Enforcement Reliabi  | intermediate | 30m  |
| DR-SC-B-011 | Version tracking cascade across the repo chain          | CO §17 — Single Source of Truth; CO §13 — Layer 2 — Context                       | intermediate | 30m  |
| DR-SC-B-012 | Automate manifest-to-filesystem parity check and halt o | CO §49 — Quality Criteria — Enforcement Reliability; CO §17 — Single Source of T  | beginner     | 15m  |
| DR-SC-B-013 | Map cross-workspace dependency surface before paralleli | CO §27 — Structured Workflow; CO §17 — Single Source of Truth                     | intermediate | 30m  |
| DR-SC-B-014 | Journal decision reversals with explicit supersession r | CO §28 — Approval Gate; CO §17 — Single Source of Truth                           | intermediate | 30m  |
| DR-SC-B-015 | Reinterpret MUST rules from "human performs" to "human  | CO §28 — Approval Gate; CO §4 — Human-on-the-Loop                                 | intermediate | 30m  |
| DR-SC-B-016 | Audit cross-language parity bidirectionally — the other | CO §17 — Single Source of Truth; CO §29 — Evidence-Based Completion               | intermediate | 30m  |
| DR-SC-B-018 | Separate the policy decision point from the policy enfo | CO §5 — Deterministic Enforcement Over Probabilistic Compliance                   | intermediate | 30m  |
| DR-SC-P-001 | Identify adjacent-but-disconnected modules as spec conf | CO §17 — Single Source of Truth                                                   | intermediate | 30m  |
| DR-SC-P-002 | Run empirical model-vs-rule ablation in a clean-room en | CO §1 — Institutional Knowledge Thesis; CO §22 — Advisory Rules                   | advanced     | 45m  |
| DR-SC-P-003 | Write cross-feature interaction tests before individual | CO §3.3 — Safety Blindness (Failure Mode)                                         | beginner     | 15m  |
| DR-SC-P-004 | Label every file with a disposition before starting imp | CO §33 — Phase — Analyze; CO §29 — Evidence-Based Completion                      | beginner     | 15m  |
| DR-SC-P-005 | Diagnose friction-gradient inversions where the best AP | CO §1 — Institutional Knowledge Thesis; CO §3.2 — Convention Drift (Failure Mode  | intermediate | 30m  |
| DR-SC-P-006 | Decide whether new functionality is a module inside an  | CO §16 — Framework-First; CO §17 — Single Source of Truth                         | intermediate | 30m  |
| DR-SC-P-007 | Define session completion state before starting, not af | CO §28 — Approval Gate; CO §29 — Evidence-Based Completion                        | intermediate | 30m  |
| DR-SC-P-008 | Trace deep dependency chains to find where a single bro | CO §3.3 — Safety Blindness                                                        | intermediate | 30m  |
| DR-SC-P-009 | Treat architecture documents as testable claims against | CO §29 — Evidence-Based Completion; CO §16 — Framework-First                      | beginner     | 15m  |
| DR-SC-P-010 | Red team CI, auth, and release processes for timing-dep | CO §3.3 — Safety Blindness; CO §5 — Deterministic Enforcement Over Probabilistic  | beginner     | 15m  |
| DR-SC-P-011 | Detect when an audit categorization method is structura | CO §15 — Progressive Disclosure; CO §49 — Quality Criteria — Enforcement Reliabi  | intermediate | 30m  |
| DR-SC-P-012 | Decide whether to demote or strengthen a rule when abla | CO §1 — Institutional Knowledge Thesis; CO §39 — Layer 5 — Learning; CO §22 — Ad  | intermediate | 30m  |
| DR-SC-P-013 | Treat internal estimate inconsistency as a high-confide | CO §28 — Approval Gate                                                            | beginner     | 15m  |
| DR-SC-P-014 | Distinguish pre-existing failures from pre-existing gap | CO §29 — Evidence-Based Completion; CO §21 — Critical Rules                       | intermediate | 30m  |
| DR-SC-P-015 | End complex prompts with "what would invalidate this?"  | CO §28 — Approval Gate                                                            | beginner     | 15m  |
| DR-SC-P-016 | Detect overcorrection in both directions as a single co | CO §3.3 — Safety Blindness (Failure Mode); CO §1 — Institutional Knowledge Thesi  | intermediate | 30m  |
| DR-SC-P-017 | Detect false-positive learning pipelines that report he | CO §39 — Layer 5 (Learning); CO §3.3 — Safety Blindness (Failure Mode)            | intermediate | 30m  |
| DR-SC-P-018 | Split a multi-session blocker into fast-unblock and par | CO §27 — Structured Workflow; CO §28 — Approval Gate                              | beginner     | 15m  |
| DR-SC-P-019 | Verify session-start continuity reaches the model, not  | CO §39 — Layer 5 (Learning); CO §9 — Layer 1 (Intent)                             | intermediate | 30m  |
| DR-SC-P-020 | Treat the second occurrence of a drift class as a struc | CO §3.2 — Convention Drift (Failure Mode); CO §17 — Single Source of Truth        | intermediate | 30m  |
| DR-SC-P-021 | Grep the entire repo for dangling references immediatel | CO §17 — Single Source of Truth; CO §15 — Progressive Disclosure                  | beginner     | 15m  |
| DR-SC-P-022 | Author rules for the weakest model in the deployment en | CO §1 — Institutional Knowledge Thesis; CO §22 — Advisory Rules                   | intermediate | 30m  |
| DR-SC-P-023 | Insert a gating workspace at integration seams rather t | CO §27 — Structured Workflow; CO §28 — Approval Gate                              | beginner     | 15m  |
| DR-SC-P-024 | Intervene when a temporary workaround accumulates its s | CO §3.2 — Convention Drift (Failure Mode); CO §5 — Deterministic Enforcement Ove  | intermediate | 30m  |
| DR-SC-P-025 | Tier-ranked literature search                           | CO §1 — Institutional Knowledge Thesis; CO §49 — Verification requirements        | intermediate | 30m  |
| DR-SC-P-026 | Citation integrity audit                                | CO §49 — Verification requirements; COR § Layer 3 — no fabricated references      | intermediate | 30m  |
| DR-SC-P-027 | Hostile reviewer simulation                             | CO §28 — Convergence requirements; COR § Layer 1 — argument-critic agent          | intermediate | 30m  |
| DR-SC-P-028 | Multi-perspective synthesis                             | CO §28 — Convergence requirements; CO §5.4 — Independent verification             | intermediate | 30m  |
| DR-SC-P-029 | Post-publication gap check                              | CO §1 — Institutional Knowledge Thesis; COR § Layer 5 — GAP entry type            | intermediate | 30m  |
| DR-SC-P-030 | Academic register calibration                           | COR § Principle 8 — Authentic Voice Preservation; COR § Layer 2 — academic-writi  | intermediate | 30m  |
| DR-SC-P-031 | Venue strategy as constraint envelope                   | COR § EATP Integration — Constraint envelope; CARE §02-architecture/02            | intermediate | 30m  |
| DR-SC-P-032 | Margin note as deliberation artifact                    | COR § Layer 5 — MARGIN entry type; CO §39 — Knowledge capture                     | intermediate | 30m  |
| DR-SC-P-033 | Reflexivity diagnosis                                   | COR § Honest Limitations; CO §28 — Convergence requirements                       | intermediate | 30m  |
| DR-SC-P-034 | Overclaim prevention                                    | COR § Layer 3 — no overclaims; COR § Layer 1 — claims-verifier agent              | intermediate | 30m  |
| DR-SC-P-035 | Configure full-constraint assessment (Spectrum L1)      | CO § COE Spectrum Level 1; CO § Layer 3 Guardrails; CARE § Dual Plane             | beginner     | 30m  |
| DR-SC-P-036 | Design partial-freedom assessment (Spectrum L2)         | CO § COE Spectrum Level 2; CO § Layer 1 Intent; CO § Layer 2 Context              | intermediate | 30m  |
| DR-SC-P-037 | Scope full-freedom assessment (Spectrum L3)             | CO § COE Spectrum Level 3; CO § Layer 4 Instructions; CO § Layer 5 Learning       | advanced     | 45m  |
| DR-SC-P-038 | Design meta-assessment for knowledge transfer (L4)      | CO § COE Spectrum Level 4; CO § Principle 8 Authentic Voice; PACT § Envelopes     | advanced     | 45m  |
| DR-SC-P-039 | Map meta-competency progression across spectrum levels  | CO § COE Spectrum (full); CARE § Dual Plane (boundary shifts per level)           | intermediate | 30m  |
| DR-SC-P-040 | Assessment agent ensemble with model tier selection     | CO § Layer 1 Intent (agents); EATP § Trust Lineage Chain (model tier as trust)    | intermediate | 30m  |
| DR-SC-P-041 | Four-phase instructor assessment workflow               | CO § Layer 4 Instructions (workflow + gates); PACT § Operating Envelopes          | intermediate | 45m  |
| DR-SC-P-042 | Configure approval gates with evidence requirements     | CO § Layer 4 Instructions (approval gates); PACT § Operating Envelopes            | intermediate | 30m  |
| DR-SC-P-043 | Configure student-facing agents for a discipline        | CO § Layer 1 Intent (agents); CO § Layer 2 Context (knowledge hierarchy)          | beginner     | 30m  |
| DR-SC-P-044 | Design anti-amnesia injection for educational sessions  | CO § Layer 3 Guardrails (anti-amnesia); CO § Principle 1 Institutional Knowledge  | intermediate | 30m  |
| DR-SC-P-045 | Design anti-gaming mitigations                          | CO § Layer 2 Context (anti-gaming config); EATP § Audit Anchors                   | intermediate | 30m  |
| DR-SC-P-046 | Hash chain integrity for academic assessment            | CO § Layer 3 Guardrails (hash chain); EATP § Genesis Record + Audit Anchor        | advanced     | 45m  |
| DR-SC-P-047 | Apply recursive Dual Plane to educational design        | CARE § Dual Plane; CO § COE Spectrum; CO § Principle 8 Authentic Voice            | intermediate | 30m  |
| DR-SC-P-048 | Assess by deliberation log, not final output            | CO § Principle 8 Authentic Voice; CO § Layer 5 Learning; CO § Layer 4 evidence    | intermediate | 30m  |
| DR-SC-P-049 | Define observation targets for educational knowledge    | CO § Layer 5 Learning (observation targets); CO § Principle 7 Knowledge Compounds | advanced     | 45m  |

### PACT (9 drills)

| Drill ID    | Name                                                    | Spec lineage                                                                     | Difficulty   | Time |
| ----------- | ------------------------------------------------------- | -------------------------------------------------------------------------------- | ------------ | ---- |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs    | PACT §10 — Monotonic Tightening Invariant                                        | intermediate | 30m  |
| DR-SC-A-006 | Negative tests for deny-by-default                      | PACT §23 — Blocked Zone                                                          | intermediate | 30m  |
| DR-SC-B-002 | Authority-chain escalation when local fix gets reverted | PACT §10 — Monotonic Tightening; PACT §11 — Role Envelope                        | intermediate | 30m  |
| DR-SC-B-004 | Specialist delegation as required first move (framework | PACT §11 — Role Envelope                                                         | intermediate | 30m  |
| DR-SC-B-005 | Spec-to-code conformance audit                          | PACT §40 — EATP Integration (Governance-Protocol Mapping); PACT §10 — Monotonic  | intermediate | 30m  |
| DR-SC-B-009 | Cross-SDK upstream brokerage                            | PACT §10 — Monotonic Tightening Invariant                                        | intermediate | 30m  |
| DR-SC-B-017 | Assign verification-gradient zone explicitly before del | PACT §19 — Verification Gradient (4-Zone); PACT §11 — Role Envelope (Standing)   | intermediate | 30m  |
| DR-SC-P-001 | Identify adjacent-but-disconnected modules as spec conf | PACT §40 — EATP Integration (Governance-Protocol Mapping)                        | intermediate | 30m  |
| DR-SC-P-003 | Write cross-feature interaction tests before individual | PACT §51 — Edge Case — Vacant Roles; PACT §35 — Bridges (Standing Cross-function | beginner     | 15m  |

### EATP (2 drills)

| Drill ID    | Name                                                    | Spec lineage                                      | Difficulty   | Time |
| ----------- | ------------------------------------------------------- | ------------------------------------------------- | ------------ | ---- |
| DR-SC-A-005 | Encapsulation as security boundary in signed structs    | EATP §16 — Element 2 — Delegation Record          | intermediate | 30m  |
| DR-SC-B-018 | Separate the policy decision point from the policy enfo | EATP §40 — Enforcement Model (PDP/PEP Separation) | intermediate | 30m  |

### CARE (2 drills)

| Drill ID    | Name                                                   | Spec lineage                                  | Difficulty   | Time |
| ----------- | ------------------------------------------------------ | --------------------------------------------- | ------------ | ---- |
| DR-SC-B-001 | Read-then-merge sync semantics                         | CARE §6 — Trust Verification Bridge           | intermediate | 30m  |
| DR-SC-B-015 | Reinterpret MUST rules from "human performs" to "human | CARE §4 — Human-on-the-Loop (Framework Model) | intermediate | 30m  |
