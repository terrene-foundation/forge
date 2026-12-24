---
atom_id: SC-P-046
name: Implement hash chain integrity for academic assessment
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, attend-what]
applications: [COE]
spec_lineage:
  - CO § Layer 3 Guardrails — Hash chain integrity (critical/hard enforcement for academic integrity)
  - CO § Layer 4 Instructions — Student workflow Phase 1 genesis record, Phase 5 hash chain verification at submission
  - EATP § 02-trust-lineage-chain — Genesis Record (root of authority), Audit Anchor (tamper-evident log)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Hash chain integrity | Critical | Hard | Academic integrity depends on unbroken chain"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "1 | Setup | Assignment brief + seeds | Genesis Record created | Server-side timestamp"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "5 | Submission | Final output + log | Submitted artifact | Hash chain complete"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Auditable trail of human engagement exists (hash-chained interaction logs, EATP audit anchors)"
  - path: terrene/foundation/docs/02-standards/eatp/02-trust-lineage-chain.md
    polarity: POSITIVE
    quote: "The foundational trust anchor that establishes the root of authority for an agent ecosystem."
  - path: terrene/foundation/docs/02-standards/eatp/02-trust-lineage-chain.md
    polarity: POSITIVE
    quote: "An immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification."
  - path: atelier/co-education/.claude/rules/domain-integrity.md
    polarity: POSITIVE
    quote: "AI-Resilience by Design\nAssessments must be designed so that AI use either does not help (oral exams, in-class demonstrations, process portfolios) or where AI becomes a tool that still requires the student's judgment. Never rely on AI detection as the primary integrity mechanism."
evidence_note: "Draft. Cites design sources only: the COE spec, the EATP trust lineage chain, and a rule. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: hash chain integrity as a critical rule with hard enforcement, the server-side timestamp at setup, the complete chain at submission, and the EATP element definitions. This atom's own suggestions, untested: the record structure and hashed fields, the mapping of EATP elements to student interactions, the chain-break handling, and the restart protocol.

Design and implement a hash chain integrity system for academic assessment interactions. Each student interaction with an AI agent is hashed with the previous interaction's hash, creating a chain where any modification to a past entry invalidates all subsequent hashes. The practitioner learns to:

1. **Design the hash chain record structure** — what gets hashed per interaction: server-side timestamp, student ID, prompt content, response content, and the previous record's hash. The choice of fields is load-bearing: omitting the timestamp lets an attacker reorder entries; omitting the prompt/response pair lets an attacker substitute different content; omitting the previous hash breaks the chain property entirely.
2. **Implement the genesis record** — the first entry in the chain that starts from a known root rather than a previous hash. The genesis record is the COE analogue of EATP's Genesis Record: it establishes the root of authority for this student's assessment interaction log. It must be server-side (not client-generated), timestamped, and contain the assignment brief hash and student identity — so it cannot be created after the fact.
3. **Verify chain integrity at submission** — at Phase 5 (Submission), the system walks the chain from genesis to the final interaction and confirms that every record's hash matches the expected value computed from its contents and its predecessor's hash, that the signatures are valid, and that no records are missing at the end. A single mismatch invalidates the submission's integrity claim.
4. **Handle chain breaks** — distinguish between tampering (a record was modified after the fact) and technical failure (a record was lost due to network interruption, browser crash, or session timeout). The design decision here is consequential: treating all breaks as tampering penalizes students for infrastructure failures; treating all breaks as technical failures makes the chain useless as an integrity mechanism. The practitioner must design a protocol that distinguishes the two.

This is a design-based integrity mechanism, not a detection mechanism. The COE domain-integrity rule is explicit: "Never rely on AI detection as the primary integrity mechanism." Hash chains make tampering detectable by construction — not by analyzing writing style or running plagiarism tools after the fact. One limit is important: a plain hash needs no secret, so a person with write access can change a record and compute all later hashes again. The chain gives a guarantee only if the server signs each record (or stores the last hash in a separate place) and students cannot write to the store.

## When it fires

When an instructor or assessment designer is deploying AI-assisted assessment at scale and needs tamper-proof evidence that each student's interaction log has not been modified after the fact. The trigger is the transition from "we trust students to submit honest logs" to "we need structural proof that logs are unmodified." It fires specifically when:

- The assessment involves extended AI interaction (multi-session, multi-day) where students could selectively edit their interaction logs to present a more favorable deliberation history.
- The institution requires auditable evidence of academic integrity that goes beyond honour codes and plagiarism detection — especially when AI is the assessment tool itself, making traditional detection approaches inapplicable.
- The assessment carries high stakes (final grades, professional certification, accreditation evidence) where retroactive log modification would constitute academic misconduct.

It does NOT fire for low-stakes formative assessments where the interaction log is a learning aid rather than an integrity artifact. Not every use of AI in education needs a hash chain — the overhead is justified only when the log is the evidentiary basis for a grade or integrity claim.

## What it serves

CO § Layer 3 (Guardrails) classifies hash chain integrity as **Critical / Hard enforcement**: "Academic integrity depends on unbroken chain." This is the highest enforcement level in the COE rule classification — the same level as model constraints (fairness requires same model for all students) and scope boundaries (student must stay within assignment parameters). This atom reads critical with hard enforcement as automatic: neither student nor instructor can switch it off for one submission.

CO § Layer 4 (Instructions) maps hash chain integrity into the student workflow at two points:

- **Phase 1 (Setup)**: the inputs are "Assignment brief + seeds," the output is "Genesis Record created," and the required evidence is a "Server-side timestamp." On this atom's design, the genesis record is created before the student's first interaction. It anchors the chain to a known starting point with a timestamp the student cannot control. The server-side requirement is critical: a client-side genesis record could be created retroactively.
- **Phase 5 (Submission)**: the inputs are "Final output + log," the output is the "Submitted artifact," and the required evidence is "Hash chain complete." This atom turns that into a submission gate, which requires a complete, unbroken hash chain from genesis through every interaction to the final entry. An incomplete chain blocks submission.

EATP § 02-trust-lineage-chain supplies the model. This atom maps two EATP elements:

- **Genesis Record**: "The foundational trust anchor that establishes the root of authority for an agent ecosystem." In COE, the genesis record establishes the root of the student's interaction chain. Its components — Authority Identifier (the assessment system), Timestamp (server-side creation time), Policy Reference (the assignment brief and integrity rules), and Signature (server-generated) — translate directly to the COE context. The EATP Genesis Record contains a public key for cryptographic verification; the COE genesis record may use a simpler mechanism (server-signed hash) depending on the institution's infrastructure, but the structural role is identical.
- **Audit Anchor**: "An immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification." Each interaction record in the COE hash chain functions as an audit anchor: it contains a transaction ID (interaction sequence number), a lineage hash (the chain hash linking it to all prior interactions), and an outcome (the AI's response). The EATP verification process has six steps: resolve genesis, walk chain, validate signatures, check constraints, verify reasoning, and record audit. A COE submission check can follow the same order, leaving out the reasoning step if no reasoning traces are kept.

The COE anti-amnesia mechanism (specified under Layer 3) fires on every interaction, and its integrity rules read "hash chain active, audit anchors uploading." So the AI is reminded of the chain on every turn. Telling the student that the chain is active is a separate step, which this atom recommends.

## Evidence walkthrough

There is no published deployment evidence for this atom yet (no evidence in corpus as of 2026-12-22). The EATP trust lineage chain provides the theoretical grounding; the COE spec provides the design. The practical failure modes discussed here (chain breaks from network interruptions, mobile browser crashes, session timeouts) are anticipated, not observed.

- **COE spec § Rule Classification** (POSITIVE) — The spec classifies hash chain integrity as "Critical | Hard | Academic integrity depends on unbroken chain." This is the same enforcement level as model constraints and scope boundaries — the two other rules that cannot be downgraded. The classification tells the practitioner that hash chain implementation is not optional, not configurable, and not degradable to advisory. The rationale — "academic integrity depends on unbroken chain" — states the dependency directly: if the chain is broken, the integrity claim is void.

- **COE spec § Student Workflow Phases 1 and 5** (POSITIVE) — Phase 1 requires a genesis record with server-side timestamp as the evidence artifact. Phase 5 requires hash chain completeness as the evidence artifact for submission. The two bookends create a structural guarantee: the chain starts before the student can interact (Phase 1) and is verified before the student can submit (Phase 5). Everything between is chained. The spec does not prescribe the hash algorithm or the chain record format — those are implementation decisions. What it prescribes is the structural property: server-generated start, complete chain at end.

- **COE spec § Principle 8 Validation** (POSITIVE) — The validation checklist states: "Auditable trail of human engagement exists (hash-chained interaction logs, EATP audit anchors)." This confirms that the hash chain is the mechanism for Principle 8 (Authentic Voice) in the COE context. The trail is "auditable" because each record's hash can be independently verified; it is "of human engagement" because the chain captures the student's prompts (decisions, corrections, redirections) alongside the AI's responses.

- **EATP § Genesis Record** (POSITIVE) — The EATP spec defines the Genesis Record as "the foundational trust anchor that establishes the root of authority." Its components include an Authority Identifier, Public Key, Policy Reference, Timestamp, and Signature. In the COE mapping: the Authority Identifier is the assessment system's identifier; the Policy Reference is the assignment brief (which defines what the student is allowed to do); the Timestamp is server-generated; the Signature binds these together. The EATP spec notes that the genesis record is "analogous to root CA in PKI" — a useful framing for practitioners: just as a root CA anchors a certificate chain, the genesis record anchors the interaction chain.

- **EATP § Audit Anchor** (POSITIVE) — The EATP spec defines the Audit Anchor as "an immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification." Its components include a Transaction ID, Lineage Hash, Outcome, Timestamp, and Log Reference. Each COE interaction record maps to these components: the interaction sequence number is the Transaction ID, the chain hash is the Lineage Hash, the AI response is the Outcome, the server timestamp is the Timestamp, and the persistent log store is the Log Reference. The EATP verification process is a template for the COE submission check.

- **domain-integrity.md § AI-Resilience by Design** (POSITIVE) — The rule states: "Assessments must be designed so that AI use either does not help... or where AI becomes a tool that still requires the student's judgment. Never rely on AI detection as the primary integrity mechanism." Hash chains are the structural embodiment of this principle: they do not detect AI-generated content (which is the wrong question when AI is the sanctioned tool) — they detect log modification. The integrity mechanism is architectural, not analytical. A student who uses AI exactly as intended produces an intact chain; a student who edits their log to hide failed reasoning attempts or insert borrowed work breaks the chain. The chain answers "was this log modified?" not "was this written by AI?"

## How to drill it

An instructor is setting up a 4-week assignment where 120 students interact with AI via a web interface. The practitioner must:

1. **Design the hash chain record structure.** Specify what fields are hashed per interaction (timestamp, student ID, prompt, response, previous hash), the hash algorithm, and the canonical serialization format. Justify each included field by stating what attack it prevents if present and what attack it enables if absent.
2. **Create a genesis record template.** Define the genesis record's fields, who generates it (server, not client), when it is generated (before the student's first interaction), and what it contains (assignment brief hash, student identity, server timestamp, system signature). Explain why the assignment brief hash is included (prevents brief substitution after genesis).
3. **Define the verification procedure for submission.** Specify the exact steps the system performs at Phase 5: resolve genesis, walk chain, recompute each hash, compare to stored hash, report result. Define what "hash chain complete" means: every interaction from genesis to final has a valid predecessor link, and the genesis record is server-signed.
4. **Design the chain break handler.** Distinguish tampering (a stored record's content was modified — the recomputed hash does not match the stored hash) from data loss (a record is missing from the sequence — the chain has a gap). For each case, specify: what the student sees, what the instructor sees, what happens to the submission, and what the student's recourse is.
5. **Calculate storage requirements.** For 120 students, estimate the per-interaction record size, the expected number of interactions per student over 4 weeks, and the total storage. Identify whether this fits in the institution's existing database or requires dedicated infrastructure.
6. **Address the legitimate restart edge case.** A student's chain breaks due to illness (missed 3 days, session expired) or technical failure (browser crash mid-interaction, mobile device lost connectivity). Design a protocol that preserves integrity without penalizing the student: a "chain continuation record" that links the new chain segment to the old one with an administrative annotation (reason for break, verified by instructor or system). Explain why this does not undermine the chain's integrity guarantee (the break is visible, annotated, and auditable — not hidden).

Score: 2 points for hash record structure with field-by-field justification, 2 points for genesis record with server-side enforcement, 2 points for verification procedure that walks the full chain, 2 points for chain break handler that distinguishes tampering from technical failure, 1 point for storage calculation, 1 point for legitimate restart protocol. Minus 2 points if the break handler treats all breaks as tampering (penalizes technical failure) or all breaks as benign (defeats the integrity purpose).

## Common failure mode

The practitioner designs a hash chain that hashes only the AI's response, omitting the student's prompt. This produces a chain that verifies the AI's output was not modified but does not verify that the student's input was not modified. A student could retroactively edit their prompts to appear more sophisticated (replacing "write my essay" with "help me analyze the theoretical implications of X") while the chain remains technically intact. The chain must hash the prompt-response pair as a unit — the student's input and the AI's output are jointly the interaction record.

A second failure mode: generating the genesis record client-side. A client-generated genesis record can be created at any time — a student could generate a fake genesis record with a backdated timestamp, construct a synthetic chain, and submit it as authentic. The genesis record must be server-generated, with a server-controlled timestamp, so that its creation time is not under the student's control. In the EATP spec, the genesis record carries the governing entity's own signature ("Self-signed root credential"). Here the governing entity is the assessment system, not the student.

A third failure mode: treating chain breaks as binary (chain intact = innocent, chain broken = guilty). Technical failures — network interruptions, browser crashes, session timeouts — break chains for reasons that have nothing to do with academic integrity. The practitioner must design a protocol that records chain breaks with metadata (server-side timestamp of last successful record, gap duration, client-reported reason) so that an instructor can distinguish a 3-second network blip (benign) from a 48-hour gap followed by a dramatically different writing style (suspicious). The chain itself cannot make this distinction — it can only report the break. Human judgment at the review stage distinguishes tampering from failure.

## Related atoms

- SC-P-045 (anti-gaming mitigation design) — the behavioral mitigations that hash chains complement. Anti-gaming addresses how students might game the interaction (prompt injection, strategy gaming); hash chains address how students might modify the record of the interaction. Both are integrity mechanisms; they protect different surfaces.
- SC-P-044 (anti-amnesia enforcement) — session-level integrity that hash chains audit. Anti-amnesia keeps the AI from losing assignment context within a session; hash chains keep the student from modifying the evidence of what happened in those sessions.
- SC-P-042 (configure approval gates with evidence) — chain integrity is verified at the submission gate. The Phase 5 submission gate's evidence requirement is "Hash chain complete." This atom teaches how to produce that evidence; SC-P-042 teaches how to configure the gate that evaluates it.
- SC-B-010 (drift detection audit) — hash chain breaks are a form of drift. In COC, drift detection identifies when artifacts have diverged from their authoritative source. In COE, a hash chain break is drift: the stored record has diverged from the computed record.
- SC-P-048 (deliberation log assessment) — the logs that hash chains protect. The deliberation log is the assessment artifact; the hash chain is the integrity guarantee over that artifact. Without hash chains, the deliberation log is a self-reported document; with hash chains, it is a tamper-evident record.
