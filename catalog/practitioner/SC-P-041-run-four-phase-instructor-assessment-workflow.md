---
atom_id: SC-P-041
name: Run the four-phase instructor assessment workflow
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, intervene-when]
applications: [COE]
spec_lineage:
  - CO § Layer 4 Instructions — Instructor assessment workflow (4 phases)
  - CO § Layer 4 Instructions — Approval gates (3 gates)
  - PACT § Operating Envelopes — Gate criteria as envelope constraints on assessment progression
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| 1 | Calibration | Sample logs + rubric | Calibration anchors | Inter-rater agreement |\n| 2 | AI Scoring | All logs + calibration | Preliminary scores | Dimension scores + evidence |\n| 3 | Review | Flagged cases + sample | Reviewed scores | Human review notes |\n| 4 | Moderation | All scores + distribution | Final grades | Moderation adjustments |"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| Gate 1 | Calibration → Scoring | Are calibration anchors representative? | Inter-rater agreement > 0.7 |\n| Gate 2 | AI Scoring → Review | Are scores plausible? Outliers identified? | Score distribution reasonable |\n| Gate 3 | Review → Moderation | Are edge cases resolved? | All flags adjudicated |"
  - path: atelier/co-education/.claude/agents/instructor/pedagogical-reviewer.md
    polarity: POSITIVE
    quote: "Never say 'this is fine.' Every assessment has room for improvement. Find it... Classify issues as Critical (must fix), Major (should fix), or Minor (worth fixing)."
  - path: atelier/co-education/.claude/agents/instructor/rubric-builder.md
    polarity: POSITIVE
    quote: "Ensure inter-rater reliability so two markers using the same rubric reach similar conclusions"
evidence_note: "Draft. Cites design sources only: the COE spec and agent definitions. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the four phases with their inputs, outputs, and required evidence, and the three gates with their criteria. This atom's own suggestions, untested: how each phase is carried out, including the sample sizes, the second-rater protocol, one anchor per level per dimension, the flag types, the disposition categories, the distribution checks, and what happens when a gate fails.

Run the complete four-phase instructor assessment workflow from calibration through final grades. The phases, inputs, outputs, and gates below come from the COE spec; the working details in each step are suggestions.

1. **Calibration** — Take a sample of student deliberation logs (for example, 5-10 from a class of 80), score them independently against the rubric, compare scores with a second rater (human or AI-as-second-rater), and produce calibration anchors that define what each rubric level looks like in practice. The output is a set of anchor logs — one per performance level per dimension — that the AI scoring agent uses as its reference standard.

2. **AI Scoring** — Feed all student logs plus the calibration anchors to the assessment agent ensemble. The ensemble produces preliminary scores: a dimension-level score for each student, with evidence citations from the log that justify each score. The output is a full score matrix plus a flagged-cases list (statistical outliers, borderline scores, anomaly-flagged submissions).

3. **Review** — The instructor examines every flagged case plus a random sample of unflagged cases. For each, the instructor reads the log, reads the AI's evidence citations, and either confirms or overrides the score with a human review note explaining the reasoning. The output is a reviewed score set where every flag has a disposition.

4. **Moderation** — The instructor examines the full score distribution, checks for systematic bias (dimension skew, cohort-level anomalies, AI scoring patterns), and makes moderation adjustments. The output is the final grade set with a moderation report documenting any adjustments and their rationale.

Three approval gates separate the phases. Gate 1 (between Calibration and AI Scoring) uses the COE spec's criterion, "Inter-rater agreement > 0.7." The spec does not name an agreement statistic, so the number is illustrative until the team chooses one: percent agreement and Cohen's kappa give different values for the same ratings. If the calibration anchors do not produce consistent scoring, the anchors are reworked before any student is scored. Gate 2 (between AI Scoring and Review) requires the score distribution to be reasonable. As a suggestion, if the distribution is bimodal, heavily skewed, or has implausible outliers, the scoring prompt or calibration anchors are revisited. Gate 3 (between Review and Moderation) requires all flags to be adjudicated — no student enters final grading with an unresolved flag.

This is the instructor-side counterpart to the student workflow. The student workflow produces the deliberation logs; this workflow grades them. The two workflows share the same CO Layer 4 architecture: phases with defined inputs, outputs, evidence requirements, and approval gates.

## When it fires

When an instructor has a set of student deliberation logs to grade and a rubric to grade them against. It fires specifically when: (a) the class is large enough that the instructor cannot hand-grade every log (perhaps 30 or more students), (b) the assessment uses a structured rubric with multiple scorable dimensions, and (c) the instructor needs a defensible, auditable grading process that can withstand student appeals and external review. It also fires at smaller scale when the instructor wants to establish calibration discipline even with a manageable class size — the workflow scales down gracefully (fewer samples, faster gates) but the phase structure remains.

## What it serves

CO § Layer 4 (Instructions) defines the Instructor Assessment Workflow as a four-phase structured workflow with explicit inputs, outputs, and evidence requirements at each phase. The four phases — Calibration, AI Scoring, Review, Moderation — can be compared to the COC development workflow: each phase transforms defined inputs into defined outputs, and gates between phases prevent downstream phases from inheriting upstream errors.

CO § Layer 4 also defines three Approval Gates between the phases. Gate 1 ("Are calibration anchors representative? Inter-rater agreement > 0.7") enforces scoring consistency before any student sees a score. Gate 2 ("Are scores plausible? Outliers identified? Score distribution reasonable") enforces distributional sanity before human review begins. Gate 3 ("Are edge cases resolved? All flags adjudicated") enforces completeness before final grades are released. The gates convert the workflow from "grade and hope" to "grade, verify, then release" — the same quality-gate pattern COC uses between analyze/todos/implement/redteam.

PACT (spec) § Operating Envelopes offers a way to think about the gates. On this atom's reading, each gate criterion works like an envelope constraint: the workflow cannot progress past the gate unless the criterion is satisfied. The Gate 1 criterion is a numerical bound analogous to PACT's Financial and Temporal envelope dimensions — it constrains the assessment pipeline's progression rather than constraining an agent's action space. If the criterion is not met, the workflow loops back to recalibrate rather than proceeding with unreliable anchors.

## Evidence walkthrough

- **COE spec, Instructor Assessment Workflow table** (POSITIVE) — The spec defines exactly four phases in a fixed sequence: Calibration (inputs: sample logs + rubric; outputs: calibration anchors; evidence: inter-rater agreement), AI Scoring (inputs: all logs + calibration; outputs: preliminary scores; evidence: dimension scores + evidence), Review (inputs: flagged cases + sample; outputs: reviewed scores; evidence: human review notes), Moderation (inputs: all scores + distribution; outputs: final grades; evidence: moderation adjustments). This is the normative source for the workflow structure. The spec also defines the three approval gates with explicit criteria, establishing that progression is not automatic — each gate requires human judgment.

- **pedagogical-reviewer agent** (POSITIVE) — The agent's operating principle "Never say 'this is fine.' Every assessment has room for improvement. Find it" embodies the Review phase's stance: the instructor reviewing AI-generated scores must approach each flagged case as improvable, not as confirmed. The agent's classification system — "Classify issues as Critical (must fix), Major (should fix), or Minor (worth fixing)" — was written for reviewing assessment designs. This atom borrows it for reviewing scores: a flagged case is either a Critical override (AI score is wrong), a Major adjustment (AI score is directionally right but the evidence is weak), or a Minor confirmation (AI score and evidence hold up). The aim is to stop the instructor from rubber-stamping AI scores without reading the evidence.

- **rubric-builder agent** (POSITIVE) — The agent's mandate to "Ensure inter-rater reliability so two markers using the same rubric reach similar conclusions" states the same goal as Gate 1. Calibration exists precisely because inter-rater reliability cannot be assumed — even with a well-designed rubric, two raters (human-human or human-AI) may diverge without calibration anchors. The rubric-builder frames reliability as a design property of the rubric ("descriptors must be behavioral, not comparative"; "each performance level must be distinguishable"), but the assessment workflow operationalizes it: design the rubric well (rubric-builder's job), then verify it produces reliable scoring (Gate 1's job).

## How to drill it

Give the practitioner a scenario: 80 students in an undergraduate data science course submitted deliberation logs from a 2-week assignment on building a customer churn prediction model. The instructor has a rubric with 6 dimensions (problem framing, data handling, model selection rationale, evaluation rigor, ethical consideration, communication clarity). The practitioner must:

1. **Design the Calibration phase** — Select a calibration sample (how many logs, what selection criteria), define the second-rater protocol (who or what serves as the second rater), specify how calibration anchors are produced (one anchor per level per dimension), and state the Gate 1 criterion, naming the agreement statistic.
2. **Design the AI Scoring phase** — Specify the scoring prompt structure (how calibration anchors are injected, how dimension scores and evidence citations are requested), define the flagging rules (what triggers a flag: outlier scores, borderline scores, anomaly patterns), and state the Gate 2 criterion.
3. **Design the Review phase** — Specify the review protocol (how many flagged cases, how many random unflagged cases, what the instructor writes for each reviewed case), define the disposition categories (confirm, adjust, override), and state the Gate 3 criterion.
4. **Design the Moderation phase** — Specify what distributional checks the instructor performs (mean, spread, dimension skew, grade boundary clustering), define the moderation adjustment protocol (when adjustments are warranted, how they are documented), and state the release criteria.

Score: 2 points each for Calibration, AI Scoring, and Review, and 1 point for Moderation, if correctly designed (7 total), 1 point per gate criterion that is specific and measurable (3 total), minus 2 points for any phase that has no evidence requirement, minus 2 points for any gate that the AI can pass without human judgment.

## Common failure mode

The practitioner collapses the Review and Moderation phases into one. "I review the flagged cases and then release the grades." This misses the distributional judgment that Moderation provides. Review is case-level: the instructor reads individual logs and confirms or overrides individual scores. Moderation is cohort-level: the instructor examines the full distribution and asks "does this distribution make sense for this assignment and this class?" A class where 60% of students score Distinguished on ethical consideration but only 10% score Distinguished on problem framing reveals something about the assignment design, not just about individual students. The moderation phase is where the instructor catches systematic effects — AI scoring bias toward certain rubric dimensions, rubric dimensions that fail to discriminate, or cohort-level patterns that indicate the assignment was too easy or too hard on specific dimensions. Without a separate Moderation phase, these patterns are invisible.

A second failure mode: the practitioner copies "Inter-rater agreement > 0.7" from the spec but does not say which statistic it applies to or what happens when agreement falls short. The gate is not just a threshold — it is a decision point. When it is missed, the practitioner must specify the recalibration protocol: re-examine the rubric descriptors for ambiguity, rescore the calibration sample with revised anchors, and re-check agreement. A gate without a failure path is a check, not a gate — the same distinction SC-P-023 draws between "assert and hope" and "gate and recalibrate."

## Related atoms

- SC-P-040 (assessment agent ensemble) — The AI agents used in Phase 2 (Rubric Scorer, Pattern Detector, Anomaly Flagger, Quality Assessor, Summary Generator). This atom teaches how to run the workflow; SC-P-040 teaches how to configure the agents that execute Phase 2.
- SC-P-035 (Level 1 assessment — full constraint) — What is being graded. The student workflow produces the deliberation logs that enter this workflow as Phase 1 inputs. Level 1's rubric dimensions (question strategy, redirection effectiveness, contradiction recognition, judgment under ambiguity, constraint compliance) are the dimensions this workflow scores.
- SC-P-042 (approval gates) — The inter-phase transitions. This atom treats gates as workflow steps; SC-P-042 teaches gate design as a standalone skill (criteria selection, failure paths, escalation protocols).
- SC-P-023 (insert a gate, not a check) — The design principle that each inter-phase boundary should be a gate (requires evidence and has a failure path) rather than a check (proceeds regardless). Gate 1's recalibration loop is an instance of this principle.
- SC-B-006 (multi-round convergence) — Calibration is convergence. The calibration phase iterates until inter-rater agreement exceeds the threshold — the same multi-round convergence pattern that COC red-teaming uses to converge on a stable codebase.
- SC-P-048 (deliberation log assessment) — What the workflow grades. The deliberation log is the assessment artifact; this atom teaches the workflow that processes it.
