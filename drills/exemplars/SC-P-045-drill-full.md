---
drill_id: DR-SC-P-045-FULL
source_atom: SC-P-045
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Design Anti-Gaming Mitigations for AI-Assisted Assessment

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Dr. Tan teaches BUS2040 Strategic Management (second-year undergraduate, 200 students, Semester 2) at a university that has adopted AI-assisted assessment across the business school. The course's major assignment (worth 40%) is a deliberation-log-based assessment: each student interacts with an AI tutor over a 3-hour supervised lab session to analyze a strategic management case study. The AI tutor is configured per Spectrum Level 1 (full constraint) — the instructor defines all 5 CO layers; the student contributes prompts, decisions, corrections, and reflective judgment within those constraints.

Students are grouped by concentration (~50 per group): marketing, finance, operations, and HR. Each concentration receives a case study from its domain — a marketing group analyzes a brand repositioning challenge, a finance group analyzes a capital allocation decision, an operations group analyzes a supply chain disruption, and an HR group analyzes a workforce restructuring. The deliverable is the complete deliberation log plus a 500-word reflective summary.

**The problem**: Last semester's pilot of this assessment format revealed that 15% of submissions (30 out of 200) showed suspiciously similar interaction patterns. Within the finance group, 8 students submitted logs with the same prompt sequence: "What are the key financial ratios?", "How do I apply them to this case?", "What would a hostile reviewer say about this analysis?" — same questions, same order, same corrections. The students sat in the same lab section and apparently shared their approach during a break. The institution's AI text detector flagged 0% of these submissions. It looks for prose that an AI wrote, and the students had typed the copied prompts themselves. Besides, AI use is allowed here: the assessment is AI-assisted by design. The detector cannot distinguish between "student used AI as instructed" and "student copied another student's approach to using AI."

Dr. Tan's request: "I need a system that detects when students game the assessment by sharing prompts, approaches, or interaction strategies — not a system that detects AI use, which is the entire point of the assessment. I also need the system to not flag my fast students unfairly. Last semester I had 3 students who finished in 65-70 minutes because they had strong prior knowledge, and I do not want them accused of cheating."

The practitioner must design the four-mechanism anti-gaming system, calibrate thresholds with false-positive analysis, and design the instructor review workflow.

## Task

1. **Design seed randomization.** Create per-student case variants. Specify what varies, what stays constant, and how seeds interact with similarity detection.

2. **Set timing thresholds with false-positive analysis.** Using population baselines (median 2h15m, SD 35 min, fastest genuine student 1h05m), define the threshold and calculate the false-positive rate.

3. **Configure cross-student similarity detection.** Specify comparison targets, thresholds, and how within-concentration comparisons differ from cross-concentration.

4. **Design the instructor review workflow.** For each flag type, specify evidence presented, genuine explanations, and available actions.

5. **State what is NOT an anti-gaming mechanism.** Articulate why AI text detectors are excluded.

## Model Answer

**1. Seed Randomization**

Seeds create per-student variation so that sharing prompts yields diminishing returns — the same prompt applied to a different case variant produces different results, making borrowed interaction strategies visibly mismatched.

**What varies (per-student seed):**

| Seed Element          | Example (Finance Group)                                                                              | Why It Varies                                                                                             |
| --------------------- | ---------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Company name          | Student A: "NovaCrest Holdings"; Student B: "Meridian Capital Group"                                 | Prevents verbatim prompt reuse ("What are NovaCrest's key ratios?" fails for Meridian)                    |
| Financial data values | Student A: revenue $42M, EBITDA margin 18%; Student B: revenue $67M, EBITDA margin 11%               | Forces different numerical analysis; copied conclusions are numerically wrong                             |
| Strategic context     | Student A: post-merger integration; Student B: organic growth under capital constraints              | Same analytical framework produces different recommendations; copied reasoning is contextually incoherent |
| Stakeholder landscape | Student A: activist investor pressing for divestiture; Student B: founding family resisting dilution | Forces different stakeholder analysis; borrowed stakeholder reasoning does not match the case             |
| Time horizon          | Student A: 18-month turnaround; Student B: 5-year growth plan                                        | Different time horizons change which strategic options are viable                                         |

**What stays constant (assessment-level, not seeded):**

- Rubric (6 dimensions: strategic analysis depth, stakeholder reasoning, evidence use, critical evaluation, reflective synthesis, communication clarity)
- Assessment criteria and grade boundaries
- Time limit (3 hours)
- Difficulty: the variants must be equally hard. Test this before the exam (for example, a TA solves several variants) and compare the mean score per variant afterwards
- AI tutor configuration (same system prompt, same model, same constraint envelope)
- Case domain (all finance students analyze a capital allocation case — the domain is shared, the specifics are seeded)

**Seed-similarity interaction:** Seeds make similarity detection MORE effective, not less. Without seeds, two students asking "What are the key financial ratios?" is expected — they are analyzing the same case. With seeds, a prompt that names another student's company is strong evidence of prompt-sharing. Seeds shift the similarity baseline: high similarity in an unseeded assessment is ambiguous (common approach or copying?); high similarity in a seeded assessment is a stronger signal, but still no proof, because a common method also gives similar steps (see Variant C).

**Seed generation:** Seeds are generated server-side at assessment start and recorded in the Genesis Record (EATP § 02-trust-lineage-chain Element 1) with a server-side timestamp. The student cannot see other students' seeds. Each seed is stored as a hash in the audit log so post-hoc verification can confirm which student received which variant.

**2. Timing Thresholds with False-Positive Analysis**

**Population baseline (from last semester's pilot, N=200):**

- Median completion time: 2h 15m (135 minutes)
- Standard deviation: 35 minutes
- Fastest genuine student (verified by log review): 1h 05m (65 minutes)

**Threshold selection:**

The threshold must be set below the fastest genuine student. Setting it AT the fastest genuine student (65 minutes) would flag that student — a known false positive. It needs a buffer.

Chosen threshold: **45 minutes** (20 minutes below the fastest genuine student, about 2.6 standard deviations below the median).

**False-positive analysis:**

Assuming a normal distribution, as a cautious first estimate:

- At 45 minutes: z-score = (45 - 135) / 35 = -2.57
- Expected false-positive rate: ~0.5% (1 in 200 students)
- For 200 students: ~1 false positive per semester
- Check against the data: the same model predicts about 5 of 200 students below 65 minutes (z = -2.0, 2.3%), but the fastest genuine student needed 65. So the real rate at 45 minutes is probably lower. Completion times are rarely normal, so with the full pilot data, count the genuine students below each candidate threshold instead

This is acceptable. One false-positive review per semester is feasible for the instructor. The review process (see section 4) is designed to resolve false positives in under 5 minutes by examining the deliberation log's decision-point density — a genuine fast student will have the same density of corrections and redirections per minute as a typical student, just compressed into less time. A gaming student will have sparse decision points because the interaction was pre-scripted.

**What 45 minutes is NOT:** It is not an automatic rejection threshold. It is a flag threshold. A submission completed in 40 minutes enters the review queue. The instructor examines the log. If the log shows genuine deliberation (corrections, redirections, novel prompts responsive to the AI's outputs), the flag is dismissed. If the log shows a flat sequence of pre-prepared prompts with no responsive interaction, the flag is escalated.

**Why not tighter (e.g., 60 minutes)?** At 60 minutes, the z-score is -2.14, with an expected false-positive rate of ~1.6% — approximately 3 students per semester. Still feasible, and it would not flag last semester's 3 fast students (65-70 minutes). But the buffer is only 5 minutes, so a slightly faster genuine student would be flagged, which is the problem Dr. Tan asked to avoid. The 45-minute threshold gives a 20-minute buffer.

**Why not looser (e.g., 30 minutes)?** At 30 minutes, no genuine student is expected to complete the assessment. But a 30-minute threshold misses a different gaming vector: a student who pre-generates an interaction log externally and replays it in 35-40 minutes. The 45-minute threshold flags this session, and the review confirms it because the replayed interaction lacks the timing jitter of genuine deliberation — each prompt-response pair is evenly spaced, unlike genuine interaction where the student pauses to think, re-reads, and revises.

**3. Cross-Student Similarity Detection**

**Comparison targets (what the Anomaly Flagger compares):**

| Comparison Target             | Metric                                                                                                                    | Why This Target                                                                                                                                                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompt sequences              | Levenshtein distance between ordered prompt lists (after normalizing for seeds)                                           | Students who share approaches submit prompts in the same order; seeded variants change content but not sequence                                                                                                                    |
| Decision-point patterns       | Jaccard similarity of the sets of (decision type, step of the analysis) pairs, for example "correction at the ratio step" | Gaming students exhibit the same decision-point profile because they follow the same script. The types alone (correction, redirection, elaboration) are useless: almost every log contains all three, so the similarity would be 1 |
| Correction timing             | Pearson correlation of the time between corrections (first 10 corrections)                                                | Two logs from the same script have long and short pauses at the same places. Do not use the cosine of the raw times: all times are positive, so any two students get a high value                                                  |
| N-gram overlap (student text) | 4-gram overlap ratio in student-authored contributions (excluding AI-generated text)                                      | Copy-paste of reflective summaries or manually typed prompts                                                                                                                                                                       |

**Threshold calibration:**

Thresholds are set per metric (for the prompt sequence, a LOW distance is suspicious; for the others, a HIGH value), and a flag requires crossing the threshold on at least 2 of the 4 metrics (conjunction reduces false positives from any single noisy metric):

| Metric                        | Flag Threshold | Rationale                                                                                                                                                                                     |
| ----------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Prompt sequence distance      | < 0.30         | Levenshtein distance below 0.30 (normalized) means >70% of prompts appear in the same order — unlikely without coordination                                                                   |
| Decision-point Jaccard        | > 0.75         | Students who independently analyze different variants of the same case type rarely share >75% of these pairs                                                                                  |
| Correction timing correlation | > 0.85         | Genuine timing is noisy (human hesitation, re-reading); a correlation >0.85 over 10 intervals suggests synchronized or scripted interaction                                                   |
| N-gram overlap                | > 0.40         | 40% 4-gram overlap in student-authored text (after seed normalization) is high; independent students writing about different variants will share domain vocabulary but not phrasing sequences |

**Conjunction rule:** Flag the student pair if **2 or more** metrics cross their threshold. This prevents single-metric false positives (e.g., two students who happen to ask similar prompts but diverge on every other metric).

**Within-concentration vs cross-concentration:**

- **Within-concentration comparisons** (e.g., finance vs finance): Higher baseline similarity expected because students analyze the same case type. Thresholds are calibrated against within-concentration baselines from last semester. The Anomaly Flagger runs all pairwise comparisons within each concentration group (C(50,2) = 1,225 pairs per group, 4,900 pairs total).
- **Cross-concentration comparisons** (e.g., finance vs marketing): Lower baseline similarity expected because case types differ substantially. Cross-concentration similarity above the within-concentration threshold is a strong signal — it suggests students from different groups coordinated, which is harder to explain innocently. The Anomaly Flagger compares all of them: C(200,2) = 19,900 pairs in total, minus 4,900 within groups = 15,000 pairs. This is a small job for a computer. A random sample of 500 would miss about 97% of the pairs.
- **False positives:** With 19,900 pairs, a false-flag rate of only 0.1% per pair already gives about 20 false flags. Calibrate the thresholds on last semester's pairs that very probably did not share (same time slot, different rooms), and tighten them until at most 1 in 2,000 of these pairs is flagged (about 10 false flags per semester).

**Sector-normalization:** First, search each log for the company names of other students' seeds: a hit is the strongest evidence there is, and normalization would delete it. Then, before computing similarity, the Anomaly Flagger normalizes for seed content. Company names, financial figures, and scenario-specific terms are replaced with placeholders so that two students asking "What are [COMPANY]'s key ratios?" are compared on structure, not on seed-specific vocabulary. Without normalization, seeded content inflates the similarity score for students with the same seed (impossible by design — seeds are unique) and deflates it for students with different seeds (masking structural copying).

**4. Instructor Review Workflow**

For each flag type, the instructor sees a structured review screen. The workflow is: flag arrives in queue, instructor reviews evidence, instructor takes action. No flag results in automatic action — every flag requires human judgment.

**Timing flag (submission below 45-minute threshold):**

| Review Element         | What the Instructor Sees                                                                                                                                                               |
| ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summary                | "Student X completed in [time]. Threshold: 45 min. Population median: 2h15m."                                                                                                          |
| Decision-point density | Chart: number of corrections, redirections, and novel prompts per 10-minute window. Genuine fast students show uniform density; scripted students show front-loaded or sparse density. |
| Timing jitter          | Histogram of time between consecutive prompts. Genuine interaction has irregular spacing (5s, 45s, 120s, 8s). Scripted interaction has regular spacing (15s, 14s, 16s, 15s).           |
| Genuine explanation    | "Student has strong prior domain knowledge (check: enrolled in advanced finance elective). Student's corrections are responsive to AI output (not pre-prepared)."                      |
| Actions                | Dismiss (with note), Investigate (opens full log), Escalate (sends to academic integrity officer with evidence packet)                                                                 |

**Similarity flag (student pair exceeds 2+ metric thresholds):**

| Review Element         | What the Instructor Sees                                                                                                                                                                                                       |
| ---------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Summary                | "Students X and Y flagged. Metrics exceeded: [list]. Same lab section: [yes/no]. Same concentration: [yes/no]."                                                                                                                |
| Side-by-side prompts   | Parallel display of both students' prompt sequences with matching prompts highlighted. Seed-normalized so the comparison shows structural similarity, not coincidental vocabulary.                                             |
| Decision-point overlay | Both students' decision-point timelines overlaid. Matching decision types at matching relative positions are highlighted.                                                                                                      |
| Genuine explanation    | "Both students used a study guide circulated by the student association that suggested a prompt sequence. Study guide use is not prohibited — but the prompt sequence is so specific that it bypasses the seed randomization." |
| Actions                | Dismiss (with note — and flag the study guide for next semester's seed design), Investigate (interview both students), Escalate                                                                                                |

**Anomaly flag (individual student deviates from population baseline):**

| Review Element      | What the Instructor Sees                                                                                                                                                                                  |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Summary             | "Student X is a statistical outlier on [metric]. Z-score: [value]. Concentration baseline: [value]."                                                                                                      |
| Distribution plot   | Student's metric value plotted against the concentration group's distribution, with the student's position highlighted.                                                                                   |
| Log excerpt         | The portion of the log that produced the anomalous metric — e.g., if the anomaly is "zero corrections in 3 hours," the review shows the sections where corrections were expected but absent.              |
| Genuine explanation | "Student has a distinctive interaction style (all corrections clustered in the final 30 minutes rather than distributed — a 'draft then revise' approach that produces an outlier on the timing metric)." |
| Actions             | Dismiss (with note), Investigate, Escalate                                                                                                                                                                |

**Review queue management:** Flags are ranked by severity (number of metrics exceeded, magnitude of deviation). The instructor reviews the highest-severity flags first. Expected queue size per semester: ~1-3 timing flags (one expected false positive plus real cases), ~10-20 similarity flags (at 2-metric conjunction, requiring deeper review), ~5-8 anomaly flags. Total: ~16-31 reviews per semester for 200 students, taking an estimated 3-5 hours at about 10 minutes each.

**5. What is NOT an Anti-Gaming Mechanism**

**AI text detection is not used.** The COE position, documented in the ai-detection-strategist agent, is unambiguous:

> "AI text detection is unreliable and produces both false positives and false negatives at unacceptable rates. Detection tools discriminate against non-native English speakers (Liang et al., 2023). Building assessment integrity on detection is building on sand."

In BUS2040, AI text detection would be structurally wrong for three reasons:

1. **Contradiction with assessment design.** The assessment instructs students to use AI. Flagging AI use is flagging compliance with the assessment's own instructions. A detector that flags nothing (as last semester, because students type their prompts) or everything (if the summaries are drafted with AI) provides zero information.

2. **Discrimination.** AI text detectors produce higher false-positive rates for non-native English speakers (Liang et al., 2023). In a business school with 200 students across multiple nationalities, deploying a detector that disproportionately flags international students is both unethical and legally risky.

3. **Wrong detection target.** The gaming vector in BUS2040 is not "student used AI" — it is "student copied another student's approach to using AI." AI text detection cannot detect approach-sharing because both the original and the copy are AI-assisted. The structural mitigations (seeds, timing, similarity, anomaly detection) target the actual gaming vector: interaction pattern replication.

**What would happen if the institution relied on AI text detection:** It would flag students for permitted AI use, or, as last semester, flag nobody and give a false sense of safety. In both cases the instructor has no guidance on which logs to read. Meanwhile, the 15% of students who shared interaction patterns would remain undetected because the detector looks at the wrong signal — it examines the text for AI fingerprints instead of examining the interaction pattern for replication fingerprints.

The domain-integrity rule makes this a hard constraint: "Never rely on AI detection as the primary integrity mechanism." The four structural mitigations are the compliant alternative.

## Scoring

| Criterion                                                                                                         | Points  |
| ----------------------------------------------------------------------------------------------------------------- | ------- |
| Seed randomization specifies what varies AND what stays constant, with seed-similarity interaction explained      | 2       |
| Timing thresholds derived from population baseline with explicit false-positive rate and buffer for fast students | 2       |
| Similarity detection with at least 3 comparison targets, thresholds, and concentration-aware baseline             | 2       |
| Instructor review workflow with per-flag-type evidence and at least 3 actions per flag                            | 2       |
| AI text detection exclusion with cited COE evidence (unreliability + discrimination + wrong detection target)     | 2       |
| Penalty: proposing AI text detection as an anti-gaming mitigation                                                 | -2 each |
| **Total (before penalties)**                                                                                      | **10**  |

## Extensions

- **Variant A (gaming evolution).** After deploying the mitigation system, a new gaming strategy emerges: students share not their prompts but a meta-strategy ("ask about stakeholders first, then ask for a hostile review, then revise"). The prompts differ in wording (no n-gram overlap) and apply to different seeded variants (no seed-matching), but the decision-point pattern is identical (same types in the same order). Which of the four mitigations catches this? Does the decision-point Jaccard threshold need recalibration? Should the Anomaly Flagger's knowledge base be updated with a new attack vector, following the Layer 5 Learning protocol (confidence 0.6, 2 confirmed attempts, instructor approval)?

- **Variant B (scale to 800 students across 4 sections with different instructors).** Each section has its own lab sessions, its own timing baselines, and its own instructors. Cross-section gaming is possible (students in Section A share with Section B). How do timing thresholds change when baselines differ across sections? How does within-concentration similarity detection work when the same concentration spans multiple sections with different seeds? Design the cross-section comparison protocol and estimate the computational cost (number of pairwise comparisons).

- **Variant C (false-positive aftermath).** A student flagged for timing (completed in 43 minutes) and similarity (high decision-point Jaccard with one other student) appeals the flag. The student demonstrates that they completed an identical assessment format in a prerequisite course and developed an efficient strategy from that experience. The paired student independently developed a similar strategy. Both strategies produce the same decision-point pattern because the pattern is a rational response to the case structure, not evidence of coordination. How should the review workflow handle this? Should the timing threshold or similarity threshold be adjusted? Should "prior assessment experience" be added as a normalizing factor in the population baseline?
