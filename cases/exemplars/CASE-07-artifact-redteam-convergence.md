---
case_id: CASE-07
source_path: private review notes, entry 1
title: "The GLOBAL BUG in Loom Source"
atoms_served: [authority-chain-escalation, multi-round-redteam-convergence]
spec_concepts: [CO §17, CO §49, CO §50, PACT §10]
craft_layer: brokerage
recommended_use: discussion
destination: both
application: COC
---

# CASE-07: The GLOBAL BUG in Loom Source

> The library in this case, Stavora, is fictional. The fault is of a kind that real reviews find.

## 1. The Situation

The repository of the Rust library Stavora (`stavora-rs`) maintained a full set of COC artifacts: about 50 agents, 40 skills, and 30 rules. These artifacts were synced from the central `loom/` orchestrator and supplemented with Rust-specific variants. A three-round red team was conducted across all artifacts, using several specialized agents, to validate artifact quality before a release.

The red team found about 30 issues across three rounds. A few were CRITICAL or HIGH. Most were routine fixes -- broken cross-references, stale node counts, incorrect package names, stub rules. But one finding created a structural dilemma that could not be resolved locally.

## 2. The Trigger

The red team discovered that skill files in the Stavora repository referenced `07-eatp-reference/` and `08-care-reference/` as directory paths. But the actual directories were numbered `26-` and `27-` respectively. Every skill that loaded these references would fail silently -- the progressive-disclosure system would look for a directory that did not exist and proceed without the reference, leaving the agent blind to EATP and CARE context.

The practitioner fixed the paths locally in the Stavora repository. The fix worked. But the next sync from `loom/` would overwrite the fix, because the bug was in the loom/ source -- the upstream authority. The wrong directory numbers existed in loom/'s canonical skill files. Fixing the bug locally was not a fix; it was a temporary divergence that sync would revert.

The attentional pattern is **authority-chain awareness**: recognizing that a local fix to a synced artifact is not stable because the artifact's authority lies upstream.

## 3. The Move

The move is **authority-chain-escalation** combined with **multi-round-redteam-convergence**. The practitioner did two things. First, they fixed the paths locally so the Stavora repository was immediately correct. Second, they escalated the bug to loom/ by creating an upstream proposal at `.claude/.proposals/latest.yaml` with 12 changes: some global, some only for Rust, and one marked as skip.

The escalation is the critical skill. The practitioner could have stopped at the local fix and moved on. But they understood that the bug would recur on next sync, and that the same bug existed in every other downstream repository that consumed these skill files from loom/. The local fix plus upstream escalation pattern ensures both immediate correctness and systemic correction.

The three-round red team convergence is also instructive: round 1 found the bulk of issues, round 2 verified fixes and found edge cases missed in round 1, round 3 confirmed convergence. The skill-path bug was found in round 1 but the escalation decision was made during fix assessment, when the practitioner traced the path values back to their source.

## 4. The Outcome

The Stavora repository was locally correct with the fixed paths. The upstream proposal was filed for loom/ to fix the bug globally before the next sync. Other downstream repositories would receive the fix through the next sync cycle after loom/ accepted the proposal.

The deeper consequence is a rule: when a red team finds a bug in a synced artifact, the fix must happen at the artifact's authority (loom/), not at the consumer (`stavora-rs`). A consumer-level fix is a temporary workaround that sync will overwrite. The authority chain is: loom/ publishes, templates consume, downstream repos inherit. Bugs must flow upstream to be truly fixed.

## 5. The Spec Connection

**CO §17 (Single Source of Truth)** is directly invoked. The skill files have loom/ as their single source of truth. Fixing the files in `stavora-rs` creates two versions: the loom/ version (wrong) and the `stavora-rs` version (right). This violates §17 until the upstream is corrected. The practitioner's escalation is the §17-compliant move: acknowledge the local fix as temporary and push the correction to the source of truth.

**CO §49 (Enforcement Reliability)** states that enforcement mechanisms must actually enforce. The progressive-disclosure system was designed to load reference files on demand, but it failed silently when the directory path was wrong. §49 requires that the enforcement mechanism signal failure rather than proceeding without the reference. The silent failure mode meant the bug was invisible -- agents operated without EATP and CARE context and nobody noticed.

**CO §50 (Workflow Discipline)** requires that workflow artifacts be maintained with the same rigor as code. The wrong directory numbers were a maintenance failure in skill files -- workflow artifacts that were assumed to be correct because they had been synced from the authority. §50 says: workflow artifacts drift just like code and must be validated.

**PACT §10 (Monotonic Tightening)** states that no level can have a wider envelope than the level above it. A lower level can add limits, but it cannot loosen what the higher level has set. The standard speaks about operating envelopes, not about skill files, so this is only an analogy. It helps to see why the correction must go to loom/: a downstream repo cannot overrule its authority, so a fix that exists only downstream disappears at the next sync. Fixing each downstream repo separately would also leave the bug in loom/, ready for every new consumer.

## 6. Discussion Questions

1. The skill files referenced directories `07-eatp-reference/` and `08-care-reference/`, but the actual directories were `26-` and `27-`. The case does not say when the numbers changed. What would you check to find out whether this is a sync failure (the renumbering should have propagated) or a maintenance failure (nobody checked cross-references after renumbering)? What process would prevent this class of bug?

2. The progressive-disclosure system failed silently when the directory path was wrong. If it had failed loudly (error on startup, refusing to proceed), the bug would have been caught immediately. But loud failure would also mean that any path typo in any skill file would block the entire session. How should a progressive-disclosure system balance "fail on missing references" against "proceed gracefully when optional content is absent"?

3. The practitioner filed the upstream proposal but had no guarantee that loom/ would accept it before the next sync. If loom/ delays the fix and sync runs, the local fix is overwritten. What should the downstream repo do in the interim -- block sync until the upstream fix is merged, or accept the overwrite and re-apply the local fix? What are the costs of each approach?
