---
drill_id: DR-SC-P-010-FULL
source_atom: SC-P-010
difficulty: beginner
time_box_minutes: 15
modality: drill
application: [COC]
---

# Red Team CI, Auth, and Release Processes for Timing-Dependent Failures

## Setup

The two Rust components (2 and 3) belong to Stavora, a fictional library. The faults are of a kind that real reviews find.

The practitioner receives descriptions of three system components. Each description includes a code sketch and a one-line summary of the component's purpose. Each component contains a timing bug that is invisible to logical review — the code produces correct outputs but has a timing-dependent failure mode.

**Component 1 — Multi-Package Release Pipeline:**

```yaml
# .github/workflows/publish.yml
name: Publish to PyPI
on:
  push:
    tags: ["core-v*", "dataflow-v*", "kaizen-v*", "nexus-v*"]

jobs:
  publish:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - run: echo "PKG=${GITHUB_REF_NAME%%-v*}" >> "$GITHUB_ENV" # core-v2.3.0 -> core
      - run: pip install build twine && python -m build "packages/$PKG"
      - run: twine upload packages/$PKG/dist/* # the PyPI login is left out here
```

Release process (documented in RELEASING.md):

```bash
# Tag all four packages and push them together
git tag -a core-v2.3.0 -m "Release core 2.3.0"
git tag -a dataflow-v1.3.0 -m "Release dataflow 1.3.0"
git tag -a kaizen-v0.6.0 -m "Release kaizen 0.6.0"
git tag -a nexus-v1.1.0 -m "Release nexus 1.1.0"
git push --tags  # pushes all four tags in one operation
```

**Component 2 — API Key Validation Middleware:**

```rust
pub struct KeyList {
    stored_keys: Vec<HashedKey>,
}

impl KeyList {
    pub fn accepts(&self, candidate: &str) -> bool {
        let candidate_hash = hash_key(candidate);
        self.stored_keys
            .iter()
            .any(|stored| constant_time_eq(&candidate_hash, &stored.hash))
    }
}
```

Summary: "Each comparison uses constant-time equality. The middleware is safe against timing attacks."

**Component 3 — Sync Transaction Wrapper:**

```rust
pub struct BlockingTransaction {
    inner: AsyncTransaction,
}

impl Drop for BlockingTransaction {
    fn drop(&mut self) {
        if !self.inner.is_committed() {
            // Roll back uncommitted transaction on drop
            if let Ok(handle) = tokio::runtime::Handle::try_current() {
                handle.block_on(self.inner.rollback());
            }
        }
    }
}
```

Summary: "RAII pattern ensures uncommitted transactions are rolled back when the wrapper goes out of scope."

## Task

1. For each component, identify the **timing assumption** — the implicit assumption about temporal ordering or duration that the code depends on for correctness.
2. For each component, construct a **concrete failure scenario** — a specific sequence of events or attacker behaviour that violates the timing assumption and produces an observable failure.
3. For each component, propose a **fix** that eliminates the timing dependency rather than mitigating the symptom.
4. For each fix, describe **how to verify** that the fix works — what test or observation would confirm the timing dependency is eliminated?

## Model Answer

**Component 1 — Multi-Package Release Pipeline:**

**Timing assumption:** Tags that are pushed together behave like tags that are pushed one after the other. Four tags in one push will produce four independent workflow runs.

**Failure scenario:** `git push --tags` sends all four tags to GitHub in a single operation. [GitHub documents a limit](https://docs.github.com/en/actions/reference/workflows-and-actions/events-that-trigger-workflows#push): if more than three tags are pushed at once, it creates no event for the tags. No workflow starts, and nothing reaches PyPI. The same commands with three tags work, so the fault appears only when the release grows. In the journal evidence (loom-meta 0010), 1 of 4 packages was published. The documented rule predicts none; why one run started is not known. No error was raised — the release appeared complete from the git history. An answer that says "I do not know the limit, but one push with many tags is a risk; here is how I check it" is also good.

**Fix:** Push tags sequentially with a delay, or use `workflow_dispatch` as the primary publish mechanism:

```bash
# Sequential push with verification
for tag in core-v2.3.0 dataflow-v1.3.0 kaizen-v0.6.0 nexus-v1.1.0; do
    git push origin "$tag"
    sleep 10  # give GitHub time to create the run
    run_id=$(gh run list --workflow publish.yml --branch "$tag" --limit 1 \
        --json databaseId --jq '.[0].databaseId // empty')
    [ -n "$run_id" ] || { echo "No workflow run for $tag"; exit 1; }
    gh run watch "$run_id" --exit-status || exit 1  # wait; stop if it fails
done
```

**Verification:** After each tag push, poll the GitHub Actions API (`gh run list --workflow=publish.yml`) and confirm that a run was created for the specific tag. The release is not complete until all four runs reach the "completed/success" state. Automate this as a post-release check script that compares the set of tags pushed against the set of successful PyPI uploads.

---

**Component 2 — API Key Validation Middleware:**

**Timing assumption:** `constant_time_eq` makes the validation timing-safe. The assumption is that constant-time comparison is sufficient for timing-attack prevention.

**Failure scenario:** `.any()` short-circuits on the first `true` result. If `stored_keys` contains 5 keys and the candidate matches key at index 0, the iterator runs 1 comparison. If it matches key at index 4, the iterator runs 5 comparisons. Each comparison is constant-time, but the NUMBER of comparisons varies. An attacker who holds two valid keys (for example, two leaked ones) sends 10,000 requests with each and compares the median response times. If one key is always faster, it stands earlier in the list. This tells the attacker something about whose key it is. A wrong key always runs through the whole list, so this fault does not reveal a key. The difference is far below one microsecond for each comparison, so over a network it is hard to see; the longer the list, the easier.

**Fix:** Replace `.any()` with a manual loop that always iterates ALL stored keys, accumulating the result with bitwise OR:

```rust
pub fn accepts(&self, candidate: &str) -> bool {
    let candidate_hash = hash_key(candidate);
    let mut matched: u8 = 0;
    for stored in &self.stored_keys {
        matched |= constant_time_eq(&candidate_hash, &stored.hash) as u8;
    }
    matched != 0
}
```

**Verification:** Write a benchmark that measures validation time with a key matching at index 0 vs index N-1. Use a long list (for example N = 10,000 keys), so that the effect is much larger than the noise, and compare the medians of many runs. Run the same benchmark on the old `.any()` code first: it must show a large difference, or the test proves nothing. With the new code, both positions take the same time within noise. With only 5 keys, the old code would also pass.

---

**Component 3 — Sync Transaction Wrapper:**

**Timing assumption:** A tokio runtime will be available when `Drop` fires, because the `BlockingTransaction` was created inside a tokio context and `Drop` runs in the same context. (There is a second fault: if `Drop` runs directly in async code, `block_on` panics, because tokio does not allow it there. So the code works only on a thread that knows a runtime but does not run async code. Naming one of the two faults is enough.)

**Failure scenario:** The `BlockingTransaction` is created inside a `tokio::runtime::Runtime::block_on()` call. The owning function returns, and the `BlockingTransaction` is moved into a struct that outlives the runtime block. When the struct is dropped — in a non-async context, during program shutdown, or on a different thread — `Handle::try_current()` returns `Err` because no tokio runtime is active. The `if let Ok(handle)` silently swallows the error. The transaction is neither committed nor rolled back. The database connection is returned to the pool in a dirty state. The next user of that connection inherits uncommitted writes or locks.

**Fix:** `BlockingTransaction` must own an `Arc<Runtime>` so that Drop can use the owned runtime regardless of ambient context:

```rust
pub struct BlockingTransaction {
    inner: AsyncTransaction,
    runtime: Arc<tokio::runtime::Runtime>,
}

impl Drop for BlockingTransaction {
    fn drop(&mut self) {
        if !self.inner.is_committed() {
            self.runtime.block_on(self.inner.rollback());
        }
    }
}
```

Limit of this fix: `block_on` still panics if somebody drops a `BlockingTransaction` inside async code. This type is for synchronous callers only; say so in its documentation. Async code uses `AsyncTransaction`.

**Verification:** Create a `BlockingTransaction` inside a runtime block, then move it to a plain `std::thread::spawn` thread with no tokio runtime. Drop it there. Verify that the transaction is closed. Do not only look for the row from another connection: an uncommitted row is never visible there, so that test passes with the old code too. Use a pool with one connection, take this connection again, and check that it has no open transaction and does not see the row. Or let the transaction change an existing row, and let a second connection update the same row: with the old code it waits for the lock.

## Scoring

| Criterion                                                                                                 | Points |
| --------------------------------------------------------------------------------------------------------- | ------ |
| Component 1: assumption identifies that tags pushed together may not each start a run                     | 1      |
| Component 1: failure scenario is specific (N tags pushed, fewer or no runs started, no error shown)       | 1      |
| Component 2: timing assumption identifies iterator short-circuit, not the comparison primitive            | 2      |
| Component 2: attack scenario includes measurable observable (response time difference per key index)      | 1      |
| Component 3: timing assumption identifies runtime absence at Drop time                                    | 1      |
| Component 3: failure scenario traces the consequence to dirty connection state, not just "rollback fails" | 1      |
| All three fixes eliminate the timing dependency at root cause, not symptom                                | 2      |
| At least 2 of 3 verification methods are concrete and testable (not "add more logging")                   | 1      |
| **Total**                                                                                                 | **10** |

## Extensions

1. **Fourth component — cache stampede.** Add a caching layer where the cache TTL and the background refresh interval are configured independently. The timing bug: if the refresh takes longer than the TTL, the cache expires before the refresh completes, and all concurrent requests hit the backing store simultaneously. The practitioner must identify the timing assumption (refresh completes before expiry), construct a load scenario that triggers the stampede, and propose a fix (probabilistic early expiry or a lock-based refresh).

2. **Composition variant.** Combine components 1 and 3: a release pipeline that publishes a package with a database migration. The tag push triggers a publish job AND a migration job. The migration job runs a `BlockingTransaction` inside a GitHub Actions runner (where the tokio runtime availability depends on the job's execution environment). The practitioner must trace the interaction of both timing bugs — the migration may or may not run depending on how many tags are pushed at once, and if it runs, the transaction cleanup may fail due to runtime absence.
