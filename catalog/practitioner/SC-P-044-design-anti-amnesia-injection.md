---
atom_id: SC-P-044
name: Design anti-amnesia injection for educational sessions
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, institutional-memory]
applications: [COE]
spec_lineage:
  - CO § Layer 3 Guardrails — Anti-amnesia injection (fires every user interaction)
  - CO § Step 1 Domain Analysis — Amnesia in Education (AI reverts to generic advice as conversations grow)
  - CO § 8 Principles — Principle 1 Institutional Knowledge Thesis (anti-amnesia preserves institutional knowledge within a session)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Anti-amnesia injection (fires every user interaction):\n- Assignment parameters: [topic, scope, constraints]\n- Rubric dimensions: [6 competencies with current scoring criteria]\n- Integrity rules: [hash chain active, audit anchors uploading]"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "AI forgets assignment-specific constraints as conversations grow. Students working on long-form assignments find the AI reverting to generic advice, losing the specific rubric criteria, domain focus, and methodology constraints the instructor defined."
  - path: atelier/co-education/.claude/rules/journal.md
    polarity: POSITIVE
    quote: "Each journal entry MUST be self-contained — readable without requiring other context. Include enough background that a future session (or a different person) can understand the entry on its own."
  - path: atelier/co-education/.claude/rules/domain-integrity.md
    polarity: POSITIVE
    quote: "Never design assessments that can be completed entirely through recall or reproduction of information. These are trivially AI-completable and do not test genuine understanding."
evidence_note: "Draft. Cites design sources only: the COE spec and two rules. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the failure mode, and the three categories injected on every interaction. This atom's own suggestions, untested: every turn count and token figure, the per-turn/per-session split, and the shift of emphasis across a session. No source measures when drift begins.

Design the payload that fires on every student interaction in a COE session to prevent the AI from reverting to generic advice. The practitioner must decide three things:

1. **What to re-inject every turn.** The COE spec lists three categories: assignment parameters (topic, scope, constraints), rubric dimensions (6 competencies with current scoring criteria), and integrity rules (hash chain active, audit anchors uploading). This atom treats all three as required. The expected effect of dropping one: without assignment parameters, it gives generic advice; without rubric dimensions, it stops calibrating feedback to the assessment criteria; without integrity rules, its answers no longer fit what the audit trail needs. (The hash chain itself is kept by code, not by the prompt: a model cannot maintain it.)

2. **How to budget tokens.** The injection payload consumes context window on every turn. Too small and the critical constraints are compressed into summaries the model treats as low-salience background noise — amnesia can recur. Too large and the payload crowds the student's actual conversation, reducing the effective context available for reasoning about the assignment. The practitioner must calculate the payload size (a few hundred tokens is a suggested starting point), compare it to the model's effective context window after system prompt and conversation history, and determine at what conversation length the payload begins to compete with substantive content.

3. **What to distinguish as per-turn vs per-session.** Not everything belongs in the per-turn injection. The full assignment brief, the complete case document, and the detailed methodology guide are loaded once at session start (Layer 2 context). They do not need re-injection as long as they stay in the context window. What DOES need re-injection are the elements the model tends to lose salience on as the conversation grows: the specific rubric criteria (which get diluted by the student's conversation), the scope boundaries (which the model relaxes as it accumulates more context about what the student wants), and the integrity markers (which are metadata the model has no intrinsic reason to maintain). The practitioner's design judgment is in the boundary: assignment parameters are per-turn (they anchor every response), but the detailed case data is per-session (re-injecting 18 pages every turn is wasteful and counterproductive).

This is the mechanism that keeps the AI "on assignment" throughout a long student session. In COC, the equivalent is the CLAUDE.md + rules system that persists across every interaction. In COE, the anti-amnesia injection does the same work but within a single extended session where conversation length is the drift vector, not session boundaries.

## When it fires

When an instructor designs an AI-assisted assessment where student sessions will run long. As a rough guide, plan for it beyond about 15-20 turns; short sessions are less exposed because the full context is still recent. These counts are estimates, and they will vary by model. The trigger is the combination of: (a) a multi-phase assignment where the student works with the AI over an extended period (30 minutes to several hours), (b) a rubric with specific dimensions that must calibrate every response (not just the final output), and (c) integrity requirements that cannot silently degrade. It also fires retroactively when an instructor notices students reporting that "the AI forgot what I was supposed to be doing" — a missing or undersized anti-amnesia injection is the first thing to check.

## What it serves

CO § Layer 3 (Guardrails) specifies the anti-amnesia mechanism as part of the guardrail layer. The COE spec at `terrene/foundation/docs/02-standards/co/applications/co-for-education.md` § Anti-Amnesia Design states: "Anti-amnesia injection (fires every user interaction): Assignment parameters: [topic, scope, constraints], Rubric dimensions: [6 competencies with current scoring criteria], Integrity rules: [hash chain active, audit anchors uploading]." This atom treats the three categories as the minimum for any COE session.

CO § Step 1 (Domain Analysis) identifies the failure mode this mechanism prevents. The COE spec states: "AI forgets assignment-specific constraints as conversations grow. Students working on long-form assignments find the AI reverting to generic advice, losing the specific rubric criteria, domain focus, and methodology constraints the instructor defined. At the assessment level, rubric calibration anchors are lost between grading sessions." The spec says this happens "as conversations grow." A likely picture is gradual: the constraints lose weight against the recent conversation, producing responses that are technically relevant but no longer calibrated to the assignment's specific requirements.

CO § Principle 1 (Institutional Knowledge Thesis) provides the theoretical grounding. Anti-amnesia injection is intra-session institutional knowledge preservation. The COE journal rule that entries must be "self-contained — readable without requiring other context" is the inter-session analogue: where journal entries prevent knowledge loss across sessions, anti-amnesia injection prevents knowledge loss within a session. Both mechanisms serve Principle 1 by ensuring that accumulated context is not silently discarded.

## Evidence walkthrough

- **COE spec § Anti-Amnesia Design** (POSITIVE) — The spec defines the three-category injection payload as part of Layer 3, and its validation checklist includes "Anti-amnesia mechanism fires every interaction." The rule classification table does not list the injection, so its class is not stated. This atom suggests treating it as critical. The spec does not specify a token budget, which is where practitioner judgment enters: the spec says what to inject, the practitioner decides how much of each category to include per turn.

- **COE spec § Amnesia in Education** (POSITIVE) — The Domain Analysis section names the failure mode with precision: "AI forgets assignment-specific constraints as conversations grow." The word "constraints" is load-bearing — on this atom's reading, the topic survives because every student message reinforces it, while the constraints around the topic fade. A student asking about marketing strategy will continue to get marketing strategy answers; but the answers will lose the constraint that this is a family-owned bakery (not a Fortune 500 company), that the rubric requires evidence-based reasoning (not speculation), and that the scope is limited to the local market (not global expansion). The failure is invisible to the student because the responses remain topically relevant — only the constraint calibration degrades.

- **COE journal rules § Self-Contained Entries** (POSITIVE) — The rule "Each journal entry MUST be self-contained — readable without requiring other context. Include enough background that a future session (or a different person) can understand the entry on its own" demonstrates the inter-session analogue of anti-amnesia design. Journal entries prevent institutional knowledge loss across session boundaries by embedding full context in every entry. Anti-amnesia injection prevents knowledge loss within a session by embedding the critical parameters in every turn. The structural pattern is the same: redundant re-statement of essential context at every checkpoint. The cost (verbosity in journals, tokens in injection) is the same trade-off the practitioner must make.

- **domain-integrity rules** (POSITIVE) — The rule "Never design assessments that can be completed entirely through recall or reproduction of information" constrains what the anti-amnesia payload should NOT include. If the injection re-states the answers (not just the constraints), it makes the assessment trivially AI-completable: the AI can just re-read the injection and regurgitate. The injection must carry the assignment parameters and rubric dimensions (the shape of the expected work), not the content of a good answer. This is the design boundary: inject the constraints, not the substance.

## How to drill it

An instructor runs a 3-week assignment where students use an AI agent to develop a marketing strategy for a small local business. By week 2, student complaints arrive: "The AI forgot my business is a family-owned bakery and keeps suggesting Fortune 500 strategies." The practitioner must:

1. **Diagnose the failure.** Identify which of the three anti-amnesia categories is failing: assignment parameters (the AI lost the business context), rubric dimensions (the AI stopped calibrating to the assessment criteria), or integrity rules (the audit trail has gaps). In this scenario, the primary failure is assignment parameters — the business type, local market scope, and budget constraints have been deprioritized by conversation momentum.

2. **Design the injection payload.** Write the exact text that will be injected on every student turn. Organise it into the three mandatory categories. Assignment parameters must include: business name, business type (family-owned bakery), geographic scope (local — the neighbourhood), budget range, and assignment constraints (recommendations the business could carry out). Rubric dimensions must include the 6 competencies with abbreviated scoring criteria. Integrity rules must include the hash chain status and audit anchor state.

3. **Calculate the token budget.** Count the tokens in the injection payload. Compare to the model's context window. Determine the conversation length at which the injection begins to crowd substantive content. State the maximum recommended session length in turns.

4. **Classify per-turn vs per-session.** From the full assignment brief, identify which elements belong in the per-turn injection (those the AI tends to lose) and which belong in the per-session load (those that remain salient without re-injection). Justify each classification.

5. **Test with a simulated 40-message conversation.** Describe a sequence of 40 student messages (topic exploration, strategy drafting, competitive analysis, financial projections, revision). At turns 10, 20, 30, and 40, predict what the AI's response would look like without anti-amnesia injection vs with it. The comparison must show specific constraint drift (e.g., "at turn 25 without injection, the AI recommends a social media campaign with a $50K budget — the bakery's total annual marketing budget is $3K").

Score: 2 points for correct diagnosis of which category is failing, 2 points for injection payload covering all three categories with appropriate specificity, 2 points for token budget calculation with a stated maximum turn count, 2 points for per-turn vs per-session classification with justification, 2 points for the simulated conversation showing specific constraint drift at checkpoints, minus 2 points if the injection payload includes answer content rather than constraint content.

## Common failure mode

The practitioner designs an injection payload that re-states the assignment topic ("You are helping a student develop a marketing strategy for a bakery") but omits the constraints ("family-owned, local market only, $3K annual budget, rubric requires evidence-based recommendations"). The topic is already reinforced by the student's messages — the student is talking about the bakery, so the AI knows the topic is bakery marketing. What the student's messages do NOT reinforce are the constraints: the budget limit, the geographic scope, the rubric dimensions, and the integrity markers. An injection that re-states the topic without the constraints wastes tokens on redundant information while leaving the actual drift vector unaddressed.

A second failure mode: the practitioner designs a payload that is too large — embedding the full case document, the complete rubric with all performance descriptors at all levels, and a verbose integrity statement. A 2000-token injection on every turn consumes 80,000 tokens over 40 turns if every copy stays in the history. With a 128K context window, that is 62% of the window consumed by injection alone, leaving only 38% for the system prompt, conversation history, and the model's reasoning. The fix is compression: abbreviate rubric dimensions to one line each (e.g., "R3: Evidence-based reasoning — claims supported by data, not speculation"), use shorthand for integrity markers (e.g., "AUDIT: chain valid, anchors synced"), and rely on the per-session context for the detailed material. The injection is a pointer that maintains salience, not a copy of the full context.

A third failure mode: treating all three categories as equally important at every conversation stage. As a suggestion: early in the session (say, turns 1-10), assignment parameters are most critical because the AI has not yet established the business context. Mid-session (turns 15-25), rubric dimensions become more critical because the student is producing work and the AI's feedback needs to be calibrated. Late session (turns 30+), integrity rules become critical because the audit trail must be sealed cleanly. The practitioner who allocates equal weight to all three categories at all stages misses the opportunity to vary emphasis — though all three must always be present, the level of detail can shift across the session.

## Related atoms

- SC-P-035 (configure full-constraint assessment — Spectrum Level 1) — the overall assessment design that the anti-amnesia injection protects. Level 1 defines the constraint envelope; anti-amnesia injection ensures the envelope persists throughout the session.
- SC-A-012 (CLAUDE.md as Layer 2 context) — the static knowledge that anti-amnesia supplements. CLAUDE.md is loaded once; anti-amnesia re-injects the high-drift elements every turn. Together they form the full context persistence strategy.
- SC-A-010 (token budget — baked vs external knowledge) — the cost dimension. Anti-amnesia injection is "baked" context that competes with conversation history for the context window. The practitioner must balance injection size against available reasoning space using the same token budget calculus.
- SC-P-024 (fallback permanence detection) — amnesia IS a fallback to generic behaviour. When the AI reverts from "family-owned bakery marketing" to "generic marketing strategy," the mechanism is the same as a codegen agent falling back from project-specific patterns to training-data defaults. Anti-amnesia injection is the COE-specific preventive measure.
- SC-P-016 (detect overcorrection) — an injection payload that is too aggressive can cause overcorrection: the AI becomes so fixated on the re-injected constraints that it ignores legitimate new directions the student introduces. The practitioner must calibrate injection strength to prevent both amnesia (too weak) and rigidity (too strong).
- SC-A-001 (codify with NOT-codified) — the institutional counterpart to per-session anti-amnesia. Codification preserves knowledge across sessions; anti-amnesia preserves knowledge within a session. Both serve CO Principle 1 (Institutional Knowledge Thesis) at different time scales.
