---
drill_id: DR-SC-P-049-FULL
source_atom: SC-P-049
difficulty: advanced
time_box_minutes: 45
modality: drill
application: [COE]
---

# Define Observation Targets for Educational Knowledge Growth

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Dr. Tanaka teaches RM3040 AI-Augmented Research Methods (undergraduate, 60 students per cohort, Semester 1 and Semester 2). The course uses COE Spectrum Level 2 (partial freedom) — Dr. Tanaka defines the guardrails (Layer 3) and workflow (Layer 4), and students design their own agents (Layer 1) and knowledge bases (Layer 2). The final assessment (worth 40%) requires students to conduct a literature-based analysis of a research question in their sub-discipline (social science, business, or STEM — ~20 students per group) over 3 weeks, using AI agents they configured themselves.

The rubric has 5 dimensions:

| Dimension                 | Weight | What It Measures                                                               |
| ------------------------- | ------ | ------------------------------------------------------------------------------ |
| Source evaluation         | 25%    | Did the student critically assess source quality, relevance, and recency?      |
| Methodology justification | 20%    | Did the student justify their analytical approach against alternatives?        |
| Argument construction     | 25%    | Did the student build a coherent, evidence-supported argument?                 |
| Agent design rationale    | 15%    | Did the student's agent configuration serve the research question effectively? |
| Reflexive commentary      | 15%    | Did the student reflect on how their AI interaction shaped their conclusions?  |

Dr. Tanaka has completed 2 cohorts. The observation data from both cohorts is available. The practitioner must design the observation system, analyze the cross-cohort data, apply confidence thresholds, and design the semester-end review process.

**Mock observation data from both cohorts:**

(a) Source evaluation was the weakest dimension in both cohorts — mean score 2.1/5 in cohort 1, 2.3/5 in cohort 2. All other dimensions averaged 3.2-3.8.

(b) In cohort 2, anomaly detection logs flagged two groups of students (one of 3, one of 2) with identical agent designs inside each group (same agent names, same routing rules, same knowledge hierarchy) despite different research questions. The investigation confirmed two separate incidents: each group had shared its Level 2 configuration in an online document before the assessment started. The assignment brief forbids this.

(c) Cohort 1 had an 8% timing flag rate (5 of 60 students flagged for completing the 3-week assessment in under 4 days; the review found genuine work in all 5 logs). After threshold recalibration based on cohort 1 baselines, cohort 2's timing flag rate dropped to 2% (1 of 60 students).

(d) Calibration anchor agreement on "methodology justification" diverged: inter-rater agreement was 0.82 in cohort 1 but dropped to 0.61 in cohort 2. Dr. Tanaka used a new TA as second rater for cohort 2.

(e) Average instructor review time per student dropped from 18 minutes in cohort 1 to 11 minutes in cohort 2. Dr. Tanaka attributes this to familiarity with the scoring agent's output format and fewer flagged cases requiring deep review.

**Thresholds from the COE spec:**

| Artifact type              | Confidence | Minimum observations | Approval          |
| -------------------------- | ---------- | -------------------- | ----------------- |
| Rubric calibration update  | 0.7        | 3 cohorts            | Instructor        |
| New anti-gaming mitigation | 0.6        | 2 confirmed attempts | Instructor        |
| Scoring agent refinement   | 0.8        | 5 cohorts            | Instructor + peer |

The spec does not say how to calculate confidence. Dr. Tanaka's team uses this rule: confidence = confirmed cases / examined cases. For a rubric pattern, a case is one cohort. For gaming, a case is one investigated incident (one group that shared, not one student).

## Task

1. **Define the 5 observation targets with course-specific capture methods.** For each observable, specify: data source, data format, responsible party.

2. **Analyze the mock cross-cohort data.** For each of the 5 observations (a-e), determine whether the pattern is a candidate for formalization or pruning.

3. **Apply confidence thresholds.** For each formalization candidate, identify the artifact type, check the threshold and minimum observations, and state the disposition.

4. **Identify patterns to prune.** For each single-cohort or unconfirmed pattern, apply the pruning criterion and explain why formalization would be premature.

5. **Design the semester-end review agenda.** Specify attendees, evidence presented, decisions to be made, and approval gates.

## Model Answer

### Step 1 — Define the 5 Observation Targets

| Observable                  | Data Source                                                                                                    | Data Format                                                                                           | Responsible Party                                                                      |
| --------------------------- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| Student decision patterns   | Deliberation logs from all 60 students, analyzed by the Pattern Detector agent                                 | Per-student summary: list of correction types (redirect, abandon, refine, accept), reasoning path map | Dr. Tanaka reviews agent-produced summaries                                            |
| Rubric dimension difficulty | AI scoring output from the Rubric Scorer agent — the dimension-level score matrix produced in Phase 2          | Distribution per dimension: mean, median, standard deviation, histogram of scores per rubric level    | Automated from scoring pipeline output                                                 |
| Anti-gaming triggers        | Anomaly Flagger agent detection logs — every flag event with flag type, threshold that triggered, and evidence | Event log: timestamp, flag type (timing/similarity/anomaly), student ID, threshold value, disposition | Anomaly Flagger agent (automated capture); Dr. Tanaka reviews dispositions             |
| Assessment time per student | Dr. Tanaka's review time log — manual or time-tracking tool recording minutes spent per student in Phase 3     | Per-student record: review start time, review end time, flag count, disposition count                 | Dr. Tanaka (manual tracking with timer)                                                |
| Calibration drift           | Cross-cohort comparison of calibration anchor agreement scores — Phase 1 inter-rater agreement per dimension   | Per-dimension agreement score per cohort: dimension name, cohort ID, agreement value, rater pair      | Dr. Tanaka computes at semester end by comparing cohort 1 and cohort 2 Phase 1 records |

**Why these are five separate data sources, not one:** Student decision patterns come from the deliberation logs (text data, analyzed by Pattern Detector). Rubric dimension difficulty comes from the scoring pipeline (numerical data, produced by Rubric Scorer). Anti-gaming triggers come from the Anomaly Flagger's event stream (event data, produced in real-time during submission processing). Assessment time comes from the instructor's own operational records (manual data, captured during Phase 3 review). Calibration drift comes from comparing Phase 1 records across semesters (historical data, computed retrospectively). No single system produces all five. Instrumenting only the scoring pipeline and claiming "observation targets are tracked" leaves three data sources uncaptured.

---

### Step 2 — Analyze Mock Cross-Cohort Data

**(a) Source evaluation weakness — FORMALIZATION CANDIDATE**

Source evaluation was weakest in both cohorts (2.1/5 and 2.3/5) while all other dimensions averaged 3.2-3.8. The pattern repeated across two cohorts with two different student populations. This is not a cohort-specific anomaly — it is a structural signal about either the rubric dimension's descriptors (too strict), the students' preparation (insufficient training in source evaluation before the assessment), or the assessment design (the task does not give students enough opportunity to demonstrate source evaluation). The observation maps to the "rubric dimension difficulty" target. Disposition: candidate for rubric calibration investigation, though formalization requires 3 cohorts — so the observation is logged as "2/3 cohorts confirmed, monitor in cohort 3." The threshold stops a change of the rubric, not of the teaching: Dr. Tanaka can add practice in source evaluation for cohort 3 now, and notes this, because it can change the result.

**(b) Shared constraint designs — FORMALIZATION CANDIDATE**

Two separate groups in cohort 2 shared Level 2 configurations through online documents. This gaming vector appears when students design their own agents (Level 2 and higher); at Level 1 the instructor defines all configurations so sharing is moot. The Anomaly Flagger correctly identified the similarity in the agent designs. The observation maps to the "anti-gaming triggers" target. The confidence threshold for new anti-gaming mitigations is 0.6 with minimum 2 confirmed attempts. Both investigated incidents were confirmed: confidence 2/2 = 1.0, and 2 confirmed attempts meet the minimum. (Five students took part, but that is not five attempts: students who share one document are one incident.) Disposition: meets threshold — formalize a new mitigation (require students to submit their Level 2 configuration as a separate deliverable before the assessment begins, enabling pre-submission similarity screening).

**(c) Timing flag rate drop — PRUNE (RESOLVED)**

Cohort 1's 8% timing flag rate was a threshold calibration issue, not a genuine gaming signal. Recalibrating the threshold using cohort 1's baselines reduced cohort 2's flag rate to 2% — within the acceptable range for human review feasibility. The observation maps to the "assessment time per student" target indirectly (timing flags affect instructor review load) and to the "anti-gaming triggers" target directly. But there is nothing to formalize — the recalibration already resolved the issue. Disposition: prune as "resolved in cohort 2 recalibration." Document the baseline-derived threshold in the course's anti-gaming configuration for future cohorts. This is an example of an observation that produced action (recalibration) but should not produce a permanent artifact (the recalibration is already the permanent change).

**(d) Calibration anchor divergence on methodology justification — INVESTIGATE, DO NOT FORMALIZE**

Inter-rater agreement on methodology justification dropped from 0.82 (cohort 1) to 0.61 (cohort 2). But Dr. Tanaka used a different second rater for cohort 2 (a new TA). The divergence may reflect: (i) the new TA's unfamiliarity with calibration, (ii) ambiguity in the methodology justification rubric descriptors that cohort 1's experienced TA could resolve through tacit knowledge but cohort 2's new TA could not, or (iii) a genuine shift in student performance that made scoring harder. The observation maps to the "calibration drift" target. Disposition: investigate but do NOT formalize. The confound (new rater) makes it impossible to attribute the drift to the rubric or to the students. The correct action is to (1) recalibrate with the new TA using an expanded sample in cohort 3, (2) compare cohort 3's agreement on this dimension with both prior cohorts, and (3) if agreement remains below 0.7 with a trained TA, revise the methodology justification descriptors. Formalizing a rubric change now would be premature — the threshold (0.7, 3 cohorts) is not met, and the evidence is confounded.

**(e) Instructor review time reduction — LOG AS BASELINE, DO NOT FORMALIZE**

Average review time dropped from 18 to 11 minutes per student. This can be a positive operational signal — familiarity with the scoring agent output format and fewer flagged cases. It can also mean that the review has become superficial. Check it: compare how often Dr. Tanaka changed an AI score in cohort 1 and in cohort 2, and read a few cohort 2 logs again. The observation maps to the "assessment time per student" target. Disposition: log as baseline data for the scalability model. The time reduction does not require any artifact change. If review time stays low in cohort 3 and the check shows careful reviews, the observation supports a claim that the current workflow scales to larger class sizes. If review time increases in cohort 3, that would signal a problem (perhaps the scoring agent's quality degraded, or the new cohort has more edge cases). No formalization action — this is monitoring data.

---

### Step 3 — Apply Confidence Thresholds

| Observation | Artifact Type              | Threshold | Min. Observations    | Met? | Disposition                                                                                                                            |
| ----------- | -------------------------- | --------- | -------------------- | ---- | -------------------------------------------------------------------------------------------------------------------------------------- |
| (a)         | Rubric calibration update  | 0.7       | 3 cohorts            | No   | Confidence 2/2 = 1.0, but only 2 of 3 cohorts. Both conditions are needed. Monitor in cohort 3. Do not revise rubric yet.              |
| (b)         | New anti-gaming mitigation | 0.6       | 2 confirmed attempts | Yes  | 2 confirmed attempts in cohort 2, confidence 1.0. Formalize: add pre-submission configuration screening. Requires instructor approval. |
| (c)         | —                          | —         | —                    | N/A  | Already resolved by threshold recalibration. No new artifact needed.                                                                   |
| (d)         | Rubric calibration update  | 0.7       | 3 cohorts            | No   | 1 cohort of drift data, confounded by rater change. Investigate, do not formalize.                                                     |
| (e)         | —                          | —         | —                    | N/A  | Operational baseline data. No artifact change warranted.                                                                               |

**Critical unit distinction:** Observation (b) meets the anti-gaming threshold because the minimum is "2 confirmed attempts" — meaning 2 instances of the attack vector, not 2 cohorts. Two groups used the same vector independently in one cohort, which meets the minimum. The practitioner who applies "2 cohorts" to this observation would delay anti-gaming response by an entire semester unnecessarily. Conversely, observation (a) requires "3 cohorts" — meaning the pattern must persist across 3 separate offerings. Two cohorts of evidence for a rubric change is not sufficient, even though the pattern is clear, because the cost of a premature rubric change (affecting every student's grade in every future cohort) is higher than the cost of waiting one more semester to confirm.

---

### Step 4 — Patterns to Prune

**Observation (c) — timing flag rate:** Prune as "resolved by recalibration." The 8% false-positive rate in cohort 1 was a threshold-setting error, not a genuine gaming signal. Formalizing this as a "finding" would pollute the institutional knowledge base with a problem that was already fixed. Record the resolution ("threshold adjusted from X to Y based on cohort 1 population baseline") in the anti-gaming configuration, not as a new observation.

**No single-cohort patterns to prune in this dataset.** Every observation either repeated across both cohorts (a), appeared in one cohort but met the lower "confirmed attempts" threshold (b), was resolved operationally (c), or is under investigation with a known confound (d). The pruning criterion — "Remove patterns based on single-cohort data after second cohort fails to confirm" — does not fire here because no observation from cohort 1 was disconfirmed by cohort 2. In a real semester-end review, the instructor should explicitly ask: "What did we observe in cohort 1 that did NOT appear in cohort 2?" If the answer is "nothing," the pruning step is clean. If the answer includes specific patterns (e.g., "cohort 1 had 4 students who submitted extremely long logs — 15,000+ words — but cohort 2 had zero"), those patterns are pruned and annotated as "cohort 1 only, not confirmed, pruned at cohort 2 review."

---

### Step 5 — Semester-End Review Agenda

**Attendees:** Dr. Tanaka only (COE Spectrum Level 2 — instructor is curator for Levels 1-2). If any observation required escalation to Level 3-4 scope (affecting program-level assessment policy), the department assessment committee would be invited — but all observations in this dataset are course-level.

**Agenda:**

| Time | Item                                        | Evidence Presented                                                                                                                     | Decision Required                                                                                                                                                                                                   | Approval Gate                                                                                 |
| ---- | ------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| 0:00 | Review observation target completeness      | Checklist: were all 5 data sources captured this semester? Any gaps?                                                                   | Confirm all 5 targets were instrumented. Flag any missing data sources for cohort 3.                                                                                                                                | None (completeness check)                                                                     |
| 0:10 | Rubric dimension difficulty (observation a) | Score distribution per dimension, cohort 1 vs cohort 2 comparison, source evaluation histogram                                         | Log as "2/3 cohorts confirmed." Do NOT revise rubric. Monitor in cohort 3. If confirmed in cohort 3, begin revision with instructor approval.                                                                       | Deferred — 3-cohort threshold not met                                                         |
| 0:20 | Anti-gaming: shared configurations (obs. b) | Anomaly Flagger logs showing identical agent designs in two groups, investigation notes confirming two shared documents                | Formalize new mitigation: pre-submission configuration screening. Define the screening protocol.                                                                                                                    | Instructor approval (Dr. Tanaka) — threshold met (confidence 1.0 > 0.6, 2 confirmed attempts) |
| 0:30 | Timing threshold recalibration (obs. c)     | Cohort 1 flag rate (8%) vs cohort 2 flag rate (2%), threshold adjustment record                                                        | Confirm recalibration was effective. Document the baseline-derived threshold for cohort 3.                                                                                                                          | None (already resolved)                                                                       |
| 0:35 | Calibration drift investigation (obs. d)    | Per-dimension agreement scores, cohort 1 vs cohort 2, rater change record                                                              | Plan cohort 3 investigation: expanded calibration sample, TA training on methodology justification anchors. Do NOT revise rubric.                                                                                   | Deferred — confound unresolved                                                                |
| 0:40 | Scalability model update (obs. e)           | Review time per student, cohort 1 vs cohort 2, contributing factors                                                                    | Update scalability projection: at 11 minutes, 80 students need about 15 hours, less than the 18 hours for 60 students in cohort 1. Use this number only if the check of the AI-score changes shows careful reviews. | None (monitoring data)                                                                        |
| 0:45 | Pruning review                              | List of cohort 1 observations that did NOT recur in cohort 2. In this dataset: none identified. Explicitly confirm "nothing to prune." | Confirm pruning step was conducted even though no patterns required pruning this cycle.                                                                                                                             | None (process completeness)                                                                   |

**Review output:** A semester-end observation report documenting: (1) the disposition of each observation (formalize, defer, prune, resolve), (2) one new anti-gaming mitigation formalized with approval record, (3) two observations deferred to cohort 3 with explicit monitoring instructions, (4) the updated scalability baseline. This report becomes the starting document for cohort 3's assessment design — the input to the next cycle of Principle 7.

## Scoring

| Criterion                                                                                                                           | Points     |
| ----------------------------------------------------------------------------------------------------------------------------------- | ---------- |
| Each of the 5 observation targets defined with concrete, distinct capture method (not restating the observable)                     | 1 each (5) |
| Correctly classifying observations (a)-(e) as formalize/defer/prune/resolve with reasoning                                          | 2          |
| Correctly applying confidence thresholds — including the unit distinction (attempts vs cohorts)                                     | 2          |
| Semester-end review agenda with explicit approval gates per artifact type                                                           | 1          |
| Penalty: formalizing a pattern before its own minimum is met (e.g., revising the rubric for source evaluation after only 2 cohorts) | -2         |
| Penalty: treating all 5 observation targets as one data source or one table                                                         | -2         |
| Penalty: applying a uniform threshold (e.g., "3 cohorts" for everything) across all artifact types                                  | -2         |
| **Total (before penalties)**                                                                                                        | **10**     |

## Extensions

- **Variant A (program-level escalation — Level 3 assessment).** Dr. Tanaka's department introduces a Level 3 (full freedom) capstone course that shares three rubric dimensions with RM3040. The source evaluation difficulty pattern now appears in two courses across 4 cohorts total. The practitioner must: (a) determine whether the program-level pattern meets the rubric calibration threshold (0.7, 3 cohorts — does "3 cohorts across 2 courses" count?), (b) identify who the curator is for a program-level rubric change (department assessment committee, not Dr. Tanaka alone, because Level 3 scope triggers committee oversight), (c) explain how the observation flows upward from the course-level observation system to the program-level curriculum review. This variant tests whether the practitioner understands the curator-role escalation: Level 1-2 observations are curated by the instructor, Level 3-4 observations require committee curation, and cross-course observations always require committee curation because they affect program-level outcomes mapping.

- **Variant B (scoring agent refinement threshold).** After 5 cohorts, Dr. Tanaka's observation data shows that the Rubric Scorer agent consistently overscores reflexive commentary by 0.5-0.8 levels relative to human review across all 5 cohorts. The confidence threshold for scoring agent refinement (0.8, 5 cohorts, instructor + peer approval) is met. The practitioner must: (a) specify what "scoring agent refinement" means operationally (revise the scoring prompt, update calibration anchors for that dimension, adjust the agent's instruction to weight reflexive commentary differently), (b) design the peer approval process (which peer? what evidence do they review? what constitutes approval vs rejection?), (c) predict how the refinement will affect scoring distributions in cohort 6. This variant tests the highest-threshold artifact type — the one that requires the most evidence and the most approval because its blast radius is maximal.

- **Variant C (first cohort — no cross-cohort data).** A colleague is launching a new AI-augmented course and asks the practitioner to design the observation system before any data exists. The practitioner must: (a) define all 5 observation targets with capture methods that produce useful baseline data from a single cohort, (b) explain which observations cannot be formalized from one cohort (everything except anti-gaming mitigations with 2+ confirmed attempts), (c) design the cohort 1 semester-end review knowing that the pruning criterion cannot fire (there is no "second cohort fails to confirm" when there is only one cohort), and (d) specify what the cohort 1 report should contain so that the cohort 2 designer has the data needed to begin cross-cohort comparison. This variant tests whether the practitioner can operate the observation system at the cold-start boundary, where the system must capture data without being able to act on most of it.
