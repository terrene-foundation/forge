---
drill_id: DR-SC-P-045
source_atom: SC-P-045
name: "Design anti-gaming mitigations for AI-assisted assessment — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 30
---

## How to drill it

A university runs a midterm assessment for 200 second-year business students using AI-assisted deliberation logs. Each student interacts with an AI tutor configured per Spectrum Level 1 (full constraint) over a 3-hour supervised session to analyze a case study relevant to their concentration (marketing, finance, operations, HR — ~50 students per group). Last semester, 15% of submissions showed suspiciously similar interaction patterns: same prompts in the same sequence, same corrections at the same decision points, same final conclusions despite different case variants. The institution's AI text detector flagged 0% of these: it looks for AI-written prose, and the students had typed the copied prompts themselves. AI use is allowed (the assessment is AI-assisted by design). The practitioner must design the anti-gaming mitigation system. Steps:

1. **Design seed randomization** — create per-student case variants that make prompt-sharing ineffective. Specify what varies (scenario details, numerical data, constraint parameters) and what stays constant (rubric, assessment criteria, time limit). Explain how seeds interact with the Anomaly Flagger's similarity detection — do seeds make similarity detection easier or harder?
2. **Set timing thresholds with false-positive analysis** — using last semester's population baseline (median completion time 2h15m, standard deviation 35 minutes, fastest genuine student 1h05m), define the threshold below which a submission is flagged. Calculate the expected false-positive rate. Specify what happens to flagged submissions (human review queue, not automatic rejection).
3. **Configure cross-student similarity detection** — specify what is compared (prompt sequences, decision-point patterns, correction timing, n-gram overlap in student-authored contributions), what thresholds trigger a flag, and how within-concentration comparisons differ from cross-concentration comparisons.
4. **Design the instructor review workflow** — for each flag type (timing, similarity, anomaly), specify what evidence the instructor sees, what a genuine explanation looks like, and what actions are available (dismiss, investigate, escalate).
5. **State what is NOT an anti-gaming mechanism** — articulate why AI text detectors are excluded, citing the COE position on unreliability and non-native speaker discrimination.

Score: 2 points for seed randomization specifying what varies and what stays constant, 2 points for timing thresholds with explicit false-positive rate derived from population baseline, 2 points for similarity detection with threshold justification and concentration-awareness, 2 points for instructor review workflow with per-flag-type evidence presentation, 2 points for the AI text detection exclusion with cited rationale. Minus 2 for proposing AI text detection as a mitigation.
