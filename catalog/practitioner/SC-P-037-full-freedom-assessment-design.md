---
atom_id: SC-P-037
name: Scope a full-freedom assessment where students design the constraints themselves
craft_layer: practitioner
destination: forge
craft_areas: [decide, attend-how]
applications: [COE]
spec_lineage:
  - CO § Step 1 Domain Analysis — COE Spectrum Level 3 (Full Freedom)
  - CO § Layer 4 Instructions — Structured workflow design (student creates at Level 3)
  - CO § Layer 5 Learning — Observation and knowledge growth (student-designed at Level 3)
journal_evidence:
  - path: atelier/co-education/.claude/rules/domain-integrity.md
    polarity: POSITIVE
    quote: "Assessments must be designed so that AI use either does not help (oral exams, in-class demonstrations, process portfolios) or where AI becomes a tool that still requires the student's judgment. Never rely on AI detection as the primary integrity mechanism."
evidence_note: "Draft. Cites one design source, a rule that covers only the retained safety boundary; the Level 3 design rests on the COE spec in spec_lineage. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the Level 3 split ("Nothing (minimal safety)" from the instructor, "Everything" from the student) and what is assessed. This atom's own suggestions, untested: the choice of integrity, budget, and deadline as the three safety boundaries, the 50% weighting, and the failure modes.

Design an assessment at COE Spectrum Level 3 (Full Freedom) where the instructor provides only minimal safety constraints and the student defines everything else — all five CO layers. The student chooses their own agents (Layer 1), builds their own knowledge base (Layer 2), sets their own guardrails (Layer 3), designs their own workflow (Layer 4), and defines what their system should learn over time (Layer 5). The assessment surface expands from "quality of thinking within constraints" (Level 1) to "Full CO setup + output + deliberation." This is where students learn to design the constraints themselves — the meta-competency that COE Spectrum Level 3 targets.

The spec says only that the instructor keeps "minimal safety." This atom suggests three boundaries: academic integrity rules (non-negotiable), a resource budget (maximum token spend, API cost ceiling, or compute allocation), and a submission deadline. Everything else is the student's design space. The assessment measures whether the student's constraint design produces good outcomes, not just whether the student produces a good artifact within given constraints.

## When it fires

Two trigger conditions:

1. Students have demonstrated competence at Level 2 (designing agents and knowledge bases within instructor-set guardrails and workflows) and are ready to take full ownership. Jumping to Level 3 without Level 2 mastery produces students who cannot distinguish between productive freedom and undirected flailing.
2. The learning outcome requires evaluating the student's ability to make constraint design decisions — not just execute within constraints. This fires in capstone courses, independent studies, and final-year projects where the educational goal is "can you architect a solution?" rather than "can you solve this problem?"

## What it serves

COE § Step 1 Domain Analysis defines the COE Spectrum as four levels of student freedom. At Level 3 (Full Freedom), the instructor defines "Nothing (minimal safety)," the student defines "Everything," and what is assessed is "Full CO setup + output + deliberation." The meta-competency tested at Level 3 is "designing the constraints themselves" — a qualitative shift from Level 2's "designing within constraints."

CO § Layer 4 (Instructions) specifies structured workflow design with phases, approval gates, and evidence requirements. At Level 3, the student creates this structure rather than operating within it. The assessment must evaluate whether the student's workflow design is sound — whether the phases make sense, whether the gates catch real failures, whether the evidence requirements are meaningful.

CO § Layer 5 (Learning) specifies observation targets, confidence thresholds, and knowledge curation. At Level 3, the student decides what their system should observe, when to formalize patterns, and how to curate knowledge. The assessment must evaluate whether the student's learning design would improve the system over time.

## Evidence walkthrough

- **domain-integrity.md, Rule 4** (POSITIVE) — "Assessments must be designed so that AI use either does not help (oral exams, in-class demonstrations, process portfolios) or where AI becomes a tool that still requires the student's judgment." This atom reads the rule as part of the minimal safety the instructor retains at Level 3; the rule itself does not mention the levels. The instructor does not police AI use through detection; instead, the assessment design makes AI a tool that amplifies the student's constraint-design skill rather than replacing it. The argument for Level 3 is that grading the constraint design makes the student's own decisions the assessment surface. A student could still ask an AI to propose those decisions, so the deliberation log matters here too.

## How to drill it

The practitioner designs a Level 3 assessment for a specific course context. Then:

1. Define the three minimal safety boundaries the instructor retains (academic integrity, resource budget, deadline). For each, explain why removing it would create unacceptable risk — this forces the practitioner to distinguish genuine safety constraints from habit-driven instructor control.
2. Define the five CO layers the student must design: what agents to use, what knowledge to build, what guardrails to set, what workflow to follow, what the system should learn. For each layer, define the assessment criteria — how will you evaluate whether the student's design is good?
3. Construct a rubric where at least 50% of the weight is on the CO setup quality (constraint design, workflow soundness, learning design) and at most 50% on the output quality. This forces the assessment to evaluate the meta-competency.
4. Identify 2 failure modes specific to Level 3 that do not exist at Level 2 (e.g., students who produce excellent outputs with incoherent constraint designs; students who over-engineer guardrails as a substitute for good judgment).

Scoring: safety boundary justification (are the retained constraints truly minimal and truly necessary?), layer assessment criteria specificity (can a second marker use these criteria independently?), rubric balance (does setup quality genuinely outweigh output quality?), failure mode realism (are the identified failures things that actually happen?).

## Common failure mode

The practitioner retains too many instructor constraints and calls it Level 3. Telltale sign: the assessment specifies which tools students must use, which data sources are acceptable, or what format the output must take. These are Level 2 constraints (instructor defines guardrails and workflow). At Level 3, the student decides whether to use a particular tool, which data sources to consult, and what format serves the output best. The instructor assesses the decision quality, not the decision itself.

A second failure mode: the practitioner designs a Level 3 assessment but grades it with Level 1 criteria (output quality only, ignoring the constraint design). This produces students who learn that the constraint-design freedom was decorative — the grade still depends on the final artifact. The rubric must make constraint-design quality load-bearing: a brilliant output produced by an incoherent CO setup should score lower than a good output produced by a well-designed CO setup.

## Related atoms

- SC-P-036 (Level 2 assessment — prerequisite): Level 2 teaches designing agents and knowledge bases within instructor-set guardrails. Level 3 removes those guardrails.
- SC-P-038 (Level 4 — next step): Level 4 asks the student to design a CO setup for someone ELSE, adding knowledge transfer to the assessment surface.
- SC-P-039 (meta-competency progression): the four-level progression as a coherent framework.
- SC-A-014 (milestone decomposition): at Level 3, the student must decompose their own project into milestones — a skill that is given to them at Level 1-2.
- SC-P-007 (session completion state): at Level 3, the student defines what "done" means — an assessment-design decision that is instructor-provided at Level 1-2.
- SC-B-005 (spec-to-code conformance): at Level 3, the student authors their own spec and then must conform to it — self-imposed constraint discipline.
