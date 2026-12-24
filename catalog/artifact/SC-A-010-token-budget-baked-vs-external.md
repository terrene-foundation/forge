---
atom_id: SC-A-010
name: Token budget — baked-in vs external boundary decision
craft_layer: artifact
destination: co-codegen
craft_areas: [institutional-memory]
applications: [COC]
spec_lineage:
  - CO §13 — Layer 2 — Context
  - CO §14 — Master Directive
  - CO §15 — Progressive Disclosure
journal_evidence:
  - path: loom/journal/0049-DISCOVERY-coc-token-ablation-experiment.md
    polarity: NEGATIVE
    quote: "COC artifacts consume ~48,000 tokens of always-in-context budget (rules: 37k, CLAUDE.md: 2.2k, agent/skill discovery: 8.5k). For Claude Code Pro users with constrained token budgets, this overhead significantly impacts usable conversation length."
practice_modality: case
status: verified
---

## The move

When the external-artifact philosophy (everything as markdown in `.claude/rules/`) puts more tokens into every turn than the budget threshold allows (~30K tokens for rules alone, or >15% of the context window), evaluate a hybrid architecture: bake universal core rules into a compiled prompt, keep project-specific rules as external files, and load domain-specific rules only for the files they concern. The decision is not "all baked" vs "all external" — it is which rules cross the boundary. Each rule is evaluated on three axes: (a) does it change between projects (external) or is it universal (bake candidate), (b) must the model see it in every session, or only for some files (scope it with `paths:`), and (c) does it need to be user-visible and editable (external) or is it the agent's core personality (bake candidate).

## When it fires

When the total external artifact token count crosses ~30K tokens/turn, or when compaction fires earlier than expected because system-prompt overhead leaves less room for conversation. The secondary trigger is discovering that rules for one kind of file are loaded in every session. Caching does not solve this: cached tokens cost less, but they still fill the context window. The tertiary trigger is building a custom agent binary (like `kz`) where baking is architecturally possible.

## What it serves

CO §13 (Layer 2 — Context) defines the institutional knowledge layer. The external-artifact model is one implementation of Layer 2 — it makes institutional knowledge visible, editable, and syncable. But CO §14 (Master Directive) says the master directive is loaded at the start of every session, and CO §15 (Progressive Disclosure) says minimum context by default. When the Layer 2 implementation produces 36K tokens of always-loaded context, it violates §15's minimum-by-default principle. The hybrid resolves the tension: universal directives are baked (satisfying §14's "always loaded", with one version for everyone), project-specific knowledge stays external (satisfying §13's "living documents" and §15's "on demand").

## Evidence walkthrough

- **loom-meta 0049** (NEGATIVE) — The entry measures the always-loaded artifacts of one real rule set: about 48,000 tokens, of which about 37,000 are rules. This is above the ~30K threshold in this atom. The entry names the effect that matters: less room for the conversation.

CASE-24 tells the story of the decision: keep everything external, bake everything, or build a hybrid. It also corrects a wrong first assumption about caching. The recommendation was the hybrid.

## How to drill it

Give the practitioner a list of 20+ external rules with a token count for each one (the full drill has such a list). The drill: (a) classify each rule as "bake" (universal, personality-level), "keep external" (user-editable, needed in most sessions), or "scope" (needed only for some files), (b) estimate the resulting token budget for each category, (c) say which move saves tokens and which move only changes who can edit the rule, and (d) calculate how much of the context window the rules use before and after. Score on whether the practitioner's boundary matches the three-axis test (project-variance, load-need, editability-need).

## Common failure mode

Two opposite failure modes. First: the practitioner bakes everything, producing a monolithic compiled prompt that cannot be updated without recompilation and cannot be inspected by users — this violates CO §13's requirement that institutional knowledge be living documents. Second: the practitioner refuses to bake anything, arguing that editability is always paramount — this accepts 36K tokens of rules in every turn as the price of transparency, although scoping would remove many of them. Both failures come from treating the boundary as a philosophical stance rather than a quantitative decision. The correction is the three-axis test: classify each rule individually, not the entire set as a bloc.

## Related atoms

- SC-A-008 (rule classification critical vs advisory) — the critical/advisory classification is complementary: critical rules that need deterministic enforcement often belong in hooks (neither baked nor external), while advisory rules are the population split between baked and external.
- SC-A-009 (progressive disclosure architecture) — the 4-level hierarchy is the external side of the boundary; the baked side is what sits below the hierarchy as compiled infrastructure.
- SC-A-012 (CLAUDE.md as Layer 2 context) — the master directive is the primary baked-in artifact; its size directly affects the token budget available for conversation.
- SC-P-022 (cross-model gap reading) — multi-model envelopes drive the variant architecture decision; weaker models need full rule sets where stronger models can ship compressed.
