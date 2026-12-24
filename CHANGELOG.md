# Changelog

All notable changes to FORGE are documented in this file.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

### Changed

- Case studies and drills about a Rust library now use a fictional library

### Fixed

- 27 artifact and brokerage drills with their specs and atoms: wrong answer keys, numbers, code and
  claims about Claude Code; tasks that could not be solved with the given text
- SC-A-008: a rule whose violation cannot be undone (SQL injection, `eval()`, secrets) needs a hook or
  another check outside the model. The scoring changed
- 44 practitioner drills with their specs and atoms: wrong answer keys, numbers, dates, statistics, code
  and journal rules; tasks that could not be solved with the given text
- SC-P-031: the answer key changed. The Academy of Management Review does publish formal theory; the
  conference (AAAI) breaks the argument
- SC-P-043: a fall, a new anticoagulant and new confusion are now treated as an emergency. The drill says
  that no clinician has checked its text yet
- SC-P-046: the log design now detects changed and cut-off logs
- 15 case studies and the instructor notes of 9 cases: wrong names of standards sections, contradictions
  between cases, and false claims about Claude Code hooks and skills
- SC-A-004: the example attack no longer contains a complete payload
- SC-P-025, SC-P-026 and SC-P-029: invented papers no longer carry the names of real researchers

## [0.8.0] - 2026-12-24

### Added

- README: a start for learners (three first drills), a start for instructors, and a list of the drills
  that need software
- 15 COE atoms (SC-P-035 to SC-P-049) with drill specs and full drills. They came after 0.7.0 and were
  not listed here before
- `teaching/prereqs.md`: edges for the 15 COE atoms (3 hard, 89 soft)
- Points tables for the 10 drills that had only pass/fail criteria
- SC-P-019 and SC-B-012: scripts that build the example folders

### Changed

- Setup: nothing needs to be installed for almost all drills. The Kailash packages are now the optional
  extra `kailash`. `uv sync` no longer tries to build a package
- Cases: the case file is the pre-reading. The source journals are not public and not needed
- CASE-24 and SC-A-010: rewritten with our own measurements and public documentation only. Cached tokens
  cost less, but they are not free, and they still fill the context window
- SC-B-017, SC-A-008, SC-A-013: evidence entries about the internals of another product removed
- All scoring tables now have 10 points in total
- `CLAUDE.md`: shorter, without references to files that are not published

### Fixed

- SC-P-002: the clean room now also turns off personal settings (`--safe-mode`)
- SC-P-019: the code of the hooks is now included and has the three faults that the drill describes
- SC-P-025 and SC-P-029: every citation in the model answers is marked as real or invented; details of
  real papers corrected
- SC-P-040: arithmetic corrected, prices marked as a dated example
- SC-A-004: the length check, the path check, and the description of the two hooks corrected
- SC-B-012: the sample script reported files from the manifest as orphans; replaced. The example has
  three parity gaps, not one
- SC-P-013: the setup now states the right ratio between the two estimates
- CASE-07: question 1 no longer asks for a fact that is not in the case
- Front matter of two drill specs, and counts, difficulty, and time in the indexes

## [0.7.0] - 2026-04-14

### Added

- **Teaching scaffolding layer** (`teaching/`) — reusable course-design support for downstream courses:
  - `outcomes.md` — 67 one-sentence learning outcomes (one per atom)
  - `prereqs.md` — atom-to-atom prerequisite graph (32 hard + ~190 soft edges, 7 topological layers)
  - `rubrics.md` — 67 mastery rubrics (novice → developing → proficient → advanced)
  - `clusters.md` — 8 themed atom bundles (security, PACT governance, cross-SDK, research,
    institutional memory, diagnostic attention, cross-application, session discipline)
  - `facilitation.md` — 25 case facilitation notes (common wrong answers, probes, push-backs)
  - `modalities/` — 5 practice modality guides (drill, case, build, brokerage-rep, observation)
- 10 COR drill spec files (SC-P-025 through SC-P-034) matching COC format. Total drill specs: 57 → 67
- 2 COR teaching sequences added to `catalog/teaching-sequences.md`:
  literature integrity workflow (4 atoms), peer review resilience (2 atoms). Total sequences: 5 → 7
- COE prep analysis at `.claude/workspaces/forge-coe/`:
  37 spec concepts enumerated, 24 cross-tagged atoms mapped, 14 gaps identified,
  7 evidence clusters for Cohort 1 to target, estimated 14-17 new atoms needed

### Fixed

- Red team round 1 on teaching scaffolding (10 findings, all resolved):
  - outcomes.md: SC-A-009 rewritten from drill mechanics to transferable capability,
    SC-A-003 artifact types corrected, SC-P-010 language-agnostic, SC-B-012 specificity removed
  - prereqs.md: SC-B-007←SC-B-013 reclassified hard→soft (32 hard edges, 38 Layer-0 atoms)
  - rubrics.md: SC-A-009 novice mental-state language replaced with observable signal
  - clusters.md: cross-application count 22→24, "not in cluster" count 5→10,
    PACT governance description corrected, SC-P-026 tag fixed

### Changed

- README.md: counts updated (67 drill specs, 67 exemplars, 25 cases), repository structure
  updated with teaching/ directory, course designer workflow rewritten with 8-step process
- CLAUDE.md: library structure table updated with teaching/ entry
- future-passes.md: COE atom count corrected 22→24, gap analysis reference added
- drills/README.md: COR section updated to reference drill spec files

## [0.5.0] - 2026-04-10

### Added

- 42 COC drill exemplars completing 100% coverage: all 57 COC atoms now have full exemplars
  (setup, task, model answer, scoring rubric, extensions). Covers 13 artifact-layer,
  12 brokerage-layer, and 17 practitioner-layer atoms. Total exemplars: 25 -> 67.
- M6 milestone (drill exemplar expansion) in forge-curriculum workspace

### Changed

- Format spec updated: extensions accept 2-3 variants (was 2)
- drills/README.md: added COR Application section, updated exemplar count to 67

## [0.4.0] - 2026-04-09

### Added

- 10 COR drill exemplars: SC-P-025 (tier-ranked literature search), SC-P-026 (citation integrity audit),
  SC-P-027 (hostile reviewer simulation), SC-P-028 (multi-perspective synthesis),
  SC-P-029 (post-publication gap check), SC-P-030 (academic register calibration),
  SC-P-031 (venue strategy as constraint envelope), SC-P-032 (margin note as deliberation),
  SC-P-033 (reflexivity diagnosis), SC-P-034 (overclaim prevention). Total exemplars: 15 -> 25
- 10 new teaching cases: CASE-16 (silent drift divergence), CASE-17 (layer5 not aspirational),
  CASE-18 (vacancy asymmetric enforcement), CASE-19 (orphans stales misclassified),
  CASE-20 (adjacent disconnected), CASE-21 (orphan audit wrong), CASE-22 (decision reversal),
  CASE-23 (audited side ahead), CASE-24 (146kb rules tokens), CASE-25 (timing sidechannel).
  Total cases: 15 -> 25. All 25 candidates now expanded.

### Fixed

- Upstream "trinity" language in terrene-naming.md and behavioral-guidelines.md updated to "quartet"
  at loom/ source; forge local copy synced manually. upstream-flags.md Flag 1 resolved.

## [0.3.0] - 2026-04-09

### Added

- COE application pass coordination moved to `lyceum/courses/rr-coe/`
- Release packaging: LICENSE (Apache 2.0), CHANGELOG, public README
- 5 new drill exemplars: SC-B-006 (red team convergence), SC-B-008 (convergence-as-validation),
  SC-B-017 (verification gradient zones), SC-P-002 (model-vs-rule ablation),
  SC-P-011 (audit categorization blindness). Total: 10 -> 15
- 5 new teaching cases: CASE-11 (spec conformance gaps), CASE-12 (human approves agent performs),
  CASE-13 (pub fields as security holes), CASE-14 (deny bypass), CASE-15 (rule plus hook).
  Total: 10 -> 15

### Changed

- `catalog/future-passes.md` Pass 3 (COE) now redirects to rr-coe for coordination

## [0.2.0] - 2026-04-08

### Added

- **COR application pass**: 10 new research-craft atoms (SC-P-025 through SC-P-034)
  - Tier-ranked literature search, citation integrity audit, hostile reviewer simulation,
    multi-perspective synthesis, post-publication gap check, academic register calibration,
    venue strategy as constraint envelope, margin note as deliberation, reflexivity diagnosis,
    overclaim prevention
- COR workspace at `.claude/workspaces/forge-cor/` with spec index, corpus scan, reverse index
- COR red team rounds 1-3 converged clean
- 4 COR atoms also tagged COE (SC-P-025, SC-P-026, SC-P-032, SC-P-034)

### Changed

- Catalog total: 57 -> 67 atoms (18 brokerage + 15 artifact + 34 practitioner)

## [0.1.0] - 2026-04-07

### Added

- **57-atom COC skill catalog** across three craft layers:
  - 18 brokerage atoms (operator + governance moves)
  - 15 artifact atoms (CC artifact authoring craft)
  - 24 practitioner atoms (session-level moves)
- **57 drill specs** with structured practice format (one per atom)
- **10 fully expanded drill exemplars** with setup, task, model answer, scoring, extensions
- **10 teaching cases** from DISCOVERY/RISK journal entries with 6-section format
- **25 case candidates** identified and ranked for future expansion
- **Routing manifest** for dual-destination delivery (36 atoms to co-codegen)
- **13 co-codegen variants** for `both`-tagged atoms
- **Spec coverage report** documenting 126/417 concepts covered with gap justification
- **5 index views** in catalog/README.md (layer, craft area, spec lineage, modality, application)
- Red team rounds 2-4 converged clean (quote-verifier, overlap-detector, framing-compliance)
- Analysis workspace with decision log (D1-D27), spec index (417 concepts), reverse index (232 entries)

### Foundation

- Four standards quartet: CARE (philosophy), EATP (protocol), CO (methodology), PACT (governance)
- Evidence base: 232 COC journal entries from loom/ + terrene/
- Observation corpus: ~8,181 events across 38 files (~893 high-signal)
- Seven CO applications declared in scope (COC, COR, COE, compliance, finance, governance, learners)
