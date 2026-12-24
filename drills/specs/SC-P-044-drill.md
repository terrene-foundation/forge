---
drill_id: DR-SC-P-044
source_atom: SC-P-044
name: "Design anti-amnesia injection for educational sessions — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 30
---

## How to drill it

An instructor runs a 3-week assignment where students use an AI agent to develop a marketing strategy for a small local business. By week 2, student complaints arrive: "The AI forgot my business is a family-owned bakery and keeps suggesting Fortune 500 strategies." The practitioner must:

1. **Diagnose the failure.** Identify which of the three anti-amnesia categories is failing: assignment parameters (the AI lost the business context), rubric dimensions (the AI stopped calibrating to the assessment criteria), or integrity rules (the audit trail has gaps). In this scenario, the primary failure is assignment parameters — the business type, local market scope, and budget constraints have been deprioritized by conversation momentum.

2. **Design the injection payload.** Write the exact text that will be injected on every student turn. Organise it into the three mandatory categories. Assignment parameters must include: business name, business type (family-owned bakery), geographic scope (local — the neighbourhood), budget range, and assignment constraints (recommendations the business could carry out). Rubric dimensions must include the 6 competencies with abbreviated scoring criteria. Integrity rules must include the hash chain status and audit anchor state.

3. **Calculate the token budget.** Count the tokens in the injection payload. Compare to the model's context window. Determine the conversation length at which the injection begins to crowd substantive content. State the maximum recommended session length in turns.

4. **Classify per-turn vs per-session.** From the full assignment brief, identify which elements belong in the per-turn injection (those the AI tends to lose) and which belong in the per-session load (those that remain salient without re-injection). Justify each classification.

5. **Test with a simulated 40-message conversation.** Describe a sequence of 40 student messages (topic exploration, strategy drafting, competitive analysis, financial projections, revision). At turns 10, 20, 30, and 40, predict what the AI's response would look like without anti-amnesia injection vs with it. The comparison must show specific constraint drift (e.g., "at turn 25 without injection, the AI recommends a social media campaign with a $50K budget — the bakery's total annual marketing budget is $3K").

Score: 2 points for correct diagnosis of which category is failing, 2 points for injection payload covering all three categories with appropriate specificity, 2 points for token budget calculation with a stated maximum turn count, 2 points for per-turn vs per-session classification with justification, 2 points for the simulated conversation showing specific constraint drift at checkpoints, minus 2 points if the injection payload includes answer content rather than constraint content.
