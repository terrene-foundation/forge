# FORGE Skill Catalog

The canonical, contributor-neutral library of **82 skill atoms** (18 brokerage + 15 artifact + 49 practitioner) for the CO ecosystem (57 COC + 10 COR + 15 COE). This catalog is the **substance** of FORGE — moored in the four Foundation standards (CARE / EATP / CO / PACT) and grounded in journal entries of real craft evidence from codegen (232 entries) and research (~58 entries). The education atoms are grounded in the COE spec and the COE agent definitions and rules; they have no published field evidence yet.

**This is not a course.** Sequences for one role or audience live in the course repositories, which use atoms from here. Some of those repositories are private. Different courses mix and match the same atoms without forking. Methodology content tagged `co-codegen` or `both` is also routed to `atelier/co-codegen/` for the broader CO ecosystem.

## What is a skill atom?

A skill atom is the minimum teachable unit of practitioner, artifact, or brokerage craft. Each atom has:

- **A name** — imperative, describing what the practitioner _does_
- **Spec lineage** — which CARE/EATP/CO/PACT concepts it derives from
- **Journal evidence** — verbatim quotes from real craft journals, with polarity (POSITIVE/NEGATIVE/MIXED). The COE atoms quote design documents instead; see the COE layer section below. The other exception is an entry with the path `private review notes, entry N`: its text is not a quote. It retells what the notes say in short form, with names from a fictional library, Stavora, and with some numbers and details changed. One entry number means the same notes in every file
- **A drill** — a concrete exercise that makes the atom teachable
- **A common failure mode** — the most-likely way practitioners skip or fake the move
- **Related atoms** — how this atom composes with others
- **A status** — `draft` is the default. `verified` needs at least one cited journal entry showing the move made or missed, and a second pass confirming each quote (or the main point of each retold entry) against its source

## Three craft layers

| Layer            | What it is                                                                                                                                    | Count | Destination                      |
| ---------------- | --------------------------------------------------------------------------------------------------------------------------------------------- | ----- | -------------------------------- |
| **Brokerage**    | Operator + governance moves: sync, authority, variant classification, cross-SDK coordination                                                  | 18    | mostly `co-codegen`              |
| **Artifact**     | What makes a CC artifact work: rules, hooks, defense-in-depth, progressive disclosure                                                         | 15    | mostly `both`                    |
| **Practitioner** | Session-level moves: prompting, attention, intervention, reading codegen behaviour, institutional memory, research craft, COE education craft | 49    | mixed (24 COC + 10 COR + 15 COE) |

## Index 1 — By craft layer

See subdirectories: `brokerage/`, `artifact/`, `practitioner/`.

## Index 2 — By craft area

The craft areas from the programme owner. Counts are derived from each atom's `craft_areas` frontmatter (atoms may carry multiple craft-area tags, so counts sum to more than 82). The COR pass added three craft areas (judge, decide, act-communicate). The COE pass added one (attend-what).

| Craft area               | Count | Description                                                         | Representative atoms                                                                                                                                                                                                                                            |
| ------------------------ | ----- | ------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **attend-how**           | 35    | How to pay attention — what to look at                              | SC-P-001 (adjacent modules), SC-P-003 (cross-feature), SC-P-008 (dependency fragility), SC-P-039 (meta-competency progression), SC-P-040 (assessment agents), SC-P-043 (student-facing agents), SC-P-047 (recursive dual plane), SC-P-049 (observation targets) |
| **intervene-how**        | 25    | How to intervene once you've decided to                             | SC-P-018 (split long-pole), SC-P-021 (reference sweep), SC-P-023 (gate not check), SC-A-008 (rule classification), SC-P-035 (Spectrum L1), SC-P-036 (Spectrum L2), SC-P-042 (approval gates), SC-P-044 (anti-amnesia)                                           |
| **institutional-memory** | 22    | How to keep knowledge across sessions                               | SC-A-001 (codify NOT-codified), SC-A-009 (progressive disclosure), SC-A-012 (CLAUDE.md authoring), SC-B-010 (drift audit), SC-B-011 (version tracking), SC-P-044 (anti-amnesia injection)                                                                       |
| **intervene-when**       | 14    | When to intervene — timing signals                                  | SC-B-002 (authority escalation), SC-B-015 (MUST-rule reinterpretation), SC-P-012 (rule demotion), SC-P-024 (fallback permanence), SC-P-041 (instructor assessment workflow)                                                                                     |
| **attend-when**          | 7     | When to pay attention — triggering moments                          | SC-P-019 (cold start), SC-P-020 (second occurrence), SC-B-005 (spec-to-code audit)                                                                                                                                                                              |
| **attend-what**          | 4     | What to observe — assessment integrity and knowledge growth signals | SC-P-045 (anti-gaming mitigations), SC-P-046 (hash chain integrity), SC-P-048 (deliberation log assessment), SC-P-049 (observation targets)                                                                                                                     |
| **decide**               | 4     | How to scope and design work: assessments, papers, venues           | SC-P-028 (multi-perspective synthesis), SC-P-031 (venue strategy), SC-P-037 (Level 3 full-freedom assessment), SC-P-038 (Level 4 meta-assessment)                                                                                                               |
| **judge**                | 4     | How to judge claims, sources, and research arguments                | SC-P-026 (citation integrity), SC-P-027 (hostile reviewer), SC-P-033 (reflexivity), SC-P-034 (overclaim prevention)                                                                                                                                             |
| **act-communicate**      | 1     | How to write down the reasons for a decision                        | SC-P-032 (margin note as deliberation)                                                                                                                                                                                                                          |
| **behaviour** ⚠️ thin    | 2     | How codegen behaves — reading the model's native floor and drift    | SC-P-016 (overcorrection), SC-P-022 (cross-model gap) — both dual-tagged `attend-how`                                                                                                                                                                           |
| **prompt** ⚠️ thin       | 1     | How to frame requests to the model                                  | SC-P-015 (ask for contradictions)                                                                                                                                                                                                                               |

### Balance audit — thin areas

Two COC craft areas have fewer than 3 atoms. Both are **corpus gaps, not authoring gaps**: the COC journals capture intervention and attention craft in depth but rarely capture prompt-level and model-behaviour craft as explicit first-class moves.

- **prompt (1 atom)** — The corpus has many entries where a prompt-level move drove an outcome, but the move is usually implicit (the entry shows the result, not the prompt text that produced it). SC-P-015 (ask for contradictions) is the one clear explicit case because it was structurally encoded in the journal rule requiring a "For Discussion" section with falsification questions. Expanding this area requires either (a) prompt-level telemetry that captures the actual prompts sent to the model, which the current observation pipeline does not produce, or (b) a dedicated pass mining conversation logs from past sessions for recurring prompt moves. Neither source is available in the current COC corpus.
- **behaviour (2 atoms)** — Reading the model's native floor and drift is a subtle craft area. SC-P-016 (detect overcorrection) and SC-P-022 (cross-model gap reading) cover the two clearest cases. The corpus has additional scattered evidence of behaviour-reading moves (e.g. noticing that a model invented a plausible-but-wrong API, or that a refactor "drifted" toward a style the model prefers) but the evidence rarely has the clarity needed for a rigor-bar atom. A dedicated pass mining contamination and drift patterns would likely surface 2-4 more atoms; this is queued for a future cycle rather than forced now at the risk of lowering the bar.

Neither thin area is a blocker for M5 — both are documented corpus gaps with forward paths. COR and COE passes may surface additional evidence (research workflows have explicit prompt-engineering moves; education workflows have explicit behaviour-reading moves for learner models), and those applications can back-fill the COC-layer gap when their passes complete.

## Index 3 — By spec lineage

Atoms by which standard they primarily serve. Most atoms cite 2-3 concepts across multiple standards.

### CARE (philosophy)

- CARE §4 Human-on-the-Loop: SC-B-015
- CARE §6 Trust Verification Bridge: SC-B-001
- **CARE § Dual Plane** (COE recursive application): SC-P-035, SC-P-039, SC-P-047

### EATP (protocol)

- EATP §16 Delegation Record: SC-A-005
- EATP §40 Enforcement Model (PDP/PEP): SC-B-018
- **EATP §02 Trust Lineage Chain**: SC-P-040 (model tier as trust decision), SC-P-045 (audit anchors), SC-P-046 (genesis record + audit anchor)

### CO (methodology)

- **CO §17 Single Source of Truth** (most cited): SC-B-001, SC-B-002, SC-B-003, SC-B-005, SC-B-009, SC-B-010, SC-B-011, SC-B-012, SC-B-013, SC-A-001, SC-A-009, SC-A-011, SC-P-001, SC-P-006, SC-P-009
- **CO §16 Framework-First**: SC-A-011, SC-B-003, SC-P-006, SC-P-009
- **CO §19 Layer 3 Guardrails**: SC-A-002, SC-A-003, SC-A-004, SC-A-007, SC-A-008, SC-P-010, SC-P-035 (rule classification in COE), SC-P-044 (anti-amnesia injection), SC-P-046 (hash chain integrity)
- **CO §29 Evidence-Based Completion**: SC-A-002, SC-P-004, SC-P-007, SC-P-009, SC-P-014
- **CO §28 Approval Gate**: SC-B-001, SC-B-006, SC-B-014, SC-P-007, SC-P-013, SC-P-015, SC-A-014
- **CO §3.3 Safety Blindness**: SC-A-002, SC-A-004, SC-A-007, SC-P-003, SC-P-005, SC-P-008, SC-P-010, SC-P-017
- **CO §13 Layer 2 Context**: SC-A-009, SC-A-012, SC-A-015, SC-B-011, SC-P-043 (knowledge hierarchy), SC-P-044 (anti-amnesia)
- **CO §9 Layer 1 Intent**: SC-A-013, SC-B-004, SC-P-019, SC-P-040 (assessment agents), SC-P-043 (student-facing agents)
- **CO §26 Layer 4 Instructions**: SC-A-014, SC-P-041 (instructor assessment workflow), SC-P-042 (approval gates)
- **CO §14 Master Directive**: SC-A-012, SC-A-015
- **CO §15 Progressive Disclosure**: SC-A-009, SC-A-012, SC-P-011
- **CO §5 Deterministic Enforcement**: SC-A-005, SC-A-003, SC-A-004, SC-A-008, SC-B-018, SC-P-010, SC-P-024
- **CO §39 Layer 5 Learning**: SC-A-001, SC-A-015, SC-P-012, SC-P-017, SC-P-019, SC-P-049 (observation targets for education)
- **CO §47 Knowledge Curator**: SC-A-001
- **CO §1 Institutional Knowledge Thesis**: SC-P-002, SC-P-005, SC-P-012, SC-P-016, SC-P-022, SC-P-044 (anti-amnesia as intra-session knowledge preservation)
- **CO §22 Advisory Rules**: SC-P-002, SC-P-012, SC-P-022
- **CO §3.2 Convention Drift**: SC-P-005, SC-P-020, SC-P-024
- **CO §11 Routing Rules**: SC-A-013, SC-B-004
- **CO §27 Structured Workflow**: SC-A-014, SC-B-013, SC-P-018
- **CO §49 Enforcement Reliability**: SC-B-005, SC-B-006, SC-B-008, SC-B-010, SC-B-012, SC-A-006, SC-P-011
- **CO §33 Phase Analyze**: SC-P-004
- **CO § COE Spectrum (Domain Analysis)**: SC-P-035 (Level 1), SC-P-036 (Level 2), SC-P-037 (Level 3), SC-P-038 (Level 4), SC-P-039 (meta-competency progression)
- **CO § Principle 8 Authentic Voice** (COE-specific): SC-P-038, SC-P-047 (recursive dual plane), SC-P-048 (deliberation log as assessment)
- **CO § Principle 7 Knowledge Compounds**: SC-P-049 (observation targets for cross-cohort knowledge growth)

### PACT (governance)

- **PACT §10 Monotonic Tightening**: SC-A-005, SC-B-002, SC-B-009
- **PACT §11 Role Envelope**: SC-B-002, SC-B-004, SC-B-017
- **PACT §19 Verification Gradient**: SC-B-017
- **PACT §23 Blocked Zone**: SC-A-006
- **PACT §35 Bridges**: SC-P-003
- **PACT §40 EATP Integration**: SC-B-005, SC-P-001
- **PACT §51 Vacant Roles**: SC-P-003
- **PACT § Operating Envelopes** (COE application): SC-P-038 (student defines envelopes for others), SC-P-041 (gate criteria as envelope constraints), SC-P-042 (gates as boundary transitions)

## Index 4 — By practice modality

How the atom is learned:

| Modality          | Description                                           | Count | Atoms                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------- | ----------------------------------------------------- | ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **drill**         | Recurring micro-exercise with a concrete answer key   | 41    | SC-B-003, SC-B-012, SC-A-001, SC-A-003, SC-A-006, SC-A-007, SC-A-008, SC-A-009, SC-A-011, SC-A-014, SC-P-003, SC-P-004, SC-P-007, SC-P-009, SC-P-010, SC-P-013, SC-P-015, SC-P-018, SC-P-019, SC-P-021, SC-P-023, SC-P-025, SC-P-027, SC-P-029, SC-P-032, SC-P-034, SC-P-035, SC-P-036, SC-P-037, SC-P-038, SC-P-039, SC-P-040, SC-P-041, SC-P-042, SC-P-043, SC-P-044, SC-P-045, SC-P-046, SC-P-047, SC-P-048, SC-P-049 |
| **case**          | Narrative journal entry with spec-mooring overlay     | 20    | SC-A-004, SC-A-005, SC-A-010, SC-P-001, SC-P-005, SC-P-006, SC-P-008, SC-P-011, SC-P-012, SC-P-014, SC-P-016, SC-P-017, SC-P-020, SC-P-022, SC-P-024, SC-P-026, SC-P-028, SC-P-030, SC-P-031, SC-P-033                                                                                                                                                                                                                   |
| **brokerage-rep** | Reproducible operator move performed at a gate        | 14    | SC-B-001, SC-B-002, SC-B-004, SC-B-005, SC-B-006, SC-B-009, SC-B-010, SC-B-011, SC-B-013, SC-B-014, SC-B-015, SC-B-016, SC-B-017, SC-B-018                                                                                                                                                                                                                                                                               |
| **build**         | The practitioner builds a CC artifact as the exercise | 6     | SC-B-007, SC-A-002, SC-A-012, SC-A-013, SC-A-015, SC-P-002                                                                                                                                                                                                                                                                                                                                                               |
| **observation**   | Watch-and-classify exercise                           | 1     | SC-B-008                                                                                                                                                                                                                                                                                                                                                                                                                 |

## Index 5 — By application

All 57 COC-layer atoms are evidence for COC (codegen). **18 atoms** are cross-tagged `[COC, COR, COE]` — they apply directly to research and education without reformulation:

- **Brokerage (5)**: SC-B-005 spec-to-code conformance, SC-B-006 multi-round red team, SC-B-008 convergence-as-validation, SC-B-015 MUST-rule reinterpretation, SC-B-017 verification gradient zone assignment
- **Artifact (1)**: SC-A-001 codify-with-NOT-codified
- **Practitioner (12)**: SC-P-002, SC-P-007, SC-P-011, SC-P-012, SC-P-013, SC-P-014, SC-P-015, SC-P-016, SC-P-018, SC-P-020, SC-P-023, SC-P-024

### COR layer (10 atoms, added 2026-04-08)

The COR application pass added 10 new practitioner atoms (SC-P-025 through SC-P-034) capturing research-specific craft not surfaced by the COC corpus. Evidence base: ~58 entries from `terrene/foundation/workspaces/care-thesis/journal/` plus `terrene/journal/0006-DISCOVERY-pact-skill-thesis-drift.md`.

| Atom     | Title                                                       | Application     | Destination |
| -------- | ----------------------------------------------------------- | --------------- | ----------- |
| SC-P-025 | Tier-ranked literature search with verification             | [COR, COE]      | both        |
| SC-P-026 | Citation integrity audit — misquotation and spec drift      | [COR, COC, COE] | both        |
| SC-P-027 | Hostile reviewer simulation as preemptive defense           | [COR]           | both        |
| SC-P-028 | Multi-perspective synthesis into minimal publishable model  | [COR]           | both        |
| SC-P-029 | Post-publication gap check for recent literature            | [COR]           | both        |
| SC-P-030 | Academic register calibration with detection-bias awareness | [COR]           | forge       |
| SC-P-031 | Venue strategy as constraint envelope for argument scope    | [COR]           | forge       |
| SC-P-032 | Margin note as deliberation artifact                        | [COR, COE]      | forge       |
| SC-P-033 | Reflexivity diagnosis in self-referential research          | [COR]           | forge       |
| SC-P-034 | Overclaim prevention — qualify every superlative            | [COR, COE]      | both        |

The COR pass built on the 18 cross-tagged atoms as foundation rather than re-authoring them. The audit behind this is internal and not published here.

### COE layer (15 atoms, added 2026-04-14)

The COE application pass added 15 new practitioner atoms (SC-P-035 through SC-P-049) capturing education-specific craft not surfaced by the COC or COR corpora. Evidence base: COE spec at `terrene/foundation/docs/02-standards/co/applications/co-for-education.md`, COE instructor/learner agents at `atelier/co-education/.claude/agents/`, COE rules at `atelier/co-education/.claude/rules/`, and the CARE Dual Plane and EATP trust lineage chain specs.

| Atom     | Title                                                              | Application | Destination |
| -------- | ------------------------------------------------------------------ | ----------- | ----------- |
| SC-P-035 | Configure a full-constraint assessment (Spectrum Level 1)          | [COE]       | forge       |
| SC-P-036 | Design a partial-freedom assessment (Spectrum Level 2)             | [COE]       | forge       |
| SC-P-037 | Scope a full-freedom assessment (Spectrum Level 3)                 | [COE]       | forge       |
| SC-P-038 | Design a meta-assessment for knowledge transfer (Spectrum Level 4) | [COE]       | forge       |
| SC-P-039 | Map meta-competency progression across spectrum levels             | [COE]       | forge       |
| SC-P-040 | Design an assessment agent ensemble with model tier selection      | [COE]       | forge       |
| SC-P-041 | Run the four-phase instructor assessment workflow                  | [COE]       | forge       |
| SC-P-042 | Configure approval gates with evidence requirements                | [COE]       | forge       |
| SC-P-043 | Configure student-facing agents for a discipline                   | [COE]       | forge       |
| SC-P-044 | Design anti-amnesia injection for educational sessions             | [COE]       | forge       |
| SC-P-045 | Design anti-gaming mitigations for AI-assisted assessment          | [COE]       | forge       |
| SC-P-046 | Implement hash chain integrity for academic assessment             | [COE]       | forge       |
| SC-P-047 | Apply recursive Dual Plane to educational design                   | [COE]       | forge       |
| SC-P-048 | Assess by deliberation log, not final output                       | [COE]       | forge       |
| SC-P-049 | Define observation targets for educational knowledge growth        | [COE]       | forge       |

The COE pass built on the 24 cross-tagged atoms (20 triple-tagged `[COC, COR, COE]` + 4 COR atoms also tagged COE) as foundation. Internal analysis, not published here, found 14 concepts with no atom and 18 partly covered before this pass. These 15 atoms address the 14 and strengthen the partial coverage; see `spec-coverage.md` for the result.

**All 15 COE atoms are `draft`.** Their quotes have been checked against the source documents, but those are design documents: the COE, CARE, and EATP specs, agent definitions, and rules. They show what the design is, not that it works in a classroom. No COE atom cites a journal entry or other field evidence yet, so none meets the bar for `verified`. In these atoms, `POSITIVE` means the source supports the design. Each atom opens with a note separating what comes from the sources from what the atom itself suggests.

Future application passes (compliance, finance, governance, learners) will follow the same pattern. See `future-passes.md`.

## How downstream consumers use this catalog

### Course repositories

Role-tailored sequences (AI Engineer, AI Business Consultant, etc.) select atoms by craft area, application, or spec lineage and sequence them into course modules. The same atom can appear in multiple courses without forking.

### atelier/co-codegen/

Atoms tagged `destination: co-codegen` or `destination: both` are routed to co-codegen on each sync pass. Co-codegen is the contributor-neutral methodology repo for the broader CO ecosystem. FORGE references co-codegen's canonical versions; it does not duplicate them.

### Drill library (`../drills/`)

Each atom's "How to drill it" section is extracted, expanded, and indexed in the drill library. All 82 have a full-form exemplar drill.

### Case story library (`../cases/`)

DISCOVERY and RISK journal entries cited as evidence become standalone teaching cases with a spec-mooring overlay.

## Status

- **82 atoms total**: 18 brokerage + 15 artifact + 49 practitioner (24 COC + 10 COR + 15 COE)
- **COC-layer status**: verified (M1-M5 complete, red team rounds 2-4 converged)
- **COR-layer status**: verified (initial pass, red team rounds 1-N converged 2026-04-08)
- **COE-layer status**: draft (all 15 atoms, authored 2026-04-14; design sources only, no field evidence yet)
- **Evidence base**: 232 COC-layer journal entries from loom/terrene + ~58 COR-layer entries from terrene/foundation/workspaces/care-thesis/ + COE spec + COE agent definitions and rules from atelier/co-education/
- **Spec coverage**: all top 15 heavy-cited COC concepts have ≥1 dedicated atom; 10 COR-specific concepts have ≥1 dedicated atom; 22 of 37 COE concepts covered and 15 partly covered (internal analysis; see `spec-coverage.md`)

The analysis behind each pass (decision logs, spec indexes, and coverage maps) is internal and not published in this repository. Counts in this file that depend on it are marked as internal analysis or summarised in `spec-coverage.md`.
