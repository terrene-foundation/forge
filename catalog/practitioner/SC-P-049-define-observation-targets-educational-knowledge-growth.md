---
atom_id: SC-P-049
name: Define observation targets for educational knowledge growth
craft_layer: practitioner
destination: forge
craft_areas: [attend-what, attend-how]
applications: [COE]
spec_lineage:
  - CO § Layer 5 Learning — Observation targets (5 observables for educational knowledge growth)
  - CO § Layer 5 Learning — Confidence thresholds (formalization requires minimum evidence)
  - CO § 8 Principles — Principle 7 Knowledge Compounds (observations compound into institutional knowledge across cohorts)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| Student decision patterns | Common correction types, reasoning paths | Deliberation log analysis |\n| Rubric dimension difficulty | Which competencies students struggle with | Score distribution per dimension |\n| Anti-gaming triggers | Which attack vectors are attempted | Anomaly detection logs |\n| Assessment time per student | Scalability model accuracy | Instructor time tracking |\n| Calibration drift | Scoring consistency across cohorts | Cross-cohort calibration data |"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| Rubric calibration update | 0.7 | 3 cohorts | Instructor approval |\n| New anti-gaming mitigation | 0.6 | 2 confirmed attempts | Instructor approval |\n| Scoring agent refinement | 0.8 | 5 cohorts | Instructor + peer approval |"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Curator role assigned to: Course instructor (Level 1-2), department assessment committee (Level 3-4). Review frequency: End of each semester. Pruning criteria: Remove patterns based on single-cohort data after second cohort fails to confirm"
  - path: atelier/co-education/.claude/agents/instructor/learning-outcomes-mapper.md
    polarity: POSITIVE
    quote: "Identify coverage gaps where program-level outcomes are not addressed by any course... Ensure progression so that outcomes build in complexity across a program (introduce, develop, master)"
evidence_note: "Draft. Cites design sources only: the COE spec and an agent definition. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the five observables, the three confidence thresholds with their minimum observations and approvals, the curator roles, the review frequency, and the pruning criterion. This atom's own suggestions, untested: the reasons given for the different thresholds, the mapping of observables to data sources, and the review agenda. The spec does not say how a confidence score is calculated, so a team must define that before using the thresholds.

Design the observation system that converts each semester's assessment data into institutional knowledge for the next semester. The practitioner must define all five COE observation targets, set confidence thresholds for formalizing observations into permanent artifacts, and implement the knowledge curation cycle that prunes single-cohort anomalies from genuine cross-cohort patterns.

CO § Layer 5 (Learning) defines five observation targets for educational knowledge growth:

| Observable                  | What it reveals                           | Capture method                   |
| --------------------------- | ----------------------------------------- | -------------------------------- |
| Student decision patterns   | Common correction types, reasoning paths  | Deliberation log analysis        |
| Rubric dimension difficulty | Which competencies students struggle with | Score distribution per dimension |
| Anti-gaming triggers        | Which attack vectors are attempted        | Anomaly detection logs           |
| Assessment time per student | Scalability model accuracy                | Instructor time tracking         |
| Calibration drift           | Scoring consistency across cohorts        | Cross-cohort calibration data    |

The spec gives each observable its own capture method. This atom maps them to places in the assessment architecture. Student decision patterns live in the deliberation logs themselves (Layer 4 workflow outputs). Rubric dimension difficulty lives in the scoring results (Layer 4 assessment workflow outputs). Anti-gaming triggers live in the Anomaly Flagger's detection logs (Layer 1 agent outputs). Assessment time per student lives in the instructor's operational records (outside the CO layer stack entirely — this is meta-operational data about the workflow itself). Calibration drift lives in the cross-cohort comparison of calibration anchors (Layer 5 historical data). The practitioner must understand that "define observation targets" means instrumenting five different data sources, not adding five fields to one table.

The observation targets produce raw data. Formalizing that data into permanent artifacts — updated rubrics, new anti-gaming rules, refined scoring agents — requires clearing confidence thresholds:

| Artifact type              | Confidence threshold | Minimum observations | Approval required          |
| -------------------------- | -------------------- | -------------------- | -------------------------- |
| Rubric calibration update  | 0.7                  | 3 cohorts            | Instructor approval        |
| New anti-gaming mitigation | 0.6                  | 2 confirmed attempts | Instructor approval        |
| Scoring agent refinement   | 0.8                  | 5 cohorts            | Instructor + peer approval |

The numbers in this table are the spec's. The spec does not explain why they differ or how to calculate a confidence score; the reasons below are this atom's. Anti-gaming mitigations have the lowest threshold (0.6, 2 confirmed attempts) because gaming intelligence degrades with delay — a new attack vector that takes 5 cohorts to formalize is an attack vector that succeeds unchecked for 4 cohorts. Rubric calibration updates require more evidence (0.7, 3 cohorts) because a premature rubric change affects every student's grade in every subsequent cohort — the cost of a false positive is higher. Scoring agent refinements have the highest threshold (0.8, 5 cohorts) because changing the scoring agent's behavior changes how every dimension is scored for every student — the blast radius is maximal and requires both instructor and peer approval as a safeguard.

The knowledge curation cycle completes the system. The spec assigns the curator role to the course instructor for COE Spectrum Levels 1-2 and to the department assessment committee for Levels 3-4. A likely reason is that at higher levels, students design their own constraints, and the observations affect program-level assessment policy, not just one course. Review frequency is end of each semester. The pruning criterion is specific: "Remove patterns based on single-cohort data after second cohort fails to confirm." This is the anti-overcorrection mechanism — a pattern observed in one cohort might be a cohort-specific effect (an unusually strong or weak class, an external event, a one-time assignment variant). The second cohort is the confirmation gate. If the pattern recurs, it stays under observation until it meets the threshold for its artifact type (3 cohorts for a rubric update). If it does not, it is pruned to prevent institutional knowledge pollution.

This is where Principle 7 (Knowledge Compounds) becomes operational. Each cohort produces observations. Observations that clear confidence thresholds become permanent artifacts. Permanent artifacts improve the next cohort's assessment. The compounding is cross-cohort, not within-cohort — a single cohort cannot compound its own knowledge because there is no confirmation gate within a single run. The compounding happens between cohort N's observations and cohort N+1's starting state. The five capture methods supply the observations; the confidence thresholds are the quality gate; the approval step is the formalization mechanism; and the pruning criterion is the anti-pollution mechanism. All four are required for knowledge to compound rather than accumulate.

The explicit NOT-codify discipline (taught by SC-A-001) is the session-scale version of the semester-end pruning criterion. At both scales, the practitioner must decide what to keep and what to discard. The observation system this atom teaches provides the data that makes those decisions evidence-based rather than impressionistic.

## When it fires

Three trigger conditions:

1. An instructor completing their second semester of an AI-assisted course has observation data from both cohorts but no systematic process for deciding which observations to formalize. They notice that rubric dimension difficulty shifted between cohorts — communication clarity was the weakest dimension in cohort 1 but model selection rationale was weakest in cohort 2. Without the observation system, the instructor cannot determine whether this reflects a real change in student preparation, a rubric ambiguity that affects different cohort compositions differently, or normal cohort-to-cohort variation. The practitioner must design the observation targets and confidence thresholds that would make this determination evidence-based.

2. A department assessment committee is evaluating whether to update the anti-gaming rules for a Level 3 (full freedom) assessment after a single cohort showed a new gaming pattern — students coordinating constraint designs through a shared document before the assessment began. The practitioner must apply the confidence threshold framework: is one cohort of evidence sufficient to formalize a new anti-gaming mitigation? (It can be: the minimum is 2 confirmed attempts, not 2 cohorts, so 2 confirmed uses of the same vector in one cohort meet that part. The confidence threshold of 0.6 and instructor approval still apply.)

3. A course designer is building the first offering of a new AI-assisted course and needs to instrument the assessment pipeline for observation from day one. The practitioner must design the five capture methods before any data exists, set initial thresholds based on the COE spec defaults, and establish the semester-end review process — knowing that the first cohort's data is all baseline (no cross-cohort comparison is possible until cohort 2).

## What it serves

CO § Layer 5 (Learning) defines the observation targets and confidence thresholds as the mechanism by which the assessment system improves across cohorts. The five observation targets are the input; the confidence thresholds are the quality gate; the knowledge curation cycle is the process. Together they implement the spec's vision of the assessment pipeline as a learning system, not a static grading tool.

CO § 8 Principles, Principle 7 (Knowledge Compounds) is the foundational principle. In COC, knowledge compounds through the /codify cycle — each session's learning is extracted into rules, skills, and agents that improve the next session. In COE, knowledge compounds through the semester-end review cycle — each cohort's observations are extracted into rubric updates, anti-gaming mitigations, and scoring agent refinements that improve the next cohort. The mechanism is isomorphic: observation → confidence gate → formalization → pruning → improved starting state. The difference is timescale: COC compounds per-session (hours); COE compounds per-semester (months). The timescale matters: a COC session can be redone cheaply, but a semester of student grades cannot.

The learning-outcomes-mapper agent provides the program-level view: "Identify coverage gaps where program-level outcomes are not addressed by any course... Ensure progression so that outcomes build in complexity across a program (introduce, develop, master)." Observation targets feed this mapping. When rubric dimension difficulty data shows that students consistently struggle with a specific competency despite it being taught at the "develop" level, the observation system surfaces this as a gap: perhaps the competency needs an "introduce" stage in a prerequisite course, or the rubric descriptors for that dimension need revision. Without the observation data, the coverage gap is invisible — the curriculum map says the competency is covered, but the scoring data says students are not developing it.

## Evidence walkthrough

- **COE spec § Observation Targets** (POSITIVE) — The spec defines exactly five observables in a table with what each reveals and how each is captured. This is the normative source. The five observables are not suggestions — they are the spec's definition of what the assessment's learning system must track. The capture methods (deliberation log analysis, score distribution per dimension, anomaly detection logs, instructor time tracking, cross-cohort calibration data) name five different data sources, which this atom takes to mean multi-source instrumentation, not a single database.

- **COE spec § Confidence Thresholds** (POSITIVE) — The spec defines three artifact types with graduated thresholds: 0.6/2/instructor for anti-gaming, 0.7/3/instructor for rubric calibration, 0.8/5/instructor+peer for scoring agent refinement. The spec gives no reasons; this atom's reading is a risk-benefit one: anti-gaming intelligence is time-sensitive (delay helps attackers), so the bar is lowest; scoring agent changes affect every student's grade, so the bar is highest. The "minimum observations" column mixes units — 2 confirmed attempts (events within or across cohorts) vs 3 cohorts vs 5 cohorts — reflecting that different artifact types accumulate evidence at different granularities.

- **COE spec § Knowledge Curation** (POSITIVE) — The spec assigns curator roles by COE Spectrum level (instructor for Level 1-2, committee for Level 3-4), sets review frequency (end of each semester), and defines the pruning criterion: "Remove patterns based on single-cohort data after second cohort fails to confirm." The pruning criterion is the anti-overcorrection mechanism. It prevents the observation system from treating every cohort-specific anomaly as a permanent truth — the same discipline SC-P-016 teaches at the session level (detect overcorrection) applied at the semester level.

- **learning-outcomes-mapper agent** (POSITIVE) — The agent's responsibility to "Identify coverage gaps where program-level outcomes are not addressed by any course" and "Ensure progression so that outcomes build in complexity across a program (introduce, develop, master)" connects the observation targets to program-level curriculum improvement. Rubric dimension difficulty data is the primary input: when students consistently score poorly on a dimension despite it being at the "develop" stage in the curriculum map, the observation system surfaces a gap that the outcomes mapper can act on. This is the program-level compounding mechanism — observation data from one course improves the progression design across the entire program.

## How to drill it

Give the practitioner a scenario: an instructor has just completed their second cohort of teaching an AI-augmented research methods course (60 students per cohort, Spectrum Level 2 — partial freedom). They have observation data from both cohorts. The practitioner must:

1. **Define the 5 observation targets with capture methods specific to this course** — for each of the five observables, specify: what data source captures it, what format the data is in, and who is responsible for collecting it. The capture methods must be operationally concrete ("run a distribution analysis on the AI scoring output per rubric dimension" not "track rubric difficulty").
2. **Analyze mock data from both cohorts** — given a summary of observations from cohort 1 and cohort 2, determine which patterns repeated across both cohorts (candidates for formalization) and which appeared in only one cohort (candidates for pruning).
3. **Apply confidence thresholds to decide which observations to formalize** — for each repeated pattern, determine which artifact type it maps to (rubric update, anti-gaming mitigation, or scoring agent refinement), check whether the confidence threshold and minimum observation requirements are met, and state whether formalization is warranted.
4. **Identify which single-cohort patterns to prune** — for each pattern that appeared in only one cohort, apply the pruning criterion and state the disposition. Explain why premature formalization of a single-cohort pattern is overcorrection.
5. **Design the semester-end review agenda** — specify who attends (instructor only for Level 2), what evidence is presented, what decisions are made, and what approval gates exist for each formalization.

Score: 1 point per observation target correctly defined with concrete capture method (5 total). 2 points for correctly identifying which patterns to formalize vs prune from the mock data. 2 points for correctly applying confidence thresholds including the unit distinction (attempts vs cohorts). 1 point for the semester-end review agenda with explicit approval gates. Minus 2 for formalizing a pattern before the minimum for its artifact type is met. Minus 2 for treating all five observation targets as one data source.

## Common failure mode

The practitioner treats the five observation targets as a single database or dashboard. They design one observation table with five columns and say "we track all five." This misses the architectural reality: student decision patterns live in the deliberation logs (text analysis), rubric dimension difficulty lives in the scoring output (numerical distributions), anti-gaming triggers live in the Anomaly Flagger's detection logs (event streams), assessment time per student lives in the instructor's operational records (manual tracking or time-logging tools), and calibration drift lives in the cross-cohort comparison of calibration anchors (historical analysis). Five data sources, five capture methods, five responsible parties. Collapsing them into one table means at least three data sources are never actually instrumented.

A second failure mode: the practitioner formalizes every observation from cohort 1 without waiting for cohort 2 confirmation. They see that communication clarity was the hardest dimension in cohort 1 and immediately revise the rubric. But cohort 1's difficulty pattern might reflect that particular cohort's composition (many non-native English speakers, a cohort that happened to be weak on written communication, or an assignment variant that was unusually ambiguous on that dimension). The pruning criterion exists precisely for this case: "Remove patterns based on single-cohort data after second cohort fails to confirm." Premature formalization is overcorrection — the same failure mode SC-P-016 teaches at the session level. The confidence threshold for rubric calibration updates (0.7, minimum 3 cohorts) is the structural guard against this.

A third failure mode: the practitioner confuses the minimum observation units. Anti-gaming mitigations require "2 confirmed attempts" — this atom reads that as 2 instances of the same attack vector, which can occur within a single cohort. Rubric calibration updates require "3 cohorts" — this means the pattern must appear across 3 separate offerings of the course. Scoring agent refinements require "5 cohorts." The practitioner who applies "3 cohorts" uniformly to all artifact types either delays anti-gaming responses by 2 unnecessary cohorts or rushes scoring agent changes by 2 missing cohorts. The thresholds differ by artifact type, so read each row of the table separately.

## Related atoms

- SC-P-041 (four-phase instructor assessment workflow) — the workflow that produces four of the five observation data sources: deliberation log analysis (from Phase 2-3 outputs), score distribution per dimension (from Phase 2 outputs), anomaly detection logs (from Phase 2 flagging), and instructor time tracking (from the instructor's review effort in Phase 3). The assessment workflow is the data generator; this atom teaches how to design the system that converts that data into institutional knowledge.
- SC-P-045 (anti-gaming mitigations) — one of the five observation targets. Anti-gaming triggers are observations about which attack vectors students attempt. This atom teaches how to observe and formalize anti-gaming intelligence; SC-P-045 teaches how to design the mitigations themselves.
- SC-A-001 (codify with explicit NOT-codified) — the codify discipline applied to educational observations. The NOT-codify decision at the end of a session is the small-scale version of the semester-end pruning criterion. Both require the practitioner to explicitly state what they are discarding and why.
- SC-P-016 (detect overcorrection) — premature formalization of single-cohort patterns IS overcorrection. A rubric dimension revised after one cohort, then reversed after a different cohort shows the opposite pattern, is the educational equivalent of the session-level overcorrection SC-P-016 teaches practitioners to detect.
- SC-P-007 (session completion state) — observation targets define what "complete" means for a semester. A semester is not complete until all five observation targets have been captured, the semester-end review has been conducted, and formalization/pruning decisions have been documented. Without defined observation targets, "semester complete" is just "grades released."
- SC-B-017 (verification gradient) — confidence thresholds map to verification gradient zones. A 0.6 threshold (anti-gaming) is a lower verification bar than a 0.8 threshold (scoring agent refinement) — the gradient reflects the risk-benefit calculus of each formalization decision.
