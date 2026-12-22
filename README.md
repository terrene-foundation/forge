# FORGE — Foundation for Orchestration, Reasoning, and Generative Engineering

A Terrene Open Academy programme. 82 skill atoms. 82 drills. 25 teaching cases. The canonical practitioner library for the CO ecosystem.

FORGE distils the four Terrene Foundation standards — **CARE** (philosophy), **EATP** (protocol), **CO** (methodology), **PACT** (governance) — into concrete, drillable skills grounded in 232 journal entries of real practitioner craft. It is a library, not a course. Downstream courses in `lyceum/courses/` pull atoms from here and sequence them for specific audiences.

## What's in the Box

| Content                 | Count | Description                                                               |
| ----------------------- | ----- | ------------------------------------------------------------------------- |
| **Skill atoms**         | 82    | Minimum teachable units of practitioner, artifact, and brokerage craft    |
| **Drill specs**         | 82    | Structured practice exercises, one per atom                               |
| **Drill exemplars**     | 82    | Fully expanded drills with setup, task, model answer, scoring, extensions |
| **Teaching cases**      | 25    | Journal-sourced narrative cases with spec-mooring overlay                 |
| **Co-codegen variants** | 13    | Methodology atoms adapted for the broader CO ecosystem                    |

## Four Standards, One Quartet

FORGE treats all four Foundation standards as peers. Every skill atom cites spec lineage from one or more of them.

| Standard | What it is                                                                    | Role in FORGE                   |
| -------- | ----------------------------------------------------------------------------- | ------------------------------- |
| **CARE** | Philosophy — Dual Plane Model, Mirror Thesis, Constraint Envelopes            | Why we build the way we build   |
| **EATP** | Protocol — Trust Lineage, posture management, interoperability                | How trust flows through systems |
| **CO**   | Methodology — 5-layer architecture, 8 principles, process model               | How we orchestrate work         |
| **PACT** | Governance — D/T/R accountability, operating envelopes, verification gradient | How we govern what we build     |

## Three Craft Layers

| Layer            | Count    | What it covers                                                                                        |
| ---------------- | -------- | ----------------------------------------------------------------------------------------------------- |
| **Brokerage**    | 18 atoms | Operator and governance moves: sync, authority chains, variant classification, cross-SDK coordination |
| **Artifact**     | 15 atoms | What makes a Claude Code artifact work: rules, hooks, defense-in-depth, progressive disclosure        |
| **Practitioner** | 49 atoms | Session-level moves: attention, intervention, institutional memory, research and education craft      |

## Seven CO Applications

CO is a domain-agnostic methodology. FORGE covers all seven formalised applications, built in usage-weight order:

| Application                | Atoms                    | Status                                               |
| -------------------------- | ------------------------ | ---------------------------------------------------- |
| **COC** (CO for Codegen)   | 57                       | Complete — primary layer, 232 journal entries        |
| **COR** (CO for Research)  | 10 new + 18 cross-tagged | Complete — initial pass                              |
| **COE** (CO for Education) | 15 new + 24 cross-tagged | Draft — design sources only, no field evidence yet   |
| Compliance                 | --                       | Queued                                               |
| Finance                    | --                       | Queued                                               |
| Governance                 | --                       | Queued                                               |
| Learners                   | --                       | Queued                                               |

## What is a Skill Atom?

A skill atom is the minimum teachable unit of practitioner craft. Each one has:

- **A name** — imperative, describing what the practitioner _does_
- **Spec lineage** — which CARE/EATP/CO/PACT concepts it derives from
- **Journal evidence** — verbatim quotes from real craft journals, with polarity tags (POSITIVE/NEGATIVE/MIXED)
- **A drill** — a concrete exercise that makes the atom teachable
- **A failure mode** — the most likely way practitioners skip or fake the move
- **Related atoms** — how this atom composes with others

Example: **SC-B-005 Spec-to-code conformance audit** maps 8 normative spec statements to source code, classifying each as CONFIRMED / GAP / PARTIAL. Spec lineage: CO §49, PACT §40. Evidence: 4 journal entries from PACT module audits. Failure mode: auditing only what tests already cover.

## Repository Structure

```
forge/
  catalog/               82 skill atoms (brokerage/, artifact/, practitioner/)
    README.md            Production index with 5 views
    teaching-sequences.md    5 ordered atom sequences
    routing-manifest.yaml    Dual-destination routing (forge / co-codegen / both)
    co-codegen-variants/     13 variants for atelier/co-codegen/
    co-codegen-staging.md    Sync staging manifest
    spec-coverage.md         Gap report: 417 spec concepts, plus 22 of 37 COE concepts covered
    future-passes.md         Application pass queue (COR done, COE done, 4 queued)
    upstream-flags.md        Template-synced artifacts carrying stale language
  drills/
    specs/               82 drill spec files (57 COC + 10 COR + 15 COE)
    exemplars/           82 fully expanded exemplar drills (57 COC + 10 COR + 15 COE)
  cases/
    exemplars/           25 teaching cases (6-section format)
    case-candidates.md   25 candidates (all expanded)
  teaching/              Reusable course-design scaffolding
    outcomes.md          82 learning outcome statements (one per atom)
    prereqs.md           Atom-to-atom prerequisite graph (32 hard + ~190 soft edges, 67 pre-COE atoms)
    rubrics.md           Mastery rubrics per atom (novice → advanced)
    clusters.md          8 themed atom bundles for course selection
    modalities/          5 practice modality guides (drill, case, build, brokerage-rep, observation)
  README.md              This file
  CHANGELOG.md           Release history
  LICENSE                Apache 2.0
  pyproject.toml         Project configuration
```

## For Course Designers

FORGE is a library. Courses consume it. The pattern:

1. **Browse clusters** in `teaching/clusters.md` for themed atom bundles matching your audience
2. **Select atoms** by craft area, application, spec lineage, or modality from `catalog/README.md`
3. **Check outcomes** in `teaching/outcomes.md` for one-sentence learning objectives per atom
4. **Sequence them** using the prerequisite graph in `teaching/prereqs.md`
5. **Use drills** from `drills/specs/` or expand exemplars from `drills/exemplars/`
6. **Use cases** from `cases/exemplars/` for narrative teaching
7. **Propose new atoms** when you discover gaps — they go into FORGE first, then your course inherits them

Atoms tagged `destination: both` also appear in `atelier/co-codegen/` for the broader CO ecosystem.

## For CO Ecosystem Contributors

Atoms tagged `destination: co-codegen` or `destination: both` are routed to `atelier/co-codegen/` via the routing manifest. This is the contributor-neutral methodology repo. If you are building CO applications outside FORGE, you consume the co-codegen atoms directly.

## Kailash Platform

All technical content uses the Kailash SDK framework family. FORGE never teaches raw sklearn/pandas/PyTorch without the Kailash wrapper.

| Framework       | Purpose                                          |
| --------------- | ------------------------------------------------ |
| Core SDK        | Workflow orchestration, 140+ nodes               |
| DataFlow        | Zero-config database operations                  |
| Nexus           | Multi-channel deployment (API + CLI + MCP)       |
| Kaizen          | AI agent framework                               |
| PACT primitives | D/T/R types, envelope decorators, clearance APIs |
| ML              | ML lifecycle (13 engines, polars-native)         |
| Align           | LLM fine-tuning and serving                      |

## Getting Started

```bash
uv venv && uv sync
```

## License

Apache 2.0 — [Terrene Foundation](https://terrene.foundation) (Singapore CLG)

Specifications (CARE, EATP, CO, PACT) are licensed under CC BY 4.0.
