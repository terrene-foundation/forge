---
case_id: CASE-23
source_path: private review notes, entry 7
title: "The Audited Side Was Ahead"
atoms_served: [bidirectional-parity-audit, assumption-reversal]
spec_concepts: [CO §17, CO §33, CO §29]
craft_layer: brokerage
recommended_use: discussion
destination: both
application: COC
---

# CASE-23: The Audited Side Was Ahead

> The library in this case, Stavora, is fictional. The situation is of a kind that real audits find.

## 1. The Situation

The library Stavora exists in two implementations: Python (the original, more mature) and Rust (the newer, performance-oriented port). A parity milestone tracked how closely the Rust implementation matched the Python one across all major subsystems. The gateway subsystem (multi-channel deployment: API + CLI + MCP) was one such parity target. The brief framed the work as a divergence concern: Python had a gateway model with 5 abstractions, Rust had a model with 4 abstractions, and the gap needed to be closed. Two sessions of effort were estimated.

The assumption was directional: Python defines the target, Rust catches up. This assumption was natural -- Python was the first implementation and the one with the most usage. The parity audit was expected to produce a list of features to implement in Rust.

## 2. The Trigger

The auditor read all source files of the Rust gateway and compared them against the Python gateway model. The finding was the opposite of what was expected: Rust's gateway exceeded Python's in 4 of 5 abstraction areas. Rust's call table checked parameter types at compile time, which Python could not match. Rust had 3 transport channels (HTTP, CLI, MCP) where Python had 2 (HTTP, MCP). Rust had two event systems -- a small event hub for start and stop events, and a full `BusinessEventHub` with links between related events, versions for event formats, and exchangeable storage -- where Python had a simpler event model. Rust's plugin system added dependency resolution, reload without a restart, and a health check for each plugin that Python lacked.

The attentional skill is **assumption-reversal**: the audit brief assumed Rust follows Python, but the evidence showed the opposite. The only actual gap was the background job runner -- approximately 300 lines of new code. The practitioner recognized that the data contradicted the framing and reported the reversal rather than fitting the data into the original assumption.

## 3. The Move

The move is **bidirectional-parity-audit** combined with **assumption-reversal**. Instead of producing a list of Rust gaps (as the brief expected), the auditor produced a finding that the direction of parity should reverse for the gateway: the Python edition should adopt the design of Rust's `BusinessEventHub`. The estimated effort dropped from 2 sessions to 1 session, and the primary deliverable shifted from "implementing parity" to "documenting how Rust already exceeds parity, plus implementing one small gap."

This is non-obvious because parity audits have an implicit directionality built into their framing. When someone says "audit Rust for Python parity," the expected output is "here is what Rust is missing." Reporting "here is what Python is missing" requires the auditor to recognize that the question itself was wrong, not just the answer. The review notes no longer treat the Rust gateway as a risk area. They treat it as a reference implementation: mature, well tested, and with a sound architecture.

## 4. The Outcome

The gateway parity work closed in roughly half the estimated effort. The background job runner (about 300 lines) was the only implementation work needed on the Rust side. More importantly, the audit produced an actionable finding for the Python side: adopt the design of Rust's `BusinessEventHub`. The parity document was reframed to describe what Python should learn from Rust, not the reverse. The review notes also flagged a coordination need: the team that works on the database module should know that an event hub already exists in Rust and does not need to be designed from scratch.

## 5. The Spec Connection

**CO §17 (Single Source of Truth)** requires that each concept has one canonical location. In a multi-implementation SDK, "single source of truth" does not automatically mean "the first implementation." The Rust gateway had evolved beyond the Python model in several areas. Treating Python as the permanent source of truth for the gateway would have meant forcing the Rust implementation backward to match an inferior model. §17 requires identifying the actual source of truth for each subsystem, which may differ from the historically assumed one.

**CO §33 (Phase -- Analyze)** defines the analysis phase as the point where assumptions are tested against evidence. The parity brief contained an assumption (Rust follows Python). The analysis phase surfaced evidence that contradicted this assumption (Rust exceeds Python in 4/5 areas). §33 requires that analysis produce findings grounded in evidence, even when those findings contradict the brief. An analysis that confirms the brief's assumptions without testing them is not analysis -- it is confirmation.

**CO §29 (Evidence-Based Completion)** requires that claims of completion be backed by evidence. The brief claimed that 2 sessions of Rust implementation work were needed. The evidence showed that 1 session was needed, with most of it being documentation rather than code. §29 applied to the effort estimate: the estimate was a claim about the work required, and the evidence did not support it. Reporting the corrected estimate (even though it means less work) is a §29 obligation.

## 6. Discussion Questions

1. If the auditor had reported the finding as "Rust has a small gap in background jobs; estimated 1 session to close" without mentioning that Rust exceeded Python in 4 areas, the parity milestone would have closed correctly but the Python team would have missed the chance to adopt the `BusinessEventHub` design. What incentive structure ensures that parity auditors report bidirectional findings rather than only answering the question they were asked?

2. The brief estimated 2 sessions; the actual need was roughly half that. In an autonomous execution model, overestimation wastes less than underestimation (a session that finishes early is cheaper than one that overruns). But chronic overestimation erodes trust in estimates. How should parity briefs be calibrated when the auditor has not yet read the code?

3. The finding that Python should adopt the design of Rust's `BusinessEventHub` creates a reverse-parity action item. In an organization where Python is the primary and Rust is the secondary implementation, how would this recommendation be received? What dynamics make it harder to accept that the secondary implementation is ahead?
