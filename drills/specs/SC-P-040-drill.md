---
drill_id: DR-SC-P-040
source_atom: SC-P-040
name: "Design an assessment agent ensemble with model tier selection — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 30
---

## How to drill it

An instructor teaching a 150-student undergraduate philosophy course on ethics in technology wants AI-assisted grading for a deliberation-log-based assessment. Students interact with an AI tutor about ethical dilemmas in their own industry placement. The instructor needs to design the assessment agent ensemble. The practitioner must:

1. **Define 5 agent specializations** — for each agent, specify the name, specialty, knowledge base (what it carries), tools it uses, and what it explicitly does NOT do (boundary with adjacent agents). Each agent must have a distinct knowledge base — no two agents carry the same calibration data.
2. **Assign model tiers with justification** — for each agent, name the tier (reasoning-heavy / balanced / speed-critical), state the cognitive demand that justifies the tier, and explain what goes wrong if the tier is one level too high or one level too low.
3. **Write routing rules** — for at least 5 assessment task types, specify which agent handles the task and why that task's cognitive demand matches the receiving agent's tier.
4. **Identify routing edge cases** — name at least 2 task types where the routing is ambiguous (could plausibly go to two agents) and write the tiebreaker rule that resolves the ambiguity.
5. **Calculate cost implications** — given illustrative per-token cost ratios (for example, Opus at 15x Haiku and Sonnet at 3x Haiku; check current prices), estimate the cost distribution across the ensemble for 150 students and show the savings relative to an "all Opus" baseline.

Score: 2 points for agent specializations with clear non-overlapping boundaries, 3 points for tier justifications that name cognitive demand AND the failure mode in both directions (too high and too low), 2 points for routing rules that prevent expensive models doing cheap work and cheap models doing expensive work, 2 points for edge cases with explicit tiebreaker rules, 2 points for cost calculation demonstrating ensemble advantage. Minus 2 for any agent assigned to a tier without a cognitive-demand justification.
