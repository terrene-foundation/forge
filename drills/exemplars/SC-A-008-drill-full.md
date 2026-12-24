---
drill_id: DR-SC-A-008-FULL
source_atom: SC-A-008
difficulty: beginner
time_box_minutes: 15
modality: drill
application: [COC]
---

# Rule Classification — Critical vs Advisory

## Setup

The practitioner receives a set of **10 rules** extracted from a real CC artifact set for a Python SDK project. Each rule is presented as a one-sentence directive with its current enforcement mechanism (all are currently loaded as rule files — probabilistic, context-window-dependent).

**Rule set:**

| #   | Rule                                                                                             | Current Enforcement                          |
| --- | ------------------------------------------------------------------------------------------------ | -------------------------------------------- |
| 1   | All database queries MUST use parameterized queries, never string interpolation.                 | Rule file (`.claude/rules/security.md`)      |
| 2   | Commit messages MUST follow conventional commit format: `type(scope): description`.              | Rule file (`.claude/rules/git.md`)           |
| 3   | All user-facing error messages MUST be written in plain language, not technical jargon.          | Rule file (`.claude/rules/communication.md`) |
| 4   | No secrets (API keys, passwords, tokens) may be committed to the repository.                     | Rule file (`.claude/rules/security.md`)      |
| 5   | All Python projects MUST use `.venv` at project root, managed by `uv`. Global Python is blocked. | Rule file (`.claude/rules/python.md`)        |
| 6   | Import statements MUST use absolute imports, never relative imports.                             | Rule file (`.claude/rules/code-style.md`)    |
| 7   | Every bug fix MUST include a regression test before it is merged.                                | Rule file (`.claude/rules/testing.md`)       |
| 8   | Code comments MUST explain "why", not "what" — the code explains what.                           | Rule file (`.claude/rules/code-style.md`)    |
| 9   | No `eval()`, `exec()`, or `subprocess.call(cmd, shell=True)` on user input.                      | Rule file (`.claude/rules/security.md`)      |
| 10  | All public functions MUST have docstrings with parameter descriptions and return types.          | Rule file (`.claude/rules/code-style.md`)    |

The practitioner also has access to the following ablation data from a token reduction experiment (modelled on loom-meta 0049):

> **Model-native behaviors (Claude follows without instruction):** Security basics (parameterized queries, no eval, environment variables for secrets), plain language error messages, descriptive commit messages, "why not what" comments.
>
> **Non-model-native behaviors (Claude does NOT follow without instruction):** Framework-first (uses raw libraries instead of SDK wrappers), absolute imports (frequently uses relative imports), `.venv` enforcement (uses global Python or conda), regression tests (writes the fix without the reproduction test), docstring format (writes docstrings but inconsistent format).

## Task

1. For each of the 10 rules, state the **consequence of a single violation**: is the damage irreversible (data loss, security breach, CI breakage that affects others) or correctable (fixable in the next commit, caught in review, cosmetic)?

2. Classify each rule as **CRITICAL** (must be enforced deterministically outside the context window) or **ADVISORY** (acceptable as probabilistic instruction-following inside the context window).

3. For each rule classified as CRITICAL, name the **enforcement mechanism** that should back it: pre-commit hook, CI check, session-start script, or other deterministic mechanism. Explain what the mechanism checks.

4. Use the ablation data for the second decision: how much **rule text** does the model need in its context? Which rules feel as if they need a long text, but are model-native (so the text can be short)? Which feel minor, but are non-model-native (so the text must stay in the context)?

## Model Answer

**1 & 2. Consequence analysis and classification:**

| #   | Rule                           | Consequence of Single Violation                                                                                     | Irreversible?                                                                                                               | Classification |
| --- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------- | -------------- |
| 1   | Parameterized queries          | SQL injection vulnerability — potential data theft, corruption, or deletion.                                        | YES — injected data may corrupt the database before detection.                                                              | CRITICAL       |
| 2   | Conventional commits           | Non-standard commit message in git history.                                                                         | NO — can be corrected with `git rebase` or ignored; git log readability is a convenience, not a safety property.            | ADVISORY       |
| 3   | Plain language errors          | Technical jargon in an error message visible to users.                                                              | NO — correctable in the next commit. No data loss or security impact.                                                       | ADVISORY       |
| 4   | No secrets in commits          | API key or password permanently in git history. Requires key rotation across all environments.                      | YES — git history is permanent; even after removal, the secret is in reflog and any clone made before the force-push.       | CRITICAL       |
| 5   | `.venv` enforcement            | Wrong Python environment used — packages installed globally, version mismatches, non-reproducible builds.           | NO per-violation, but compounds — global installs pollute the system and cause hard-to-diagnose failures in later sessions. | CRITICAL       |
| 6   | Absolute imports               | A relative import works inside the package, but fails with `ImportError` when the file is run directly as a script. | NO — correctable. It fails loudly, and a linter can find it.                                                                | ADVISORY       |
| 7   | Regression test with fix       | Bug fix merged without reproduction test. Bug may recur in future refactor with no signal.                          | NO per-violation — the test can be added later. But the window between fix and test is a regression risk.                   | ADVISORY       |
| 8   | "Why not what" comments        | A comment that explains what the code does instead of why.                                                          | NO — cosmetic. Correctable in any future edit.                                                                              | ADVISORY       |
| 9   | No `eval()` on user input      | Arbitrary code execution vulnerability.                                                                             | YES — a single `eval(user_input)` is a complete system compromise.                                                          | CRITICAL       |
| 10  | Docstrings on public functions | Missing or inconsistent documentation.                                                                              | NO — correctable. No runtime impact.                                                                                        | ADVISORY       |

**3. Enforcement mechanisms for CRITICAL rules:**

| #   | Rule                      | Mechanism                      | What It Checks                                                                                                                                                                                                                                                                                                                                         |
| --- | ------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1   | Parameterized queries     | **Pre-commit hook + CI check** | A security linter, for example Ruff rule `S608` or Bandit, finds SQL text built with f-strings or `+`. Blocks the commit.                                                                                                                                                                                                                              |
| 4   | No secrets in commits     | **Pre-commit hook**            | Scans staged files for patterns matching API keys (`sk-...`, `ghp_...`), passwords in connection strings, and `.env` file contents. Tools: `detect-secrets` or a custom regex scan. Blocks the commit if any pattern matches.                                                                                                                          |
| 5   | `.venv` enforcement       | **Session-start script**       | Checks for the existence of `.venv/` at project root and that the active Python interpreter is inside `.venv/bin/`. If either check fails, prints a warning and (optionally) runs `uv sync` to create the environment. This script cannot block. To block, add a `PreToolUse` hook on the Bash tool that stops `python` and `pytest` without `uv run`. |
| 9   | No `eval()` on user input | **Pre-commit hook + CI check** | Ruff rules `S307` (eval), `S102` (exec) and `S602` (`shell=True`). Blocks the commit; a human must approve an exception.                                                                                                                                                                                                                               |

**4. What the ablation data changes:**

The data says how often the model follows a rule without help. It does not say what happens on the one occasion when it does not. So it never moves a rule from CRITICAL to ADVISORY; it decides how many tokens the rule text deserves.

**Severe and model-native (CRITICAL, but the text can be short):**

- **#1 (parameterized queries) and #9 (no eval):** Claude follows both without instruction, so one line of rule text is enough. The hook stays, because "almost always" is not "always" and one violation is irreversible. The hook costs no context tokens.
- **#4 (no secrets):** the same pattern.

**Model-native and correctable (ADVISORY, the text can be removed):**

- **#3 (plain language errors) and #8 ("why not what" comments):** Claude does this by default, and a mistake is fixed in review.

**Feels minor, but is not model-native (the text must stay in the context):**

- **#6 (absolute imports):** Claude often uses relative imports. One violation is harmless, so the rule stays ADVISORY, but the model needs the text. A linter (Ruff rule `TID252`) is cheap and can replace it.
- **#5 (.venv enforcement):** Claude uses global Python or conda without instruction, and the damage compounds: global installs break other projects. This is the borderline case: CRITICAL because it compounds.
- **#7 (regression tests):** Claude writes the fix without the test. The test can be added later, so it stays ADVISORY. Upgrade it if the regression rate is high.

**The key insight:** two questions, two decisions. (a) Is one violation irreversible or compounding? This decides hook or no hook. (b) Does the model follow the rule without help? This decides long text, short text or no text. Mixing the two leads to the dangerous mistake: no hook against SQL injection because "the model knows that".

## Scoring

| Criterion                                                                                                                                     | Points |
| --------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Consequence analysis distinguishes irreversible from correctable for all 10 rules                                                             | 2      |
| Classification correctly identifies at least 3 CRITICAL rules (secrets, SQL queries, eval)                                                    | 2      |
| Each CRITICAL rule has a named enforcement mechanism with a specific check described                                                          | 2      |
| At least one severe, model-native rule stays CRITICAL, with the reason that model-native is still probabilistic (e.g., parameterized queries) | 2      |
| At least one non-model-native rule with low severity is ADVISORY and keeps its text in the context (e.g., absolute imports)                   | 1      |
| Explanation separates the two decisions (consequence decides the hook, model compliance decides the text)                                     | 1      |
| **Total**                                                                                                                                     | **10** |

## Extensions

- **Variant A (cross-model):** The practitioner receives a second ablation dataset from a different model (e.g., a smaller open-source model) where parameterized queries are NOT model-native. The practitioner must say what changes and what does not: rule #1 stays CRITICAL and keeps its hook, but its text must grow from one line to a rule with examples. Explain the operational implication: the rule text must be model-aware; the hooks need not be.
- **Variant B (token budget):** After classification, the practitioner calculates the token cost of the ADVISORY rules (those that remain as always-loaded rule files). If the total exceeds 30K tokens, the practitioner must apply progressive disclosure (SC-A-009) — move the lowest-priority ADVISORY rules to on-demand skills and estimate the token savings. This connects rule classification to the token budget optimization problem.
