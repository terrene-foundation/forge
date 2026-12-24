# FORGE — Foundation for Orchestration, Reasoning, and Generative Engineering

A Terrene Open Academy programme. 82 skill atoms. 82 drills. 25 teaching cases. The canonical practitioner library for the CO ecosystem.

FORGE turns the four Terrene Foundation standards into short exercises. The standards are **CARE** (philosophy), **EATP** (protocol), **CO** (methodology) and **PACT** (governance). The exercises are based on 232 journal entries from real practitioner work. FORGE is a library, not a course. The courses that use it are in other repositories, and some of those are private.

## New Here?

### I want to learn

Start with these three drills, in this order. Each one takes about 15 minutes. You need no earlier drill and you install nothing.

1. [Find two estimates that disagree](drills/exemplars/SC-P-013-drill-full.md). You read a short project plan.
2. [Ask a question that can prove the answer wrong](drills/exemplars/SC-P-015-drill-full.md). You need any AI chat assistant.
3. [Test the place where two features meet](drills/exemplars/SC-P-003-drill-full.md). You read about 60 lines of Python and write one test on paper.

In each drill, read **Setup** and **Task** first. Write down your answer. Only then read the **Model Answer** and give yourself points from the **Scoring** table. The [drill guide](teaching/modalities/drill.md) explains this method. Next, choose from the "beginner" table in the [drill index](drills/README.md).

### I want to teach

1. Read [the teaching guide](teaching/README.md). It lists all the support material.
2. Choose a theme in [the clusters](teaching/clusters.md).
3. Check in [the prerequisite graph](teaching/prereqs.md) which atoms must come first.
4. Do each drill yourself before the session. For a case, read [how to run a case](teaching/modalities/case.md) and the notes for that case in [the facilitation notes](teaching/facilitation.md).
5. Assess with [the rubrics](teaching/rubrics.md).

### What do I need to install?

Nothing, for almost all drills and for all 25 cases. You can do them on paper. These drills are the exceptions:

| Drill                                                               | What you need                                                               |
| ------------------------------------------------------------------- | --------------------------------------------------------------------------- |
| [SC-P-015](drills/exemplars/SC-P-015-drill-full.md) falsification   | Any AI chat assistant                                                       |
| [SC-P-002](drills/exemplars/SC-P-002-drill-full.md) rule ablation   | Claude Code with a login. The test prompts use your plan or your API credit |
| [SC-P-019](drills/exemplars/SC-P-019-drill-full.md) cold start      | Bash and Node.js. Claude Code only if you also want to ask the model        |
| [SC-B-012](drills/exemplars/SC-B-012-drill-full.md) manifest check  | Bash and [uv](https://docs.astral.sh/uv/), which runs the Python script     |
| [SC-P-021](drills/exemplars/SC-P-021-drill-full.md) reference sweep | Bash and Git, to build the small example repository and search it           |
| [SC-A-002](drills/exemplars/SC-A-002-drill-full.md) mock data check | Node.js, only if you want to run your code                                  |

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

| Application                | Atoms                    | Status                                             |
| -------------------------- | ------------------------ | -------------------------------------------------- |
| **COC** (CO for Codegen)   | 57                       | Complete — primary layer, 232 journal entries      |
| **COR** (CO for Research)  | 10 new + 18 cross-tagged | Complete — initial pass                            |
| **COE** (CO for Education) | 15 new + 24 cross-tagged | Draft — design sources only, no field evidence yet |
| Compliance                 | --                       | Queued                                             |
| Finance                    | --                       | Queued                                             |
| Governance                 | --                       | Queued                                             |
| Learners                   | --                       | Queued                                             |

## What is a Skill Atom?

A skill atom is the minimum teachable unit of practitioner craft. Each one has:

- **A name** — imperative, describing what the practitioner _does_
- **Spec lineage** — which CARE/EATP/CO/PACT concepts it derives from
- **Journal evidence** — verbatim quotes from real craft journals, with polarity tags (POSITIVE/NEGATIVE/MIXED). Entries from private review notes are retold with a fictional library, and some details are changed
- **A drill** — a concrete exercise that makes the atom teachable
- **A failure mode** — the most likely way practitioners skip or fake the move
- **Related atoms** — how this atom composes with others

Example: **SC-B-005 Spec-to-code conformance audit** maps 8 normative spec statements to source code, classifying each as CONFIRMED / GAP / PARTIAL. Spec lineage: CO §49, PACT §40. Evidence: 4 journal entries from PACT module audits. Failure mode: auditing only what tests already cover.

## Repository Structure

```
forge/
  catalog/               82 skill atoms (brokerage/, artifact/, practitioner/)
    README.md            Production index with 5 views
    teaching-sequences.md    7 ordered atom sequences
    routing-manifest.yaml    Dual-destination routing (forge / co-codegen / both)
    co-codegen-variants/     13 variants for the wider CO ecosystem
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
    prereqs.md           Atom-to-atom prerequisite graph (35 hard + 384 soft edges, all 82 atoms)
    rubrics.md           Mastery rubrics per atom (novice → advanced)
    clusters.md          8 themed atom bundles for course selection
    facilitation.md      Instructor notes for the 25 cases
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

Atoms tagged `destination: both` are also used outside FORGE, in the wider CO ecosystem.

## For CO Ecosystem Contributors

Atoms tagged `destination: co-codegen` or `destination: both` also go to a separate methodology repository, which is not public. The routing manifest lists them. If you build CO applications outside FORGE, use these atoms directly from `catalog/`.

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

## Optional: Install the Kailash Packages

You do not need this for any drill or case. It is for course builders who want to write and run their own Kailash examples. The installed files take about 7 GB on Linux.

```bash
uv sync --extra kailash
```

## License

Apache 2.0 — [Terrene Foundation](https://terrene.foundation) (Singapore CLG)

Specifications (CARE, EATP, CO, PACT) are licensed under CC BY 4.0.
