---
atom_id: SC-P-042
name: Configure approval gates with evidence requirements
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how]
applications: [COE]
spec_lineage:
  - CO § Layer 4 Instructions — Approval Gates (3 gates requiring human judgment between assessment phases)
  - CO § Layer 4 Instructions — Evidence Requirements (per-phase completion evidence)
  - PACT § Operating Envelopes — Gates as formal boundary transitions with quantitative criteria
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Gate 1 | Calibration → Scoring | Are calibration anchors representative? | Inter-rater agreement > 0.7\nGate 2 | AI Scoring → Review | Are scores plausible? Outliers identified? | Score distribution reasonable\nGate 3 | Review → Moderation | Are edge cases resolved? | All flags adjudicated"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Phase | Name | Inputs | Outputs | Evidence Required\n1 | Calibration | Sample logs + rubric | Calibration anchors | Inter-rater agreement\n2 | AI Scoring | All logs + calibration | Preliminary scores | Dimension scores + evidence\n3 | Review | Flagged cases + sample | Reviewed scores | Human review notes\n4 | Moderation | All scores + distribution | Final grades | Moderation adjustments"
evidence_note: "Draft. Cites one design source, the COE spec. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the three gates, the question each one asks, and its criterion, including "Inter-rater agreement > 0.7" for Gate 1. This atom's own suggestions, untested: the evidence artifacts, the examples of an implausible distribution, the failure responses, the escalation paths, and the gate/check distinction.

Configure the three approval gates in the COE instructor assessment workflow with testable criteria and explicit evidence requirements. The COE spec defines a 4-phase instructor workflow (Calibration, AI Scoring, Review, Moderation) with three gates between them. Each gate is a human judgment point that blocks progression until specific evidence criteria are met. The practitioner learns to:

1. Set a testable criterion for each gate. The COE spec's approval gates table supplies the starting point: "Inter-rater agreement > 0.7" for Gate 1, "Score distribution reasonable" for Gate 2, and "All flags adjudicated" for Gate 3. The spec does not name an agreement statistic for Gate 1, so treat 0.7 as illustrative until the team chooses one and confirms the cut-off suits it.
2. Define the evidence artifacts each gate requires — not just "are we done?" but "what specific artifacts prove we are done?"
3. Distinguish between gates (human judgment points that block progression) and checks (automated verifications that flag issues but do not block).

A gate without a threshold is a suggestion. A gate without evidence artifacts is a ceremony. The move is to make every gate specific enough that a different instructor could evaluate the same criteria and reach the same pass/fail decision.

## When it fires

When an instructor is operationalizing AI-assisted grading for the first time and must decide: what must be true before AI scoring begins? What must be true before human review begins? What must be true before final moderation? The move fires at the moment the instructor transitions from "I will grade the assignments" to "I will design a workflow that grades the assignments with AI assistance and human oversight at defined checkpoints." It also fires when an existing assessment workflow produces unexpected grade distributions — the diagnosis is often a missing or under-specified gate that allowed a flawed calibration or an unreviewed AI scoring pass to proceed unchecked.

## What it serves

CO § Layer 4 (Instructions) defines the instructor assessment workflow with four phases and three approval gates. The spec is explicit about what each gate asks:

- **Gate 1 (Calibration to Scoring)**: "Are calibration anchors representative?" with the criterion "Inter-rater agreement > 0.7" (COE spec § Approval Gates). The spec names no statistic; percent agreement and Cohen's kappa, for example, give different values for the same ratings, so the number means little until one is chosen. This gate ensures that the scoring rubric has been calibrated against sample student work before AI scoring begins. Without it, the AI scores against an uncalibrated rubric — the scores may be internally consistent but systematically miscalibrated against the instructor's intent.
- **Gate 2 (AI Scoring to Review)**: "Are scores plausible? Outliers identified?" with the criterion "Score distribution reasonable." This gate ensures that the AI scoring pass produced a distribution that makes pedagogical sense before humans spend time reviewing individual cases. A bimodal distribution when the cohort is known to be homogeneous, or a distribution with no scores below 70% when the assignment was genuinely difficult, may signal a calibration failure and is worth checking before per-student review.
- **Gate 3 (Review to Moderation)**: "Are edge cases resolved?" with the criterion "All flags adjudicated." As a working rule, this atom suggests that every flagged case gets a written resolution — either the flag was a false positive (documented) or the score was adjusted (documented). No flagged case passes to moderation with an unresolved status.

PACT (spec) § Operating Envelopes offers a way to read gates as formal boundary transitions. The mapping is this atom's. An operating envelope defines what an agent (human or AI) may do within a bounded domain. The gate is the point where one envelope ends and another begins — the Calibration envelope (the AI may not score until calibration is confirmed) gives way to the AI Scoring envelope (the AI may now score, but humans may not yet moderate). Each gate is a boundary transition that requires evidence the previous envelope's conditions were satisfied.

## Evidence walkthrough

- **COE spec § Approval Gates** (POSITIVE) — The spec defines all three gates in a structured table with phase transitions, human judgment questions, and criteria. The table structure itself is the design pattern: every gate has a "between phases" column (which transition it governs), a "human judges" column (what question the human must answer), and a "criteria" column (what quantitative or qualitative threshold must be met). The three gates cover the full instructor workflow: no assessment phase proceeds without a preceding human judgment point. The spec also defines per-phase evidence requirements in the Instructor Assessment Workflow table: Calibration requires "inter-rater agreement," AI Scoring requires "dimension scores + evidence," Review requires "human review notes," and Moderation requires "moderation adjustments." These evidence types are the artifacts that feed each gate.

## How to drill it

A university assessment team is setting up AI-assisted grading for 3 courses (200 students total). The practitioner must configure all three gates for their instructor assessment workflow:

1. **Gate 1 (Calibration to Scoring)** — define the agreement statistic and its threshold, specify the calibration artifacts (how many sample logs, from which student percentiles, scored by how many raters), and state what happens if the threshold is not met (re-calibrate with different anchors, not lower the threshold).
2. **Gate 2 (AI Scoring to Review)** — define what "plausible score distribution" means for this cohort (expected range, acceptable skew, maximum percentage of outliers), specify the distribution artifacts (histogram, summary statistics, outlier list with preliminary explanations), and state what happens if the distribution is implausible (re-run scoring with adjusted calibration, not proceed and fix in review).
3. **Gate 3 (Review to Moderation)** — define what "all flags adjudicated" means (every flagged case has a human-written resolution note, not just a status change), specify the adjudication artifacts (flag register with resolution notes, breakdown of flag categories), and state what happens if flags remain unresolved (block moderation until resolved, not batch unresolved flags into moderation).
4. **Escalation paths** — for each gate, specify who can override a gate failure and under what conditions (e.g., the assessment lead can override Gate 1 with documented rationale, but Gate 3 cannot be overridden — all flags must be resolved).
5. **Time budget** — estimate the time required for each phase across 200 students and identify the bottleneck (typically human review in Phase 3).

Score: 2 points per gate correctly configured with threshold + evidence artifacts + failure response, 2 points for escalation paths that distinguish overridable from non-overridable gates, 2 points for time budget that identifies the bottleneck. Minus 2 points for any gate where the failure response is "lower the threshold" or "proceed anyway."

## Common failure mode

The practitioner configures gates with vague criteria: "Gate 1: make sure calibration is good." This is a ceremony, not a gate. The threshold is unspecified (which agreement statistic, and what value is acceptable?), the evidence is unnamed (how many sample logs? scored by whom?), and the failure response is absent (what happens if calibration is not good?). A vague gate will always pass because there is no specific criterion to fail against.

A second failure mode: configuring all three gates with the same failure response ("escalate to the assessment lead"). Escalation is not resolution. Gate 1 failure requires re-calibration with different anchors — an action the assessment team can take autonomously. Gate 2 failure may require revisiting the calibration (a Gate 1 re-do) or investigating a systematic AI scoring error. Gate 3 failure requires resolving specific flagged cases. Each gate failure has a different remediation path; a generic "escalate" hides the fact that the practitioner has not thought through the recovery procedure.

## Related atoms

- SC-P-041 (instructor assessment workflow) — the four-phase workflow where gates live. This atom teaches the gates; SC-P-041 teaches the phases.
- SC-P-023 (insert a gate, not a check) — the general principle that a gate is structural and blocks progression, while a check is ephemeral and flags issues. This atom is the COE-specific instantiation.
- SC-P-007 (session completion state) — the evidence pattern: completion is defined by specific artifacts, not by elapsed time or subjective readiness.
- SC-B-017 (verification gradient zone assignment) — the threshold pattern. Gate 1's agreement criterion works like a verification gradient threshold applied to assessment calibration.
- SC-P-035 (Level 1 assessment design) — the assessment being graded through these gates. The gates operate on the instructor side; Level 1 operates on the student side.
