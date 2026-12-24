---
atom_id: SC-P-035
name: Configure a full-constraint assessment (Spectrum Level 1)
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how]
applications: [COE]
spec_lineage:
  - CO § Step 1 Domain Analysis — COE Spectrum Level 1 (Full Constraint)
  - CO § Layer 3 Guardrails — Rule classification (critical vs advisory)
  - CARE § 02-architecture/01-dual-plane — Trust Plane / Execution Plane separation
journal_evidence:
  - path: atelier/co-education/.claude/agents/instructor/assessment-designer.md
    polarity: POSITIVE
    quote: "Assessments resist trivial AI completion when they:\n- Require **context-specific application** (the student's own data, their institution, their clinical placement)\n- Involve **process documentation** (showing the reasoning journey, not just the destination)"
  - path: atelier/co-education/.claude/rules/domain-integrity.md
    polarity: POSITIVE
    quote: "Never design assessments that can be completed entirely through recall or reproduction of information. These are trivially AI-completable and do not test genuine understanding."
evidence_note: "Draft. Cites design sources only: an agent definition and a rule, plus the COE spec in spec_lineage. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the Level 1 split (instructor defines all five layers, student defines prompts and decisions), the critical/advisory rule classes, and the five student workflow phases. This atom's own suggestions, untested: when to use Level 1, how each layer is filled in, the drill's minimum counts and scoring, and the argument for why the design resists stronger models.

Configure all five CO layers for a student assessment so the student operates entirely within constraints. The instructor defines Layer 1 (Intent — which agents the student interacts with), Layer 2 (Context — what knowledge base the agents carry), Layer 3 (Guardrails — which rules are critical vs advisory and what the student cannot override), Layer 4 (Instructions — the workflow phases the student follows), and Layer 5 (Learning — what the system observes about the student's process). The student defines only prompts and decisions within that envelope. The assessment then measures the quality of the student's thinking within the constraints — the questions they asked, the redirections they made, the judgment calls they exercised — not the polish of the output or recall of facts.

This is the COE Spectrum Level 1 move. It is the most constrained level, and the COE spec calls its meta-competency "most stable — robust to AI advancement." The reasoning offered here is that the student's contribution is judgment within a fixed system. A better model may polish the output, but the assessment reads the deliberation log. Whether that holds as models improve has not been tested.

## When it fires

When an instructor designs the first AI-assisted assessment for a course. This atom treats Level 1 as the entry point for courses that have not previously used AI in assessment. It fires specifically when: (a) students have not yet demonstrated they can design their own agent configurations, (b) the instructor needs to ensure fairness by holding the AI environment constant across all students, and (c) the assessment goal is to test thinking quality, not AI proficiency.

## What it serves

CO § Step 1 Domain Analysis defines the COE Spectrum with four levels. At Level 1 (Full Constraint), the instructor defines "Everything (all 5 layers)," the student defines "Only prompts & decisions," and what is assessed is "Quality of thinking within constraints." The meta-competency at Level 1 is "Operating within constraints (most stable — robust to AI advancement)."

CO § Layer 3 (Guardrails) classifies five rules. Three are critical with hard enforcement: model constraint ("Fairness requires same model for all students"), scope boundary ("Student must stay within assignment parameters"), and hash chain integrity ("Academic integrity depends on unbroken chain"). Two are advisory with soft enforcement: quality over quantity in the rubric, and cultural sensitivity. The spec applies this to COE as a whole, not to Level 1 alone. Asking the instructor to classify every further guardrail the same way, and letting students deviate from advisory rules with a justification, is this atom's suggestion.

CARE § Dual Plane supplies the philosophical grounding. The Trust Plane (instructor) defines the constraint envelope. The Execution Plane (student) operates within it. The assessment reads the student's Trust Plane contributions — their judgment calls, corrections, and redirections — not just the Execution Plane output. This is the same separation that governs human-AI collaboration in production CO systems: the human defines intent and constraints, the AI executes within them, and the quality metric is the human's orchestration, not the AI's output.

## Evidence walkthrough

- **assessment-designer agent** (POSITIVE) — The COE assessment-designer agent specifies that AI-resilient assessments require "context-specific application" and "process documentation (showing the reasoning journey, not just the destination)." A Level 1 design can use both: the assignment brief can supply a specific context, and the deliberation log provides process documentation (the instructor reads the journey, not just the destination). The agent also specifies "AI-resilience analysis" as part of every assessment design. This atom's argument is that Level 1 resilience comes from grading judgment instead of output quality; the agent definition does not make that claim.

- **domain-integrity rules** (POSITIVE) — The rule "Never design assessments that can be completed entirely through recall or reproduction of information" is the negative test for Level 1 correctness. A Level 1 assessment that asks students to prompt the AI for factual answers and grades the answers violates this rule — it is trivially AI-completable. The correct Level 1 assessment grades the student's questioning strategy, their recognition of when the AI is wrong, and their decision to redirect. The rule "Every assessment must have an accompanying rubric with explicit criteria, performance levels, and descriptors" applies directly: the rubric must be explicit. That its Level 1 dimensions should describe deliberation quality, not output quality, is this atom's application of the spec.

## How to drill it

Give the practitioner a course description (undergraduate, 200 students, business analytics) and an assignment brief (students use an AI agent to analyze a real business case). The practitioner must:

1. **Define Layer 1 (Intent)** — specify the agent specializations the student interacts with (e.g., a Domain Expert configured with the case materials, a Methodology Guide configured with the analytical framework). State what each agent knows and what it does not know.
2. **Define Layer 2 (Context)** — specify the knowledge base loaded at session start: the case document, the analytical framework, the rubric, and any disciplinary conventions. State what is NOT in the knowledge base (the student must supply their own judgment about what matters).
3. **Define Layer 3 (Guardrails)** — classify at least 5 rules as critical or advisory. At minimum: model constraint (critical), scope boundary (critical), output length limit (advisory), citation format (advisory), and one rule the practitioner must choose to classify.
4. **Define Layer 4 (Instructions)** — specify the workflow phases the student follows (the COE spec's are setup, exploration, development, refinement, submission) with evidence requirements at each phase.
5. **Define Layer 5 (Learning)** — specify what the system observes: decision points logged, corrections and redirections captured, timing patterns recorded.
6. **Write the rubric** — at least 4 dimensions, each grading deliberation quality (not output quality). Example dimensions: question quality, redirection effectiveness, constraint compliance, insight originality.
7. **State the AI-resilience argument** — explain in 2-3 sentences why this assessment cannot be trivially completed by a more powerful model.

Score (10 points): 2 points each for Layers 1 and 3, 1 point each for Layers 2, 4, and 5, 2 points for rubric dimensions that grade process not output, 1 point for the AI-resilience argument, minus 1 point for any rubric dimension that grades output polish or factual recall.

## Common failure mode

The instructor defines all five layers but writes rubric dimensions that grade the AI's output rather than the student's orchestration. Example: "Quality of analysis (depth, accuracy, insight)" grades what the AI produced. "Quality of questioning strategy (did the student ask follow-up questions that changed the AI's direction?)" grades what the student did. The fix is to rewrite every rubric dimension with the subject as the student's action, not the output's property. If a rubric dimension can be scored without reading the deliberation log — by looking only at the final output — it is an output-quality dimension and does not belong at Level 1.

A second failure mode: the instructor classifies all guardrails as critical, leaving the student no room for judgment. If every rule is hard-enforced, the student's only contribution is prompts, and the assessment collapses to "did the student type good prompts" — which IS trivially AI-completable (a student can ask another AI to generate the prompts). At least some guardrails must be advisory so the student must exercise judgment about when to deviate.

## Related atoms

- SC-P-036 (Spectrum Level 2 — partial freedom) — the next level up, where the student defines agents and knowledge base but the instructor still controls guardrails and workflow. Level 1 is prerequisite.
- SC-P-039 (meta-competency progression) — the four-level progression from "operating within constraints" (Level 1) through designing constraints for others (Level 4). This atom is the entry point.
- SC-A-008 (rule classification critical vs advisory) — the artifact skill for classifying rules, which the instructor exercises at Level 1 when deciding which guardrails are critical vs advisory.
- SC-A-012 (CLAUDE.md as Layer 2 context) — the master directive pattern. At Level 1, the instructor's assignment brief functions as the CLAUDE.md: the single document that sets the context for everything the student does.
- SC-B-015 (MUST rule semantic reinterpretation) — when adapting COC rules to a COE context, MUST rules may require reinterpretation (e.g., "no stubs" in code becomes "no unsupported claims" in analysis). The instructor must decide which rules transfer literally and which require semantic mapping.
- SC-P-023 (insert a gate, not a check) — the workflow design principle that applies to Layer 4. Each phase boundary in the student workflow should be a gate (requires evidence before proceeding) rather than a check (proceeds regardless).
