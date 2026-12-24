---
drill_id: DR-SC-P-041
source_atom: SC-P-041
name: "Run the four-phase instructor assessment workflow — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 45
---

## How to drill it

Give the practitioner this scenario: 80 students in an undergraduate data science course submitted deliberation logs from a 2-week assignment on building a customer churn prediction model. The instructor has a rubric with 6 dimensions (problem framing, data handling, model selection rationale, evaluation rigor, ethical consideration, communication clarity). The practitioner must run all 4 phases end-to-end.

1. **Design the Calibration phase** — Select a calibration sample (how many logs, what selection criteria to ensure range coverage), define the second-rater protocol (who or what serves as the second rater and how disagreements are resolved), specify how calibration anchors are produced (one exemplar per performance level per dimension), and state the Gate 1 pass/fail criterion naming the agreement statistic, with the explicit failure path (what happens when agreement falls short).

2. **Design the AI Scoring phase** — Specify the scoring prompt structure (how calibration anchors are injected into the agent's context, how dimension-level scores and evidence citations are requested for each of the 6 dimensions), define the flagging rules (what triggers each flag type: statistical outlier, borderline score, plagiarism/anomaly pattern), and state the Gate 2 pass/fail criterion with the explicit failure path.

3. **Design the Review phase** — Specify the review protocol (how many flagged cases the instructor reviews, how many random unflagged cases are sampled, what the instructor writes for each case), define the three disposition categories (confirm, adjust, override) with criteria for each, and state the Gate 3 pass/fail criterion.

4. **Design the Moderation phase** — Specify what distributional checks the instructor performs (per-dimension mean/spread, grade boundary clustering, cross-dimension correlation), define when moderation adjustments are warranted and how they are documented, and state the release criteria for final grades.

Score: 2 points each for Calibration, AI Scoring, and Review, and 1 point for Moderation, if correctly designed with defined inputs, outputs, and evidence requirements (7 total). 1 point per gate criterion that is specific, measurable, and includes an explicit failure path (3 total). Minus 2 points for any phase that has no evidence requirement. Minus 2 points for any gate that the AI can pass without human judgment. Minus 2 points for collapsing Review and Moderation into a single phase.
