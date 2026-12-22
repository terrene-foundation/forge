---
drill_id: DR-SC-P-042
source_atom: SC-P-042
name: "Configure approval gates with evidence requirements — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 30
---

## How to drill it

A university assessment team is setting up AI-assisted grading for 3 courses (200 students total) for the first time. The practitioner must configure all three gates in the instructor assessment workflow:

1. **Gate 1 (Calibration to Scoring)** — define the agreement statistic and its threshold, specify the calibration artifacts (sample log count, student percentile representation, rater count), and state the failure response (re-calibrate with different anchors, not lower the threshold).
2. **Gate 2 (AI Scoring to Review)** — define "plausible score distribution" for this cohort (expected range, acceptable skew, maximum outlier percentage), specify the distribution artifacts (histogram, summary statistics, outlier list), and state the failure response (re-run scoring with adjusted calibration, not proceed and fix in review).
3. **Gate 3 (Review to Moderation)** — define "all flags adjudicated" (every flagged case has a human-written resolution note), specify the adjudication artifacts (flag register with resolution notes, flag category breakdown), and state the failure response (block moderation until resolved).
4. **Escalation paths** — for each gate, specify who can override a gate failure and under what conditions. At least one gate must be non-overridable.
5. **Time budget** — estimate time per phase across 200 students; identify the bottleneck phase.

Score: 2 points per gate correctly configured with threshold + evidence artifacts + failure response (6 total), 2 points for escalation paths distinguishing overridable from non-overridable gates, 2 points for time budget identifying the bottleneck. Minus 2 points for any gate where the failure response is "lower the threshold" or "proceed anyway."
