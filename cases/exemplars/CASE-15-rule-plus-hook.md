---
case_id: CASE-15
source_path: loom/journal/0040-DECISION-python-venv-enforcement.md
title: "Rule Plus Hook"
atoms_served: [rule-plus-hook-combination, soft-to-hard-enforcement-escalation]
spec_concepts: [CO §5, CO §5.1, CO §5.2, CO §19]
craft_layer: artifact
recommended_use: teaching
destination: both
application: COC
---

# CASE-15: Rule Plus Hook

## 1. The Situation

Python projects across the Kailash ecosystem were using the machine's global Python interpreter for testing and development. Developers ran `pytest` or `python` directly, relying on whatever packages happened to be installed globally. Tests that passed locally with global Python could fail in CI, which used a clean environment with only the declared dependencies. The mismatch was invisible during development -- everything appeared to work -- and only surfaced as CI failures that were difficult to diagnose because the developer could not reproduce them locally.

No enforcement mechanism existed. There was an informal convention that projects should use virtual environments, but nothing prevented a developer (or an agent) from running global Python. The convention was known but not enforced.

## 2. The Trigger

The practitioner identified that the convention-to-enforcement gap was the root cause of recurring CI failures. The informal "use a venv" convention had been communicated but was routinely bypassed -- not out of malice but because the global Python path was the path of least resistance. The trigger was recognizing that a convention without enforcement is a suggestion, and suggestions do not prevent failures.

The attentional pattern is **enforcement-gap detection**: the practitioner looked at the gap between the stated policy ("use venv") and the actual behavior ("use whatever Python is on PATH") and asked what artifact combination would close the gap.

## 3. The Move

The move is **rule-plus-hook-combination**: the practitioner created two artifacts that work together to enforce the constraint at different points in the workflow.

First, a rule file (`loom/.claude/rules/python-environment.md`) was created as a global rule, path-scoped to `*.py`, `pyproject.toml`, and `tests/`. The rule states that all Python projects must use `.venv` at the project root managed by `uv`, that global Python is blocked, and that all Python operations must use `uv run`. The rule is the declarative component -- it tells agents what the constraint is and why it exists.

Second, a session-start hook was added to `loom/scripts/hooks/session-start.js` with a venv check block. The hook detects whether a `.venv` directory exists at the project root and warns when it is missing or stale. The hook is the runtime component -- it checks the constraint at the start of every session rather than relying on the agent to remember the rule.

The skill is in recognizing that neither artifact alone is sufficient. A rule without a hook relies on the agent reading and remembering the rule across all sessions. A hook without a rule enforces behavior without explaining the rationale, making it impossible for agents (or humans) to reason about exceptions. Together, the rule provides the "why" and the hook provides the "when."

## 4. The Outcome

The two artifacts together narrowed the enforcement gap. The rule ensures that any agent working with Python files knows the constraint exists and understands the rationale (CI reproducibility). The session-start hook ensures that the constraint is checked at the beginning of every session, so a stale or missing virtual environment is reported early. The journal notes that the hook currently warns rather than blocks (exit code 0 rather than exit code 2), leaving the open question of whether it should escalate to a hard block.

One fact matters for this question: a session-start hook in Claude Code cannot block. With exit code 2 the session still starts, and only the user sees the message ([hook documentation](https://code.claude.com/docs/en/hooks#exit-code-2-behavior-per-event)). A hard block needs a hook at another moment. For example, a `PreToolUse` hook on the Bash tool can stop a command such as `pytest` before it runs and ask for `uv run pytest`.

The decision was documented as a DECISION journal entry, capturing the rationale and the artifacts created. The journal's discussion section raises the escalation question explicitly: should the venv check block instead of warning? This is an example of the **soft-to-hard-enforcement-escalation** pattern -- start with a warning to validate the check does not produce false positives, then escalate to a block (here, in a `PreToolUse` hook) once confidence is established.

## 5. The Spec Connection

**CO §5 (Deterministic Enforcement)** states that critical constraints must be enforced automatically rather than relying on manual compliance. The global Python convention was a constraint without a guardrail -- it relied on developers and agents remembering to activate a virtual environment. The rule-plus-hook combination is a first step: the rule declares the constraint and the hook checks it automatically at session start. As long as the hook only warns, a developer or an agent can still run global Python.

**CO §5.1 (Hard Enforcement)** means that code outside the model's context checks the constraint, whether or not the agent remembers the rule. The hook runs in this way: it executes at the beginning of every session, also when the agent has not loaded the rule. But full hard enforcement also stops the violation, and this hook only warns. The escalation question above is the question of how to complete this step.

**CO §5.2 (Soft Enforcement)** means that a text states the constraint and the model is expected to follow it. The rule file is soft enforcement -- it does not block global Python but tells agents that global Python is not permitted and explains why. This often works because COC agents read rules as part of their context loading. It fails when an agent has not loaded the rule or does not follow it.

**CO §19 (Layer 3 -- Guardrails)** is the layer where enforcement lives. Before this decision, the convention "we should use venvs" was not in the layer at all: people knew it, but no artifact carried it. The rule file and the session-start hook move it into the layer. The case also shows that a constraint can be in Layer 3 and still be enforced only softly.

## 6. Discussion Questions

1. The hook currently warns when `.venv` is missing. A block would need a second hook that checks each command before it runs. What criteria would you use to decide when to escalate from warning to blocking? Is there a principled threshold (e.g., "after N sessions with zero false positives"), or should the escalation be a human decision?

2. The rule is path-scoped to `*.py`, `pyproject.toml`, and `tests/`. Claude Code loads such a rule only when it works with a matching file; `*.py` matches in every folder. What happens when the agent runs `pytest` before it has opened a matching file, or works only in a notebook (`.ipynb`)? Is the path scope too narrow, or does it correctly capture the enforcement boundary?

3. If you had only one artifact slot -- either a rule or a hook, but not both -- which would you choose for this constraint? What class of violations would each miss on its own?

4. The rule specifies `uv` as the package manager. If a project legitimately needs a different environment manager (e.g., `conda` for a data science project with native dependencies), how should the rule handle the exception? Should the exception live in the rule, in the hook, or in the project's own configuration?
