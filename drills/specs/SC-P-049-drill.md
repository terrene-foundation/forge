---
drill_id: DR-SC-P-049
source_atom: SC-P-049
name: "Define observation targets for educational knowledge growth — drill"
craft_area: attend-what
practice_modality: drill
difficulty: advanced
time_box_minutes: 45
---

## How to drill it

An instructor has just completed their second cohort of an AI-augmented research methods course (60 students per cohort, Spectrum Level 2 — partial freedom). Students designed their own agents (Layer 1) and knowledge bases (Layer 2) within instructor-defined guardrails (Layer 3) and workflow (Layer 4). The instructor has observation data from both cohorts: scoring outputs, anomaly detection logs, timing records, and calibration anchors from each semester. The practitioner must design the observation system and apply it to the two-cohort dataset. Steps:

1. **Define the 5 observation targets with course-specific capture methods** — for each of the five COE observables (student decision patterns, rubric dimension difficulty, anti-gaming triggers, assessment time per student, calibration drift), specify the data source, data format, and responsible party. Capture methods must be operationally concrete, not restatements of the observable name.

2. **Analyze mock cross-cohort data** — given these observations: (a) rubric dimension "source evaluation" was weakest in both cohorts (mean 2.1/5 cohort 1, 2.3/5 cohort 2), (b) in cohort 2, two separate groups (3 students and 2 students) shared their agent designs through online documents before the assessment, which the brief forbids (both incidents confirmed after a flag), (c) cohort 1 had an unusually high rate of timing flags (8%) that dropped to 2% in cohort 2 after threshold recalibration, (d) calibration anchor agreement between the two semesters' raters diverged on "methodology justification" (0.82 in cohort 1, 0.61 in cohort 2), (e) average instructor review time per student dropped from 18 minutes (cohort 1) to 11 minutes (cohort 2). Determine which patterns are candidates for formalization and which for pruning.

3. **Apply confidence thresholds** — for each formalization candidate, identify the artifact type (rubric calibration update, new anti-gaming mitigation, or scoring agent refinement), check whether the confidence threshold and minimum observation requirement are met, and state the disposition. Pay attention to the unit distinction: "2 confirmed attempts" vs "3 cohorts" vs "5 cohorts."

4. **Identify patterns to prune** — for each observation that appeared in only one cohort or that fails the confirmation gate, apply the pruning criterion and explain why formalization would be premature.

5. **Design the semester-end review agenda** — specify who attends (instructor for Level 2), what evidence is presented for each of the 5 observation targets, what decisions are made, and what approval gates apply to each proposed formalization.

Score: 1 point per observation target with concrete capture method (5 total). 2 points for correctly classifying each of the 5 mock observations as formalize vs prune with correct reasoning. 2 points for correctly applying confidence thresholds with unit-aware reasoning (attempts vs cohorts). 1 point for semester-end review agenda with explicit approval gates per artifact type. Minus 2 for formalizing a pattern before the minimum for its artifact type is met. Minus 2 for treating all 5 observation targets as a single data source. Minus 2 for applying a uniform threshold across all artifact types.
