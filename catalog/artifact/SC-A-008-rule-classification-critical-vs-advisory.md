---
atom_id: SC-A-008
name: Rule classification — critical vs advisory
craft_layer: artifact
destination: co-codegen
craft_areas: [intervene-how]
applications: [COC]
spec_lineage:
  - CO §19 — Layer 3 — Guardrails
  - CO §5 — Deterministic Enforcement Over Probabilistic Compliance
  - CO §20 — Rule Classification
journal_evidence:
  - path: loom/journal/0049-DISCOVERY-coc-token-ablation-experiment.md
    polarity: POSITIVE
    quote: "Several rules we considered essential turned out to be model-native for Claude:\n- **Security basics**: Parameterized queries, bcrypt, env vars — all model-native\n- **Communication style**: PM summaries are naturally outcome-focused"
  - path: loom/journal/0040-DECISION-python-venv-enforcement.md
    polarity: POSITIVE
    quote: "All Python projects MUST use `.venv` at project root, managed by `uv`. Global Python is BLOCKED."
practice_modality: drill
status: verified
---

## The move

Classify every rule in the CC artifact set as either **critical** (must be enforced deterministically by a hook or script outside the context window) or **advisory** (acceptable as probabilistic instruction-following inside the context window). The classification is not a judgment of importance — it is a judgment of what happens when the model forgets. A critical rule is one where a single violation causes irreversible damage (data loss, security breach, broken CI). An advisory rule is one where occasional deviation is tolerable and correctable in review.

## When it fires

When authoring or auditing a rule set. Specifically: (a) when a new rule is added and its enforcement tier has not been declared, (b) when the token budget for always-loaded rules exceeds a threshold (>30K tokens is a practical pressure point), and (c) when a rule that was classified as advisory produces a violation pattern showing it should have been critical.

## What it serves

CO §20 (Rule Classification) requires that rules be classified as critical or advisory. CO §5 (Deterministic Enforcement) requires that critical rules be enforced by mechanisms outside the AI's context window. CO §19 (Layer 3 — Guardrails) provides the architectural slot for that enforcement. The classification is the decision that connects the rule to its enforcement mechanism — without it, all rules default to advisory (soft enforcement via rule files) and the guardrails layer is empty.

## Evidence walkthrough

- **loom-meta 0049** (POSITIVE) — The token ablation experiment empirically tested which rules the model follows without enforcement. The discovery that security basics, communication style, and path security were model-native for Claude shows where rule TEXT can be cut for Claude, because the model's training already covers it. It does not remove the need for a hook when one violation is irreversible. Rules where the model failed without enforcement (zero-tolerance, framework-first, independence) need their text in the context. The experiment's methodology — clean-room ablation in an empty git repo — is itself the drill for this atom.
- **loom-meta 0040** (POSITIVE) — Python venv enforcement was classified as critical and given a hook (`session-start.js` venv check). The rule does not just instruct — it detects missing `.venv` and warns. A warning is not yet a block, and a session-start hook in Claude Code cannot block (see CASE-15). To stop `pytest` with global Python, add a `PreToolUse` hook on the Bash tool. This is the pattern: the classification decision (critical) drove the enforcement mechanism (hook), not the other way around. Without the classification, the venv rule would have been another markdown file in `.claude/rules/` that the model might or might not follow.
  CASE-24 shows what happens without this classification: 146KB of external rules, about 36K tokens in every turn. When all rules are treated as always-loaded advisory instructions, the token budget grows without bound. Classification is the mechanism that decides which rules must be in context (advisory) and which can be moved to hooks (critical, no longer needing token budget).

## How to drill it

Give the practitioner 10 rules from a real CC artifact set (use the loom/kailash-py rule set). For each rule, the drill: (a) state the consequence of a single violation (irreversible or correctable?), (b) classify as critical or advisory, (c) for each critical rule, name the enforcement mechanism (hook, pre-commit, CI check, or session-start injection), and (d) estimate the token savings if all advisory rules are moved to on-demand loading. Score on whether the classification follows the consequence of one violation: a severe rule stays critical even when the model usually follows it. Use the ablation data from 0049 for the second decision: a model-native rule needs little or no text in the context; a non-model-native rule needs its text.

## Common failure mode

Practitioner classifies by importance rather than by failure consequence. A rule about code style feels important and gets classified as critical, consuming a hook slot and enforcement complexity. A rule about never committing secrets feels less urgent (it hasn't happened yet) and gets classified as advisory. The correct classification is the reverse: style drift is correctable in review (advisory), secret leakage is irreversible (critical). The test is not "how much do I care about this rule" but "what happens if the model ignores it once."

## Related atoms

Teaching sequence (rule-optimization cluster): **SC-P-002 → SC-P-016 → SC-A-008 (this) → SC-P-012 → SC-P-022**. Run ablation → detect overcorrection → classify rules → decide demote/strengthen → author for the weakest model.

- SC-P-002 (empirical model-vs-rule ablation) — the practitioner skill of running the ablation experiment that produces the classification data this atom consumes.
- SC-P-016 (detect overcorrection) — the prerequisite check: classification built on contaminated ablation data will misclassify rules in both directions.
- SC-P-012 (rule demotion judgment) — the immediate next move: classification is the input, demote-or-strengthen is the output.
- SC-P-022 (cross-model gap reading) — the multi-model extension: the hook decision stays the same across models, but the rule text must fit the weakest model.
- SC-A-003 (defense-in-depth codification) — critical rules require multiple enforcement mechanisms, which is the structural next move after a rule is classified critical.
- SC-A-009 (progressive disclosure architecture) — classification determines which level of the 4-level hierarchy a rule lands at; critical rules get hooks (outside the hierarchy), advisory rules get placed by relevance.
- SC-A-010 (token budget baked vs external) — token budget pressure is the trigger for classification work; classification is the lever that resolves the pressure.
- SC-B-018 (PDP/PEP separation) — for critical rules, PDP/PEP separation is the prerequisite for making "strict vs shadow" enforcement actionable.
