---
case_id: CASE-24
source_path: loom/kaizen-cli-rs/workspaces/claude-code-analysis/journal/0011-TRADE-OFF-external-artifacts-vs-baked-in.md
title: "146KB of Rules at 36K Tokens Per Turn"
atoms_served: [token-budget-analysis, external-vs-baked-tradeoff]
spec_concepts: [CO §13, CO §14, CO §15, CO §5]
craft_layer: artifact
recommended_use: discussion
destination: both
application: COC
---

# CASE-24: 146KB of Rules at 36K Tokens Per Turn

## 1. The Situation

The Kailash COC artifact suite had grown over months of development. Rules on zero-tolerance, autonomous execution, communication style, agent orchestration, independence, git workflow, security, framework-first, and more than 20 other topics were separate markdown files in `.claude/rules/`. Each file was well written and addressed a real concern. The rule files alone had a total size of 146KB. Agents, skills, and guides came on top.

Every rule was loaded in every session. None was limited to certain files.

At the same time, the team was building its own agent program, `kz`. In their own program they could choose where a rule lives: in a markdown file that users can edit, or compiled into the program.

## 2. The Trigger

The practitioner counted tokens instead of files. The 146KB of rules were about 36,561 tokens. All of them were part of every turn.

- In a context window of 200,000 tokens, the rules took about 18% before the user typed the first message.
- When the window is full, the conversation is compacted: older messages are replaced by a summary. The more space the rules take, the earlier this happens, and the earlier the agent loses details.

The attentional skill is **token-budget-analysis**: turn file sizes into token counts, and then into consequences for the work.

## 3. The Move

The move is **external-vs-baked-tradeoff** analysis. The practitioner did not only report "our rules are too big". They compared three options:

- **Option A: keep everything external.** Easy to update, and users can read every rule. All 36K tokens stay in every turn.
- **Option B: compile everything into the program.** One version for all users. But users can no longer see or change a rule, and every change needs a new release.
- **Option C: hybrid.** Compile the few core rules that are the same for every project. Keep project rules in external files. Load skills, agents, and specialised rules only when they are needed.

**A first assumption was wrong.** The first analysis assumed that compiled rules are cached and cost nothing after the first turn, and that external rules are never cached. The public documentation of Claude Code describes it differently. CLAUDE.md and rules without a file scope are cached too, because they do not change during a session. And a cached token is cheaper, but it is not free. It also takes the same space in the context window as any other token ([prompt caching in Claude Code](https://code.claude.com/docs/en/prompt-caching)).

An example shows how much this matters. It uses prices of 24 December 2026 for one model, Claude Sonnet 5.6: $2.00 per million input tokens, $2.50 for a cache write, and $0.10 for a cache read. Prices change, so check [the current price page](https://platform.claude.com/docs/en/about-claude/pricing).

| 36,561 rule tokens in a session of 20 turns | Calculation                     | Cost      |
| ------------------------------------------- | ------------------------------- | --------- |
| Without a cache                             | 20 × 36,561 × $2.00 / 1,000,000 | $1.46     |
| With a cache: first turn                    | 36,561 × $2.50 / 1,000,000      | $0.09     |
| With a cache: 19 later turns                | 19 × 36,561 × $0.10 / 1,000,000 | $0.07     |
| **With a cache: total**                     |                                 | **$0.16** |

So the main cost is not money. It is space in the context window. Moving a rule into the program does not save this space. Only three things save it: remove a rule, shorten it, or load it only when it is needed.

## 4. The Outcome

The recommendation was Option C. Core directives, zero-tolerance, and communication style go into the program. The project's CLAUDE.md stays external. Agent definitions and skills stay external and load on demand.

The corrected view of caching keeps this recommendation but changes the reason for it. Compiling rules gives control: every user has the same core rules. Loading on demand gives space.

Two open problems remained. First, a person must decide which rules really matter and which only repeat others. Second, the `/sync` command updates markdown files. It cannot update rules inside a program, so these rules need another way to stay aligned.

## 5. The Spec Connection

**CO §13 (Layer 2 -- Context)** defines the institutional-knowledge layer as the persistent context that the agent carries across turns. The 146KB rule suite is Layer 2 content. But §13 does not say "load everything always" -- it says the context layer provides what the agent needs. When the rules take a large part of the window before work begins, the agent has the knowledge but less room to apply it. Layer 2 design must count the space that context takes, not only its content.

**CO §14 (Master Directive)** defines the top-level instruction that governs agent behavior. Here the master directive was spread over 20+ files that overlap (zero-tolerance, no-stubs, and agents rules all restate "fix what you find"). §14 implies that the master directive should be coherent and non-redundant. Fragments that repeat each other are a design problem, not only a token cost.

**CO §15 (Progressive Disclosure)** requires that information be loaded on demand based on context rather than all at once. The rule files did not do this: every rule was loaded on every turn, relevant or not. In Claude Code, a rule file can carry a `paths:` field, and then it loads only when the agent works with matching files.

**CO §5 (Deterministic Enforcement)** requires that enforcement mechanisms produce consistent results. When rules fill the window, compaction comes earlier, and earlier instructions from the conversation can be lost. Rules that are "always loaded" can in this way cause the agent to forget what it was asked to do. The enforcement mechanism (rules) must not weaken the enforcement target (agent behavior).

## 6. Discussion Questions

1. In the hybrid, core rules are compiled into the program, so they can no longer be updated by editing markdown files and running `/sync`. What governance mechanism replaces `/sync` for these rules? Is more control worth slower updates?

2. If you had to reduce the 146KB rule suite to one tenth of its size, which rules would you keep, which would you merge, and which would you drop? What principle distinguishes a rule that must always be loaded from one that can be loaded on demand?

3. Many rules overlap ("fix what you find" appears in zero-tolerance, no-stubs, and agents rules). Is redundancy in rules always a cost, or does it make the agent more likely to follow a directive? How would you test whether removing redundancy reduces compliance?

4. The first analysis was wrong about caching, but its recommendation was still useful. What if nobody had checked the assumption? Which decision could have gone wrong, and how would you find such an assumption earlier?
