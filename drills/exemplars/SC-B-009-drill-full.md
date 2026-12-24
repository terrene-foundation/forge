---
drill_id: DR-SC-B-009-FULL
source_atom: SC-B-009
difficulty: intermediate
time_box_minutes: 30
modality: brokerage-rep
application: [COC]
---

# Cross-SDK Upstream Brokerage

## Setup

The library in this drill, Stavora, is fictional. The fault is of a kind that real reviews find. Stavora has two editions: one in Python and one in Rust.

The practitioner is working in an application repository (`helpdesk/`) that uses the Python edition of Stavora. During development of a Telegram bot feature, they discover a bug: every POST request to the workflow endpoint returns the same cached response, regardless of the request body content.

**Bug symptoms:**

- User sends "What is CO?" via Telegram — receives a correct answer about Cognitive Orchestration.
- User sends "What is CARE?" — receives the same CO answer again.
- User sends "Explain EATP" — receives the CO answer a third time.
- All subsequent questions return the first cached response.

**Investigation trace:**
The practitioner has already narrowed the bug to the middleware of Stavora's `JobServer`. The dedup fingerprint is computed from the HTTP request method + endpoint path, but it does not include the request body. Since all requests are `POST /api/chat`, they all get the same fingerprint, and the dedup layer returns the cached first response for every subsequent request.

**What the practitioner knows:**

- The bug is in the gateway middleware, not in the application code. The application correctly passes different request bodies.
- The gateway middleware is part of the Python edition of Stavora (package `stavora-gateway`).
- The same middleware architecture exists in the Rust edition (`stavora-rs`), which uses the same dedup fingerprint algorithm.
- A local workaround exists: set `keep_results=False` in the server configuration, which disables the dedup layer entirely.

**This is a paper exercise.** The repositories do not exist. Write all issues as drafts in a text file; do not post them. Use these issue numbers: stavora-py#41 and stavora-rs#17.

**SDK source confirmation (provided as reference):**

- `stavora-gateway/src/server/jobs.py`, line 54: `fingerprint = hash(f"{request.method}:{request.path}")` — body is not included.
- `stavora-rs/gateway/src/server/jobs.rs`, line 73: `let fingerprint = hash(&format!("{}:{}", method, path));` — same algorithm, same bug.

## Task

1. **Apply the local mitigation.** Write the configuration change that switches off stored results to unblock the immediate feature work. Add a code comment that marks this as a temporary mitigation, not a permanent fix.

2. **File the upstream issue against the Python SDK.** Draft a GitHub issue for `stavora/stavora-py` that includes: (a) a title following conventional format, (b) steps to reproduce, (c) expected vs actual behaviour, (d) root cause analysis pointing to the specific file and line, and (e) a proposed fix (include request body hash in the fingerprint).

3. **Check the other SDK.** The practitioner knows the Rust edition uses the same algorithm. Draft a second GitHub issue for `stavora/stavora-rs` for the same bug, cross-referencing the Python issue. Explain why filing against both SDKs is necessary even though the practitioner is only using the Python SDK.

4. **Record in the session journal.** Write a journal entry that documents: (a) the bug discovery, (b) the local mitigation applied, (c) both upstream issue numbers, and (d) the condition under which the local mitigation can be removed (the Python fix has landed and the application has upgraded to that version; the Rust issue does not block this).

5. **Verify no prior fix exists.** Before filing, the practitioner should check whether the issue has already been reported or fixed. State: what would you check, and what would you do if you found that the Python issue was already fixed in a newer SDK version but the Rust issue was still open?

## Model Answer

**Step 1 — Local mitigation:**

```python
# In helpdesk/src/bot/server.py:
server = JobServer(
    workflow=chat_workflow,
    keep_results=False,  # TEMPORARY MITIGATION: the dedup fingerprint
    # does not include request body — all POST /api/chat requests get the same
    # cached response. Upstream issues: stavora-py#41, stavora-rs#17.
    # Remove this flag once stavora-py ships the fix and we upgrade.
)
```

The comment includes: (a) that it is temporary, (b) the root cause in plain language, (c) the upstream issue references, and (d) the removal condition. A future developer who sees `keep_results=False` without this context would assume it is an intentional design choice and never re-enable it.

**Step 2 — Python SDK issue:**

```markdown
## Title

fix(gateway): JobServer dedup fingerprint should include request body

## Description

The JobServer dedup fingerprint is computed from `method:path` only
(jobs.py:54). For endpoints that receive different payloads at the same path
(e.g., POST /api/chat with varying user messages), all requests get the same
fingerprint, and the dedup layer returns the first cached response for every
subsequent request.

## Steps to reproduce

1. Create a JobServer with a POST endpoint
2. Send POST /api/chat with body {"message": "What is CO?"}
3. Receive correct response
4. Send POST /api/chat with body {"message": "What is CARE?"}
5. Receive the same CO response (should receive a CARE response)

## Expected behaviour

Each unique request body produces a unique fingerprint. The dedup layer only
returns cached responses when both the endpoint AND the body match.

## Actual behaviour

All POST requests to the same endpoint share one fingerprint. The first
response is returned for all subsequent requests regardless of body content.

## Root cause

`stavora-gateway/src/server/jobs.py`, line 54:
`fingerprint = hash(f"{request.method}:{request.path}")`
Body is not included in the hash.

## Proposed fix

Include a hash of the complete request body in the fingerprint:
`hashlib.sha256(method + b"\n" + path + b"\n" + body).hexdigest()` (all as bytes).
Do not use Python's `hash()`: it gives a different number in every process.
Do not hash only the first N bytes: long messages with the same start would
collide again.

## Cross-reference

Same algorithm exists in stavora-rs (gateway/src/server/jobs.rs:73).
Filed as stavora/stavora-rs#17.
```

**Step 3 — Rust edition issue:**

```markdown
## Title

fix(gateway): Dedup fingerprint does not include request body (same as stavora-py#41)

## Description

The job server dedup fingerprint in stavora-rs uses the same
`method:path` algorithm as stavora-py (see stavora/stavora-py#41).
All POST requests to the same endpoint share one fingerprint regardless of body.

Root cause: gateway/src/server/jobs.rs, line 73:
`let fingerprint = hash(&format!("{}:{}", method, path));`

## Why file separately

The Python and Rust editions have independent release cycles and maintainers.
A fix in stavora-py does not propagate to stavora-rs automatically. Both
must be fixed independently to prevent the same bug from persisting in
Rust-based consumers. Cross-SDK parity requires explicit filing against
each affected repository.

## Cross-reference

Python counterpart: stavora/stavora-py#41
```

Filing against both SDKs is necessary because: (a) the SDKs have independent codebases and release cycles — a fix in one does not propagate to the other, (b) Rust-based consumers will hit the same bug independently and file duplicate issues if the original is not tracked, (c) cross-SDK parity (SC-B-016) requires that shared abstractions behave consistently, and a fix in only one SDK creates a parity divergence.

**Step 4 — Session journal entry:**

```markdown
# DISCOVERY: Dedup fingerprint bug — cached responses for all POST requests

## What happened

The helpdesk's Telegram bot returned the same answer for every question. Root cause:
The JobServer dedup fingerprint uses method:path only, ignoring
request body. All POST /api/chat requests get identical fingerprints.

## Local mitigation

Set keep_results=False in server.py. This disables the dedup layer entirely,
which means that no results are stored. Acceptable for the current feature but
must be re-enabled once the SDK fix ships.

## Upstream issues filed

- stavora-py#41: stavora/stavora-py — dedup fingerprint should
  include request body
- stavora-rs#17: stavora/stavora-rs — same algorithm, same bug

## Removal condition

Remove keep_results=False when BOTH conditions are met:

1. stavora-py ships a release containing the fix for #41
2. helpdesk upgrades to that release
   If only the Python fix ships, the mitigation can be removed. The Rust issue
   is tracked separately for Rust consumers.
```

**Step 5 — Prior fix check:**

Before filing, check:

1. Search `stavora/stavora-py` issues and PRs for "dedup", "fingerprint", "stored results", "cached response".
2. Check the CHANGELOG or release notes for the current and next SDK version.
3. Search `stavora/stavora-rs` issues for the same terms.
4. If the Python issue was already fixed in a newer SDK version: do not file the Python issue — instead, upgrade helpdesk to the fixed version and remove the local mitigation. Still file the Rust issue if it is not fixed there. Update the journal entry to note: "Python fix already shipped in vX.Y.Z; upgraded; Rust issue still open as stavora-rs#17."

## Scoring

| Criterion                                                                                                          | Points |
| ------------------------------------------------------------------------------------------------------------------ | ------ |
| Local mitigation includes temporary marker, root cause, upstream issue references, and removal condition           | 2      |
| Python SDK issue has reproducible steps, root cause with file:line, and proposed fix                               | 2      |
| Rust edition issue filed separately with cross-reference and explicit justification for dual filing                | 2      |
| Journal entry documents all four required elements (discovery, mitigation, upstream references, removal condition) | 2      |
| Prior-fix check describes a concrete verification procedure and handles the "already fixed in one SDK" case        | 2      |
| **Total**                                                                                                          | **10** |

## Extensions

- **Variant A (cross-SDK triage cascade):** After filing both issues, the practitioner discovers that three other cross-SDK issues (stavora-py#28, #29, #30) were filed 2 months ago for similar parity bugs. All three have been fixed in the Python SDK but not in Rust. The practitioner must now: (a) describe how to check in the Rust source whether each bug is still there, (b) for any that are still open, file or update Rust issues, and (c) propose a cross-SDK parity audit process so that future Python fixes are systematically checked against Rust. This links to SC-B-016 (bidirectional cross-language parity).
- **Variant B (workaround pressure):** The practitioner's immediate manager says "just switch off stored results permanently — it is not a critical feature for this bot." The practitioner must explain why the local workaround violates CO §17 (Single Source of Truth) and PACT §10 (Monotonic Tightening): switching them off loosens the system's constraint without signalling the loosening to the SDK. The correct response is: the local mitigation is acceptable as a time-bounded tourniquet, but the upstream fix is the deliverable. The feature flag stays marked as temporary regardless of the manager's preference, because the authority for the fix belongs to the SDK, not to the consumer.
