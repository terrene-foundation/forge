---
drill_id: DR-SC-P-042-FULL
source_atom: SC-P-042
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Configure Approval Gates with Evidence Requirements

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Dr. Lim coordinates assessment across three undergraduate courses at a mid-sized university: BUS1010 Introduction to Business (80 students), ACC2020 Financial Accounting (70 students), and MKT2030 Marketing Analytics (50 students). Each course uses a different AI-assisted assignment: BUS1010 has students analyse a startup case with an AI agent, ACC2020 has students prepare financial statements with AI-assisted error detection, and MKT2030 has students design a marketing campaign with AI-assisted consumer research.

This is the first semester the university is using AI-assisted grading. Dr. Lim has 3 course instructors (one per course), 2 teaching assistants, and access to the university's AI scoring platform. The 200 students submit their deliberation logs and final outputs at the end of Week 10. Dr. Lim must grade all 200 students in 3 weeks (Weeks 11-13) before the university's grade submission deadline.

Dr. Lim's concern: "I have three different assignments with three different rubrics, and I've never done AI-assisted grading before. How do I know the AI is scoring correctly? How do I know my calibration is right? What if I get to final moderation and discover the AI systematically underscored one of the courses? I need checkpoints where I can catch problems before they cascade."

The practitioner must configure all three approval gates for the instructor assessment workflow across these 200 students.

## Task

1. **Configure Gate 1 (Calibration to Scoring).** Define the threshold, the evidence artifacts, and the failure response. Address: how many sample logs should be calibrated per course? Who does the calibration? What inter-rater agreement threshold is acceptable? What happens if one course fails calibration but the other two pass?

2. **Configure Gate 2 (AI Scoring to Review).** Define what "plausible score distribution" means across three courses with different difficulty levels. Specify the artifacts the team reviews at this gate. Define the failure response — what triggers a re-score vs what triggers a calibration revisit?

3. **Configure Gate 3 (Review to Moderation).** Define what "all flags adjudicated" means when flags come from three different courses. Specify the adjudication artifacts. Define the failure response — can moderation begin for courses that have cleared while one course still has unresolved flags?

4. **Design the escalation paths.** For each gate, specify who has override authority and under what conditions. Identify at least one gate that cannot be overridden.

5. **Calculate the time budget.** Estimate the time for each phase across 200 students and identify which phase is the bottleneck. Propose a mitigation for the bottleneck that does not compromise gate integrity.

## Model Answer

**1. Gate 1 — Calibration to Scoring**

**Threshold**: Inter-rater agreement (weighted Cohen's kappa) > 0.7 per course, calculated over all ratings of that course (10 logs x N dimensions). The 0.7 comes from the COE spec's Gate 1 criterion, which names no statistic; choosing kappa is this drill's decision. Kappa corrects for agreement by chance, which percent agreement does not, and the weighted form fits because the levels have an order. With 10 logs the number is only a rough estimate, so the raters also look at each dimension. Each course is calibrated independently because the rubrics differ.

**Calibration protocol**:

- Sample 10 student logs per course (30 total), chosen to cover weak, middle, and strong work. Nobody has graded the logs yet, so use a rough sign: the student's marks from earlier assignments, or the length of the log and the number of questions. Submission time says little about quality.
- Each sample log is scored independently by the course instructor and one TA. With 2 TAs for 3 courses, one TA scores two courses (20 logs). Dr. Lim scores 3 logs per course (9 total) as a cross-course calibration anchor.
- Calibration uses the full rubric: each rater scores every dimension, not just an overall mark. Agreement is checked per dimension, not just overall. For a single dimension with 10 logs, kappa is too imprecise, so count instead: at least 7 of 10 pairs are identical and none differs by more than one level. A course could have high overall agreement but poor agreement on one dimension, which would produce unreliable AI scores on that dimension.

**Evidence artifacts at Gate 1**:

- Per-course calibration matrix: 10 logs x N dimensions, with both raters' scores, the kappa of the course, and the count of identical pairs per dimension
- Cross-course calibration summary: Dr. Lim's 9 anchor scores compared to course instructors' scores, identifying any systematic offset between courses
- Calibration anchor document: for each rubric dimension, 3 exemplar logs (low / mid / high) with annotated scoring rationale — these anchors become the AI scoring model's reference points

**Failure response**:

- If kappa for the course is 0.7 or lower, or one dimension misses its count: the two raters discuss that dimension, write clearer anchor notes, and score 5 NEW logs on that dimension. A second score on logs that they have just discussed is not independent. If it still fails, humans score this dimension for the whole course. The published rubric does not change after students have submitted; Dr. Lim rewrites the unclear descriptor for the next semester.
- If one course fails calibration but the others pass: scoring begins for the passing courses while the failing course re-calibrates. Scoring does NOT begin for the failing course. This prevents a cascade where a poorly calibrated course consumes review time in Phase 3 that should have been caught in Phase 1.
- Failure response that is BLOCKED: lowering the threshold to 0.6 "because we're running out of time." The threshold protects scoring validity; the time budget absorbs calibration delays.

**Time estimate**: 2 days. Day 1: independent scoring (10 logs x ~20 min = ~3.3 hours per instructor and for one TA; ~6.7 hours for the TA with two courses; 9 logs = 3 hours for Dr. Lim; together about 23 hours). Day 2: agreement calculation, discussion of disagreements, anchor document assembly.

---

**2. Gate 2 — AI Scoring to Review**

**Threshold**: Score distribution per course must satisfy three plausibility checks:

- **Range check**: at most 25% of scores lie in the lowest two or the highest two points of the 10-point scale. More than that can be real, but someone must read a few of these logs. Do not use a limit such as "80% of scores within 2 standard deviations": at least 75% of the scores of ANY distribution lie there, and usually about 95%, so the check almost never fails.
- **Shape check**: no more than 40% of scores in a single bin (on a 10-point scale). A spike at any score can mean that the AI is defaulting to a particular score rather than discriminating. In a normal class with a standard deviation of 1.5 points, the middle bin already has about 26%, so a limit such as 15% would stop every course.
- **Flags**: every student whose score deviates more than 2 SD from the course mean (about 5%), whose total is just below a grade boundary, or whose score has no usable evidence quote is flagged for mandatory human review in Phase 3. The flag list must include the AI's scoring rationale for each flagged student.

**Evidence artifacts at Gate 2**:

- Per-course score histogram with mean, SD, skew, and kurtosis
- Outlier list with AI-generated scoring rationale for each flagged student (this becomes the input for Phase 3 review)
- Cross-course comparison: are the three courses' distributions consistent with their known difficulty levels? If BUS1010 (introductory) has a lower mean than MKT2030 (analytics), the offset must be explained by rubric difficulty, not scoring error.
- Dimension-level distributions: per-course, per-dimension histograms. A dimension with zero variance (all students scored the same) signals that the AI cannot discriminate on that dimension — a calibration problem from Phase 1 that escaped Gate 1.

**Failure response**:

- Range or shape check failure: return to Phase 1 calibration for the affected course. Re-calibrate with additional anchor logs that specifically target the failing dimension or score range. This is a Gate 1 re-entry, not a Gate 2 fix.
- More than 25% of the cohort is flagged: investigate whether the AI scoring model is systematically misapplying one or more rubric dimensions. If a systematic error is found, re-run scoring with corrected calibration — do not proceed to review with known systematic errors.
- One course fails, others pass: review begins for passing courses. Failing course returns to calibration.

**Time estimate**: 0.5 days. AI scoring is automated (~5 min per student = ~17 hours compute time, parallelizable). The 0.5 days is for the team to review the distribution artifacts and make the gate decision.

---

**3. Gate 3 — Review to Moderation**

**Threshold**: Every flagged case has a human-written resolution note in the flag register. "Resolution" means one of three dispositions:

- **Score confirmed**: reviewer examined the AI's scoring rationale, agrees with the score, and documents why the flag was a false positive (e.g., "outlier is legitimate — student submitted minimal deliberation log, score of 3/10 is appropriate").
- **Score adjusted**: reviewer disagrees with the AI's score, provides the adjusted score with rationale citing specific rubric descriptors, and documents the delta (e.g., "AI scored 4/10 on redirection effectiveness; adjusted to 7/10 because the student's single redirection on page 3 of the log fundamentally changed the analytical direction, meeting the 'substantive change' criterion at Merit level").
- **Escalated to Dr. Lim**: reviewer cannot resolve the flag — either the rubric descriptors are ambiguous for this case or the student's work falls between two performance levels. Dr. Lim adjudicates.

No flagged case may have status "unreviewed" or "in progress" when Gate 3 is evaluated. A flag with status "escalated to Dr. Lim" counts as resolved if Dr. Lim has adjudicated it; it does NOT count as resolved if it is merely escalated but unadjudicated.

**Evidence artifacts at Gate 3**:

- Complete flag register: every flag with student ID (anonymized), course, dimension, AI score, reviewer identity, resolution disposition, resolution rationale
- Flag category breakdown: how many confirmed, how many adjusted, how many escalated — per course and per dimension. A dimension with >30% adjustment rate signals the calibration anchors for that dimension were insufficient.
- Adjustment magnitude summary: average score delta for adjusted cases, per course. Large average deltas (>2 points on a 10-point scale) signal systematic AI miscalibration rather than per-student outliers.

**Failure response**:

- Unresolved flags remain: moderation does not begin. The review team has a 24-hour extension to resolve remaining flags. If flags remain after the extension, Dr. Lim sets the order (flags that can change a grade come first), moves reviewers from a finished course to the open one, and uses the time buffer. A person reads every flagged case. A disposition "default to AI score" is not allowed: it is "proceed anyway" under another name.
- Can moderation begin for cleared courses? Yes, if the cleared course has zero unresolved flags. Each course clears Gate 3 independently. This allows parallel processing: MKT2030 (50 students, so probably the fewest flags) may clear before ACC2020 (70 students, accounting tasks may produce more edge cases).

**Time estimate**: 5-7 days. This is the bottleneck phase: it takes the longest time on the calendar, and it grows with the number of students. Calibration needs even more hours in this first semester (~23), but it depends on the number of courses, not of students. Assume 15% of 200 students are flagged (30 students). Each flagged case requires ~30 min of human review (read the deliberation log, compare to AI scoring rationale, apply rubric, write resolution note). That is 15 hours of review work distributed across 3 instructors and 2 TAs. Non-flagged students get a 10% random-sample spot check (~17 students, ~15 min each = ~4.25 hours). Total human review: ~19 hours, or about 4 hours for each of 5 people. The instructors and TAs still teach: the calibration day is blocked for them, but for review this plan assumes about one free hour per person per day. That gives 4 working days plus buffer. If people can work on it full time, review takes one day.

---

**4. Escalation Paths**

| Gate   | Override Authority | Conditions for Override                                                                                                                                                                                                                                                                                                                                                      | Overridable?         |
| ------ | ------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------- |
| Gate 1 | Dr. Lim            | Only if re-calibration has been attempted once, kappa is between 0.65 and 0.70 (marginal miss), and no pair of scores differs by more than one level. Override requires written rationale documenting which dimension is marginal and why the risk is acceptable. Override is logged in the calibration matrix.                                                              | Yes, with conditions |
| Gate 2 | Dr. Lim            | Only if the distribution anomaly has a documented explanation (e.g., "BUS1010 has a bimodal distribution because the cohort includes 20 exchange students with different academic backgrounds — this is expected, not a scoring error"). Override requires the explanation to be verifiable against enrollment data.                                                         | Yes, with conditions |
| Gate 3 | No one             | Gate 3 is non-overridable. Every flag must be resolved before moderation begins. Rationale: moderation is the last phase before grade submission. Unresolved flags that reach moderation become grade errors that can only be corrected through formal grade appeals — a process that is slower, more expensive, and more adversarial than resolving the flag during review. | No                   |

**Why Gate 3 is non-overridable**: Gates 1 and 2 have recovery paths that do not directly affect individual students (re-calibrate, re-score). Gate 3 flags affect specific students' grades. An unresolved flag that passes to moderation means a student's grade was set without the human review the workflow promises. This is a fairness violation that no time pressure justifies.

---

**5. Time Budget**

| Phase                 | Duration                             | Work                                                                            | Bottleneck Risk                                               |
| --------------------- | ------------------------------------ | ------------------------------------------------------------------------------- | ------------------------------------------------------------- |
| Phase 1: Calibration  | 2 days (Week 11 Mon-Tue)             | 30 sample logs scored by 2 raters each; agreement calculated; anchors assembled | Low — bounded by sample size (30 logs), not cohort size (200) |
| Gate 1 decision       | 0.5 days (Week 11 Wed AM)            | Team reviews calibration matrices; pass/fail per course                         | Low                                                           |
| Phase 2: AI Scoring   | 0.5 days (Week 11 Wed PM)            | AI scores 200 students; distribution artifacts generated                        | Low — compute-bound, not human-bound                          |
| Gate 2 decision       | 0.5 days (Week 11 Thu AM)            | Team reviews distributions; pass/fail per course                                | Low                                                           |
| Phase 3: Human Review | 5-7 days (Week 11 Thu - Week 12 Wed) | 30 flagged cases reviewed + 17 spot checks                                      | **HIGH — this is the bottleneck**                             |
| Gate 3 decision       | 0.5 days (Week 12 Thu AM)            | Flag register reviewed; pass/fail per course                                    | Low                                                           |
| Phase 4: Moderation   | 2 days (Week 12 Thu - Week 13 Mon)   | Grade distributions reviewed; cross-course moderation; final grades             | Medium — depends on how many adjustments Gate 3 produced      |
| **Total**             | **11-13 days**                       | Fits within the 3-week window (15 working days) with 2-4 days buffer            |                                                               |

**Bottleneck mitigation**: Phase 3 review is the bottleneck because it requires human judgment on every flagged case. Mitigation: begin review on the first course to clear Gate 2 (likely MKT2030, the smallest cohort) while Gate 2 is still being evaluated for the other two courses. This parallelizes Phases 2-3 across courses without compromising gate integrity — each course still clears each gate independently. The 2-4 day buffer absorbs one re-calibration cycle if a course fails Gate 1 or Gate 2.

## Scoring

| Criterion                                                                                                                                                                                                                             | Points  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Gate 1 configured with quantitative threshold (0.7 with a named statistic, such as weighted kappa), named evidence artifacts (calibration matrix, anchor document), and specific failure response (re-calibrate, not lower threshold) | 2       |
| Gate 2 configured with plausibility checks (range, shape, flags), named evidence artifacts (histograms, outlier list, dimension distributions), and specific failure response (return to calibration, not proceed)                    | 2       |
| Gate 3 configured with explicit resolution dispositions (confirmed / adjusted / escalated), named evidence artifacts (flag register, category breakdown), and specific failure response (block moderation)                            | 2       |
| Escalation paths distinguish overridable (Gates 1-2 with conditions) from non-overridable (Gate 3) with stated rationale                                                                                                              | 2       |
| Time budget identifies Phase 3 human review as bottleneck (or Phase 1, if the answer shows this with its own hours) and proposes mitigation that does not bypass gates                                                                | 2       |
| Penalty: any gate whose failure response is "lower the threshold" or "proceed anyway"                                                                                                                                                 | -2 each |
| **Total (before penalties)**                                                                                                                                                                                                          | **10**  |

## Extensions

- **Variant A (scale challenge — 1000 students across 8 courses).** The same 3-week window now covers 5x the students. Which phases scale linearly (AI scoring), which scale with the number of courses and not of students (calibration — 8 rubrics instead of 3), and which become the new bottleneck (Phase 3 review — 5x more flags with the same review team)? Redesign the time budget and propose structural changes (e.g., tiered review where TAs handle "score confirmed" dispositions and instructors handle "score adjusted" and "escalated" dispositions). Verify that the structural changes do not weaken Gate 3's non-overridable status.

- **Variant B (cross-semester calibration drift).** Dr. Lim runs the same three courses next semester. The calibration anchors from Semester 1 exist. Can they be reused? What Gate 1 evidence is needed to confirm that Semester 1 anchors are still valid for Semester 2 (different students, possibly different AI model version, possibly updated rubric)? Design a "calibration inheritance" protocol that saves time when anchors are stable and forces re-calibration when they have drifted. Reference COE § Layer 5 confidence thresholds: "Rubric calibration update requires 0.7 confidence and 3 cohorts."

- **Variant C (the gate that should have been a check).** A colleague proposes adding a "Gate 0" before calibration: "Are all 200 student submissions received and complete?" This is a check, not a gate — it does not require human judgment, just a count. The practitioner must explain why this should be an automated check that feeds evidence to Gate 1 (the completeness report is one of Gate 1's inputs) rather than a separate gate that blocks calibration. Reference the distinction from SC-P-023: gates require human judgment; checks are automated verifications.
