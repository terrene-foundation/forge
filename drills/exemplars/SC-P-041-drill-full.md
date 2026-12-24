---
drill_id: DR-SC-P-041-FULL
source_atom: SC-P-041
difficulty: intermediate
time_box_minutes: 45
modality: drill
application: [COE]
---

# Run the Four-Phase Instructor Assessment Workflow

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Lee teaches DS2060 Applied Data Science (undergraduate, 80 students, Semester 1). The final assignment (worth 35%) required students to build a customer churn prediction model for a fictional telecom company over 2 weeks. Students worked with an AI agent configured at COE Spectrum Level 1 (full constraint) — the instructor defined all five CO layers, and students defined only their prompts and decisions. The deliverable is the complete deliberation log from the student's AI-assisted modeling process.

The rubric has 6 dimensions:

| Dimension                 | Weight | What It Measures                                                                     |
| ------------------------- | ------ | ------------------------------------------------------------------------------------ |
| Problem framing           | 20%    | Did the student define the churn problem precisely before modeling?                  |
| Data handling             | 15%    | Did the student interrogate data quality, missing values, and feature relevance?     |
| Model selection rationale | 20%    | Did the student justify model choice against alternatives, not just accept the AI's? |
| Evaluation rigor          | 20%    | Did the student probe beyond accuracy — precision/recall trade-offs, business cost?  |
| Ethical consideration     | 10%    | Did the student flag fairness concerns (protected attributes, proxy variables)?      |
| Communication clarity     | 15%    | Did the student's reasoning flow logically in the deliberation log?                  |

Each dimension is scored from 1 to 5. Level 1 is developing, 3 is proficient, 5 is distinguished; 2 and 4 lie between them. The weighted total is out of 100 (weight x score / 5), so it is always a whole number. Grades are 5 points wide (for example, B+ is 70-74 and A- is 75-79). Students saw this rubric before they started.

Professor Lee has 80 logs to grade, a teaching assistant with some ML background, and 5 working days to release final grades. The practitioner must design and run all four phases of the instructor assessment workflow.

## Task

1. **Design the Calibration phase.** Select a calibration sample. Define the second-rater protocol. Produce calibration anchors. State the Gate 1 criterion and the explicit failure path if agreement is below threshold.

2. **Design the AI Scoring phase.** Specify the scoring prompt structure. Define the flagging rules for three flag types (outlier, borderline, anomaly). State the Gate 2 criterion and failure path.

3. **Design the Review phase.** Specify the review protocol for flagged and sampled cases. Define the disposition categories. State the Gate 3 criterion.

4. **Design the Moderation phase.** Specify the distributional checks. Define the moderation adjustment protocol. State the release criteria.

## Model Answer

### Phase 1 — Calibration

**Sample selection:** 5 logs selected for range coverage — not random. The TA pre-screens the full set by log length and query count (crude proxies for engagement level) and selects: 1 log from the shortest quartile, 1 from the longest quartile, and 3 from the middle two quartiles. The goal is to ensure the calibration sample spans the performance range so anchors are not biased toward the center.

**Second-rater protocol:** Professor Lee scores all 5 logs independently against the rubric. The TA scores the same 5 logs independently. They do not discuss scores until both have completed all 5. They then compare scores dimension by dimension. For each of the 30 score pairs (5 logs x 6 dimensions), they record whether the two scores are the same.

**Agreement calculation:** The COE spec's Gate 1 criterion is "Inter-rater agreement > 0.7," with no statistic named. This drill chooses exact agreement: inter-rater agreement = (number of identical score pairs) / (total score pairs). With 30 pairs, agreement > 0.7 means at least 22 of 30 pairs are identical (21 of 30 is exactly 0.7, which does not pass). In addition, no pair may differ by more than one level.

Do not use "agreement within one level" with this threshold. Two raters who choose 2, 3, or 4 at random are within one level in 7 of 9 cases (78%), so they pass a 0.7 gate without reading the logs. Weighted kappa corrects for chance and is a good alternative, but with 30 pairs from 5 logs it is imprecise.

**Calibration anchor production:** For each dimension, the raters select one log that both rated at each performance level (developing, proficient, distinguished) and write a 2-3 sentence anchor note explaining why that log exemplifies that level on that dimension. This produces up to 18 anchors (6 dimensions x 3 levels). Dimensions where no log clearly exemplifies a level are flagged as "anchor gap — dimension descriptor may be ambiguous."

**Gate 1 criterion:** Exact agreement > 0.7 (at least 22 of 30 pairs), and no pair more than one level apart.

**Failure path:** If the criterion is not met, the raters examine the disagreement pattern. If disagreements cluster on specific dimensions (e.g., ethical consideration accounts for 6 of 9 disagreements), they write clearer anchor notes for those dimensions — "behavioral, not comparative" per the rubric-builder agent's standard. The published rubric itself does not change: students worked toward it. The raters then score 5 NEW logs on these dimensions, because a second score on logs that they have just discussed is not independent. If agreement still falls short, humans score this dimension for all 80 logs, and the unclear descriptor is rewritten for the next semester. AI scoring of a dimension does not start before the dimension passes.

---

### Phase 2 — AI Scoring

**Scoring prompt structure:** The AI scoring agent (Rubric Scorer, Opus-class) receives:

- The full rubric with dimension definitions and weights
- All calibration anchors from Phase 1 (the 2-3 sentence anchor notes per level per dimension)
- One student log at a time (batch processing, not all 80 simultaneously)
- Instruction: "For each of the 6 dimensions, provide: (a) a score on the 5-level scale, (b) a direct quote from the log that is the strongest evidence for your score, (c) a one-sentence explanation of why this evidence maps to this level per the calibration anchor"

The agent processes all 80 logs. Output per student: a 6-dimension score vector + 6 evidence citations + 6 explanations.

**Flagging rules — three flag types:**

| Flag Type  | Trigger                                                                                                                                                              | Example                                                      |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------ |
| Outlier    | Any student with 3 or more dimensions at the same extreme (level 5 or level 1) while the cohort mean is in the center                                                | Student scores 5/5/5/5/5/5 when cohort mean is 3.2           |
| Borderline | Weighted total is 1 point below a grade boundary                                                                                                                     | Student's weighted total is 74 when the B+/A- boundary is 75 |
| Anomaly    | Log length < 500 words OR > 10,000 words; OR log shows no redirections across the full session; OR high textual similarity (>0.85 cosine) with another student's log | Two logs share near-identical questioning sequences          |

**Gate 2 criterion:** Score distribution is plausible — defined as: (a) no single dimension has > 50% of students at one level (if 45 of 80 students get level 5 on communication clarity, check the scoring prompt and the calibration anchor), (b) no single grade has > 30% of the students, (c) the flagged-cases list contains at least 5% and at most 35% of the class. A failed check is a reason to look, not proof of an error: a strong class can earn many high grades. Professor Lee looks at the logs behind the number and records the decision.

**Failure path:** If the distribution fails any check, Professor Lee examines the offending dimension or grade cluster. The most common fix is recalibrating: the anchor for that dimension was too lenient or too strict. The scoring agent is re-run on a 10-log sample with a revised anchor. If the revised scores match Professor Lee's own scores for these 10 logs, the full re-score proceeds. The target is agreement with a human reading, not a nicer distribution. If not, the rubric dimension itself is reviewed (back to Phase 1 for that dimension only — the workflow loops, it does not skip).

---

### Phase 3 — Review

**Review protocol:** Professor Lee personally reviews:

- All flagged cases (estimated 20: ~15 borderline, because one whole number in five lies 1 point below a boundary; ~3 outliers; ~2 anomaly-flagged)
- A random sample of 8 unflagged cases (13% of the remaining 60)
- Total review: 28 cases. At 10-15 minutes per log this is 5-7 hours of instructor time

For each reviewed case, Professor Lee:

1. Reads the full deliberation log
2. Reads the AI's evidence citations and explanations for all 6 dimensions
3. Checks whether the cited evidence actually supports the assigned score (the AI may cite a quote but misinterpret its significance)
4. Writes a review note with one of three dispositions

**Disposition categories:**

| Disposition | Criteria                                                                                                          | Action                                                               |
| ----------- | ----------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------- |
| Confirm     | AI score and evidence align with Professor Lee's reading of the log                                               | Score stands; review note records "confirmed — evidence sufficient"  |
| Adjust      | AI score is directionally right but the evidence is weak or the level is off by one                               | Score adjusted +/- 1 level on affected dimensions; rationale noted   |
| Override    | AI score is wrong — the cited evidence does not support the score, or the AI missed critical log content entirely | Score replaced with Professor Lee's score; full rationale documented |

**Review stance** (per pedagogical-reviewer agent): Professor Lee approaches each case assuming the AI score has room for improvement. The default is "what did the AI miss?" not "does this look about right?" Critical issues (score is wrong) are distinguished from Major issues (evidence is weak) and Minor issues (score is right but explanation could be clearer). Only Critical and Major dispositions change the score.

**Gate 3 criterion:** All flags adjudicated — every flagged case has a disposition (confirm, adjust, or override) with a written review note. No flag may remain unresolved. Additionally, the random sample must not reveal a systematic error: if 3+ of 8 unflagged cases require Override disposition, the AI scoring is unreliable. No grade is released before Phase 2 has been run again with revised calibration and a new random sample has passed.

---

### Phase 4 — Moderation

**Distributional checks:**

| Check                         | What It Reveals                                                                          | Action If Triggered                                                                                                                                         |
| ----------------------------- | ---------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Per-dimension mean and spread | Whether any dimension is systematically too lenient or too strict                        | If one dimension's mean is > 1 level above/below the rubric midpoint, review the anchor for that dimension                                                  |
| Grade boundary clustering     | Whether an unusual number of students sit exactly at grade boundaries                    | About 16 of 80 students (one in five) are expected 1 point below a boundary. If there are many more, check whether the boundaries or one dimension cause it |
| Cross-dimension correlation   | Whether two dimensions are scoring identically (suggesting the rubric has overlap)       | If correlation > 0.9 between two dimensions, consider whether they are truly independent                                                                    |
| Cohort comparison             | Whether this cohort's distribution differs radically from prior offerings (if available) | First offering — no comparison available; note as baseline for future cohorts                                                                               |
| Dimension discrimination      | Whether a dimension fails to discriminate (e.g., 90% of students at the same level)      | If a dimension has < 3 levels populated, flag the dimension for rubric revision next semester                                                               |

**Moderation adjustment protocol:** Moderation adjustments are warranted when a systematic effect is detected — not when individual scores seem "too high" or "too low." Adjustments apply to the dimension, not to individual students. Example: the AI scoring agent scored ethical consideration one level too high in 7 of the 8 random logs. First choice: correct the anchor and score this dimension again for all 80 logs. A flat -1 for everybody is acceptable only if nearly every sampled log shows the same error. If only half of the sample is too high, a flat -1 would punish the other half.

Every adjustment records: (a) which dimension, (b) the direction and magnitude, (c) the evidence for systematic effect (e.g., "ethical consideration was 1 level too high in 7 of 8 random logs"; flagged cases are not evidence about the whole class, because they were not chosen at random), (d) the number of students affected.

**Release criteria:** Final grades are released when: (a) all moderation adjustments are documented with evidence, (b) every failed plausibility check from Gate 2 has a recorded explanation, (c) Professor Lee signs off on the moderation report, and (d) the full audit trail (calibration anchors, AI scores, review notes, moderation adjustments) is archived for potential student appeals. The audit trail is the defense if a student challenges their grade — every score decision is traceable from anchor to AI score to review note to moderation adjustment.

## Scoring

| Criterion                                                                                                                                                 | Points  |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Calibration phase defines sample selection criteria, second-rater protocol, and anchor production                                                         | 2       |
| AI Scoring phase specifies prompt structure with calibration injection, and defines 3 flag types                                                          | 2       |
| Review phase defines review protocol with case count, disposition categories, and written review notes                                                    | 2       |
| Moderation phase specifies distributional checks and documents adjustment rationale                                                                       | 1       |
| Gate 1 is specific (agreement > 0.7, with a named statistic that random raters would not pass) and includes explicit failure path (recalibrate, not skip) | 1       |
| Gate 2 is specific (distribution plausibility criteria) and includes failure path (rescore, not ignore)                                                   | 1       |
| Gate 3 requires all flags adjudicated and includes systematic-error detection in the random sample                                                        | 1       |
| Penalty: any phase with no evidence requirement (inputs/outputs/audit trail undefined)                                                                    | -2 each |
| Penalty: any gate that proceeds automatically without human judgment                                                                                      | -2 each |
| Penalty: Review and Moderation collapsed into a single phase                                                                                              | -2      |
| **Total (before penalties)**                                                                                                                              | **10**  |

## Extensions

- **Variant A (scale challenge — 500 students, 5 TAs).** Redesign the workflow for a large-enrollment course where Professor Lee cannot review all flagged cases personally. How does the Calibration phase change when there are 6 raters instead of 2? (Agreement must be pairwise across all rater pairs, raising the calibration cost.) How does the Review phase distribute across TAs while maintaining consistency? (Each TA reviews a subset, but Professor Lee reviews a cross-TA sample to detect inter-TA drift.) How does the Moderation phase account for TA-level scoring differences? The practitioner must identify at least 3 structural changes to the workflow and explain why each is necessary at this scale.

- **Variant B (rubric evolution — second semester).** Professor Lee runs the same course next semester with a revised rubric based on this semester's moderation findings. Dimension discrimination analysis revealed that communication clarity failed to discriminate (78 of 80 students scored Proficient). The practitioner must: (a) propose a rubric revision for that dimension (split it, rewrite descriptors, or replace it), (b) explain how the revised dimension changes the calibration anchors, and (c) predict how the scoring distribution will shift. This variant tests whether the practitioner treats the workflow as a learning system (CO Layer 5) that improves the rubric across cohorts, not just a grading pipeline.

- **Variant C (contested grade — student appeal).** A student appeals their score on model selection rationale, claiming the AI's evidence citation was taken out of context. The student's log shows they discussed three models extensively but the AI cited only the final paragraph where the student accepted the AI's recommendation. The practitioner must: (a) trace the score through the audit trail (calibration anchor, AI score, review note, moderation adjustment) to determine where the error entered, (b) determine whether this is a Phase 2 failure (bad scoring prompt), Phase 3 failure (reviewer missed it), or Phase 4 failure (moderation should have caught the pattern), and (c) propose a corrective action for future cohorts.
