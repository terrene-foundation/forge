---
drill_id: DR-SC-B-012-FULL
source_atom: SC-B-012
difficulty: beginner
time_box_minutes: 15
---

# Automate Manifest-to-Filesystem Parity Check and Halt on Staleness

## Setup

The practitioner builds a small working directory. You need Bash and [uv](https://docs.astral.sh/uv/). Copy this block into a terminal. It creates the folder `manifest-drill`, with a `.claude/` directory and a manifest of 16 entries:

```bash
mkdir manifest-drill && cd manifest-drill
mkdir -p .claude/rules .claude/variants/{py,rs}/rules
for f in zero-tolerance security git communication testing agents \
         autonomous-execution cc-artifacts documentation journal; do
  touch ".claude/rules/$f.md"
done
touch .claude/variants/py/rules/{python-environment,connection-pool}.md
touch .claude/variants/rs/rules/trust-plane-security.md
for d in nexus-agent-reference kaizen-multi-provider dataflow-pool-patterns; do
  mkdir -p ".claude/variants/py/skills/$d" && touch ".claude/variants/py/skills/$d/SKILL.md"
done

cat > sync-manifest.yaml <<'EOF'
globals:
  rules:
    - zero-tolerance.md
    - security.md
    - git.md
    - communication.md
    - testing.md
    - agents.md
    - autonomous-execution.md
    - cc-artifacts.md
    - documentation.md
    - journal.md
    - framework-first.md # planted: this file does not exist

variants:
  py:
    rules:
      - python-environment.md
      - connection-pool.md
  rs:
    rules:
      - trust-plane-security.md

variant_only:
  py:
    skills:
      - nexus-agent-reference/
      - kaizen-multi-provider/
EOF
```

**Deliberately planted issues:**

1. **One orphan variant:** `variants/py/skills/dataflow-pool-patterns/` exists on disk but is NOT in the manifest. It will never be synced to any downstream template.
2. **One stale entry:** the manifest lists `framework-first.md` under `globals.rules`, but the file does not exist on disk.
3. **Three parity gaps:** `py` has two variant rules that `rs` does not have, and `rs` has one that `py` does not have. These gaps are legitimate. For example, Rust has a trust-plane crate, and Python implements it differently.

## Task

1. Write a bash or Python script that reads `sync-manifest.yaml` and compares it against the actual filesystem. The script must detect three classes of failure:
   - **Orphan files:** files on disk under `.claude/variants/` that have no corresponding manifest entry
   - **Stale entries:** manifest entries that point to files that do not exist on disk
   - **Parity gaps:** variant entries that exist for some targets but not all declared targets (report `variants:` only, not `variant_only:` which is intentionally single-target)
2. The script must exit with a non-zero exit code if orphans or stale entries are found. Parity gaps should be reported but NOT cause a non-zero exit.
3. Run the script against the provided directory. Verify that it correctly identifies:
   - 1 orphan: `variants/py/skills/dataflow-pool-patterns/`
   - 1 stale entry: `globals/rules/framework-first.md`
   - 3 parity gaps: `python-environment.md` and `connection-pool.md` exist in `py` but not `rs`; `trust-plane-security.md` exists in `rs` but not `py`
4. Explain why the script must exit non-zero on orphans and stale entries but not on parity gaps.

## Model Answer

**Script** (`check-manifest-parity.py`):

```python
import sys
from pathlib import Path

import yaml

BASE = Path(".claude")
manifest = yaml.safe_load(Path("sync-manifest.yaml").read_text())


def entries(section):
    """Return {target: {"rules/a.md", "skills/b", ...}} for one variant section."""
    return {
        target: {f"{kind}/{name.rstrip('/')}" for kind, names in kinds.items() for name in names}
        for target, kinds in (manifest.get(section) or {}).items()
    }


variants, variant_only = entries("variants"), entries("variant_only")

# 1. Orphans: on disk under variants/, but not in the manifest
orphans = []
for path in sorted(BASE.glob("variants/*/*/*")):
    target, entry = path.parts[-3], "/".join(path.parts[-2:])
    if entry not in variants.get(target, set()) | variant_only.get(target, set()):
        orphans.append(f"variants/{target}/{entry}")

# 2. Stale entries: in the manifest, but not on disk
wanted = {
    f"globals/{kind}/{name}": BASE / kind / name
    for kind, names in manifest["globals"].items()
    for name in names
}
for section in (variants, variant_only):
    for target, names in section.items():
        for entry in names:
            wanted[f"variants/{target}/{entry}"] = BASE / "variants" / target / entry
stale = sorted(label for label, path in wanted.items() if not path.exists())

# 3. Parity gaps: in `variants:` for one target, but not for another (report only)
gaps = [
    f"{entry} exists in {target} but not {other}"
    for target in variants
    for entry in sorted(variants[target])
    for other in variants
    if other != target and entry not in variants[other]
]

for title, found in (("Orphans", orphans), ("Stale entries", stale), ("Parity gaps", gaps)):
    print(f"--- {title}: {len(found)}")
    for item in found:
        print(f"  {item}")

if orphans or stale:
    print(f"FAIL: {len(orphans) + len(stale)} orphan/stale issues found. Halting.")
    sys.exit(1)
print("PASS: 0 orphans, 0 stale entries.")
```

Run it inside `manifest-drill`. The option `--with pyyaml` gives the script the YAML reader:

```bash
uv run --no-project --with pyyaml python check-manifest-parity.py
```

**Expected output** (exit code 1):

```
--- Orphans: 1
  variants/py/skills/dataflow-pool-patterns
--- Stale entries: 1
  globals/rules/framework-first.md
--- Parity gaps: 3
  rules/connection-pool.md exists in py but not rs
  rules/python-environment.md exists in py but not rs
  rules/trust-plane-security.md exists in rs but not py
FAIL: 2 orphan/stale issues found. Halting.
```

**Why exit non-zero on orphans/stale but not parity gaps:** Orphans and stale entries are bugs -- they mean the manifest and filesystem disagree about what exists. A sync running against a stale manifest will either error (file not found) or silently lose content (orphans never distributed). Parity gaps are expected design decisions -- Rust has `trust-plane-security.md` because Rust has a trust-plane crate; Python does not need it. Halting on parity gaps would make the script unusable in any repo with intentional language-specific content. The real script (journal 0029) found 91 parity gaps on first run, all pre-existing by design.

## Scoring

| Criterion                               | Points |
| --------------------------------------- | ------ |
| Three-class detection                   | 2      |
| Correct exit behaviour                  | 2      |
| Orphan detected                         | 2      |
| Stale entry detected                    | 2      |
| variant_only excluded from parity check | 2      |
| **Total**                               | **10** |

Give the points for a criterion only if the answer passes it. The list explains when it passes:

1. **Three-class detection** (pass/fail): The script must detect all three classes (orphans, stale, parity gaps) as separate categories. A script that only checks for stale entries, or that conflates orphans with parity gaps, is incomplete.
2. **Correct exit behaviour** (pass/fail): Exit non-zero on orphans or stale entries. Exit zero when only parity gaps are found. A script that exits zero on all findings (advisory-only) defeats the purpose -- the sync runs anyway from a broken manifest.
3. **Orphan detected** (pass/fail): The script correctly identifies `variants/py/skills/dataflow-pool-patterns/` as an orphan.
4. **Stale entry detected** (pass/fail): The script correctly identifies `globals/rules/framework-first.md` as stale.
5. **variant_only excluded from parity check** (pass/fail): The script does not report `nexus-agent-reference/` or `kaizen-multi-provider/` as parity gaps, because `variant_only` entries are intentionally single-target.

## Common Mistakes

1. **Making the check advisory-only.** The practitioner writes the parity check but has it print warnings and exit 0 regardless of findings. The sync runs anyway, distributing from a stale manifest. Journal 0028 documents the real cost: 3 orphan py skills were invisible to `/sync` since their creation, meaning downstream templates were missing content. The fix is making the exit code non-zero so the check is a hard gate, not a suggestion.

2. **Not distinguishing `variants:` from `variant_only:`.** The practitioner treats all variant entries the same. But `variant_only:` entries are intentionally single-target -- they exist in one language and have no global equivalent. Flagging them as parity gaps produces a flood of false positives. The real script (journal 0029) parsed both sections separately.

3. **Checking only file existence, not directory existence.** Variant entries can be directories (skill directories like `nexus-agent-reference/`), not just files. A script that uses `test -f` for everything will miss orphan directories and false-positive on manifest entries that point to directories.

## Extensions

1. **Wire into pre-sync gate.** Integrate the parity check into the `/sync` command as a pre-flight step. The sync command must call the check script before proceeding and abort if it exits non-zero. Test by introducing an orphan variant and verifying that `/sync` refuses to run until the orphan is resolved. This tests whether the practitioner can wire an automated check into an existing workflow, not just write a standalone script.

2. **Baseline file for expected parity gaps.** The 91 parity gaps from journal 0029 are all expected. Add a `parity-baseline.txt` file that lists known-acceptable gaps. Modify the script to report only NEW parity gaps (gaps not in the baseline). This reduces noise while preserving the ability to detect new gaps introduced by a `/codify` session.

3. **Cross-repo manifest check.** Extend the script to check that the manifest entries are consistent across multiple target repos (py template, rs template, rb template). An entry marked as `global` must exist in all three templates after `/sync`. An entry marked `variant:py` must exist only in the py template. This tests the end-to-end sync integrity, not just the source manifest's internal consistency.
