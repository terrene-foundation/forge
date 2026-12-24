---
drill_id: DR-SC-P-046-FULL
source_atom: SC-P-046
difficulty: advanced
time_box_minutes: 45
modality: drill
application: [COE]
---

# Implement Hash Chain Integrity for Academic Assessment

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Nguyen teaches BUS3050 Strategic Management at a mid-sized university. The course has 120 students completing a 4-week capstone assignment: each student uses an AI agent to analyse a real company's competitive position, develop a strategic recommendation, and produce a 3000-word strategic brief. Students interact with the AI through a university-hosted web interface over the 4-week period — there is no fixed session schedule; students work at their own pace.

The assignment is worth 40% of the final grade. The rubric assesses the quality of the student's strategic reasoning as evidenced in their deliberation log: did they challenge the AI's initial analysis? Did they redirect the AI when it pursued a dead-end strategy? Did they integrate external data the AI did not have? The deliberation log IS the assessment artifact — the final brief matters, but the thinking journey matters more.

Professor Nguyen's concern: "Last semester I ran a similar assignment without hash chains. Two students submitted deliberation logs that showed remarkably clean reasoning — no dead ends, no corrections, no redirections. Either they are strategic geniuses or they edited their logs after the fact to remove the messy parts. I had no way to tell. This semester I need structural proof that the logs are unmodified."

The practitioner must design and implement a hash chain integrity system for this assignment.

## Task

1. **Design the hash chain record structure.** Specify what fields are hashed per interaction, the hash algorithm, and the canonical serialization format. Justify each included field by stating what attack it prevents if present and what attack it enables if absent.

2. **Create a genesis record template.** Define what the genesis record contains, who generates it, when, and why each field is necessary.

3. **Define the verification procedure for submission.** Specify the exact steps the system performs when a student clicks "Submit" at the end of Week 4. Name two attacks that a check of hashes alone misses, and say what a valid chain does not prove.

4. **Design the chain break handler.** Distinguish tampering from technical failure. For each case, define what happens and what the student's recourse is.

5. **Calculate storage requirements** for 120 students over 4 weeks.

6. **Address the legitimate restart edge case.** Student K was hospitalised for 3 days in Week 2. Their session expired, and the server cannot link new interactions to the old chain segment. Design a protocol that preserves integrity without penalising them.

## Model Answer

**1. Hash Chain Record Structure**

Each interaction produces one record with the following fields:

| Field              | Type                           | Why included                                                                            | Attack if absent                                                                                                                                  |
| ------------------ | ------------------------------ | --------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------- |
| `record_id`        | UUID v4                        | Unique identifier for this record                                                       | Cannot reference specific records in verification reports                                                                                         |
| `chain_id`         | UUID v4                        | Identifies which student's chain this belongs to                                        | Records from different students could be mixed                                                                                                    |
| `sequence_number`  | integer                        | Position in the chain (0 = genesis, 1 = first interaction, ...)                         | Cannot detect missing records (gaps invisible)                                                                                                    |
| `timestamp`        | ISO 8601 UTC, server-generated | When the interaction occurred                                                           | Student could reorder entries or backdate modifications                                                                                           |
| `student_id`       | string                         | University student identifier                                                           | Records could be attributed to wrong student (chain swapping)                                                                                     |
| `prompt_content`   | string                         | The student's input to the AI                                                           | Student edits prompts post-hoc to appear more sophisticated                                                                                       |
| `response_content` | string                         | The AI's output                                                                         | Student substitutes AI responses from external tools                                                                                              |
| `previous_hash`    | hex string (64 chars)          | SHA-256 hash of the previous record                                                     | Chain property is broken — records become independent; any can be modified without detection                                                      |
| `record_hash`      | hex string (64 chars)          | SHA-256 of the canonical serialization of all fields above (without `server_signature`) | Cannot verify this record's integrity independently                                                                                               |
| `server_signature` | hex string (64 chars)          | HMAC-SHA256 of `record_hash` with the server's secret key                               | A plain hash needs no secret. Someone with write access to the store changes a record, computes all later hashes again, and the chain looks valid |

**Hash algorithm**: SHA-256. It is widely supported, collision-resistant for this use case, and produces a fixed 64-character hex digest. SHA-3 would also work; MD5 and SHA-1 are not acceptable (known collision vulnerabilities). The choice is not cryptographically critical at this scale — 120 students over 4 weeks will produce thousands of records, not billions — but using a weak hash would undermine trust in the system's design.

**Canonical serialization**: JSON with sorted keys, no whitespace, UTF-8 encoding. The hash is computed over the canonical JSON string of the record (excluding `record_hash` and `server_signature`, which are computed afterwards):

```
canonical = json.dumps({
    "record_id": "...",
    "chain_id": "...",
    "sequence_number": N,
    "timestamp": "2026-04-14T09:15:32Z",
    "student_id": "u1234567",
    "prompt_content": "...",
    "response_content": "...",
    "previous_hash": "a1b2c3..."
}, sort_keys=True, separators=(',', ':'), ensure_ascii=False)

record_hash = sha256(canonical.encode('utf-8')).hexdigest()
```

Sorted keys and no whitespace ensure that the same logical record always produces the same byte sequence — and therefore the same hash — regardless of the system that serializes it. This is the same canonicalization principle as EATP's recommendation of JCS (RFC 8785) for reasoning trace serialization.

**Why `prompt_content` must be hashed, not just `response_content`**: Professor Nguyen's concern is about students editing logs to remove "messy parts." The messy parts are the prompts — "write my introduction" (later edited to "help me critically evaluate the market entry barriers") and the dead-end directions ("analyse the company's social media strategy" later removed when it turned out to be irrelevant). If only the response is hashed, the student can rewrite their prompts to construct a narrative of clean reasoning while the chain remains technically valid.

**What a plain chain cannot see**: Two attacks pass a check of hashes alone. (1) Rewrite a record and compute every later hash again. (2) Cut off the last records, for example a dead end at the end of the log. The signature on every record stops the first. For the second, the server keeps the **chain head** (the last sequence number and its hash) in a separate append-only store and updates it after each interaction. The most important protection is simpler: the log lives on the server, and students can read it but never write to it.

---

**2. Genesis Record**

The genesis record is the first record in every student's chain (sequence_number = 0). It is generated by the server, not the client.

| Field                   | Value                                                                | Rationale                                                                                                                                          |
| ----------------------- | -------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| `record_id`             | Server-generated UUID v4                                             | Unique identifier                                                                                                                                  |
| `chain_id`              | Server-generated UUID v4                                             | Binds all subsequent records to this chain                                                                                                         |
| `sequence_number`       | 0                                                                    | Marks this as the genesis                                                                                                                          |
| `timestamp`             | Server-generated UTC                                                 | Cannot be backdated by the student                                                                                                                 |
| `student_id`            | From authenticated session                                           | Verified against university identity provider                                                                                                      |
| `prompt_content`        | `"GENESIS"`                                                          | Sentinel value — no student input at genesis                                                                                                       |
| `response_content`      | `"Chain initialised for assignment BUS3050-2026S1-Capstone"`         | Human-readable reference                                                                                                                           |
| `assignment_brief_hash` | SHA-256 of the assignment brief PDF                                  | Prevents brief substitution — if the instructor updates the brief mid-assignment, the genesis record proves which version the student started with |
| `previous_hash`         | `"0000000000000000000000000000000000000000000000000000000000000000"` | 64 zero characters — the null anchor (no predecessor)                                                                                              |
| `record_hash`           | SHA-256 of the canonical serialization                               | Integrity of the genesis record itself                                                                                                             |
| `server_signature`      | HMAC-SHA256 with server secret key                                   | Proves the genesis record was created by the assessment system, not fabricated by the student                                                      |

**When generated**: When the student first opens the assignment interface after the assignment opens (Week 1 Day 1 at 00:00 UTC). The genesis record is created before the student can type anything. The student sees: "Your interaction chain has been initialised. All interactions from this point forward are recorded and hash-chained."

**Why server-generated**: A client-generated genesis record could be created at any time. A student could build a synthetic chain offline, generate a genesis record with a plausible timestamp, and upload the entire fabricated chain. Server generation with server signature means the genesis record's authenticity is verifiable by checking the HMAC against the server's key — only the server could have produced it.

**Why assignment brief hash**: If the instructor corrects a typo in the brief on Day 3, the genesis record proves that Student A started with v1 and Student B started with v2. Without the brief hash, a student could claim they were working from a different version of the brief to explain inconsistencies in their analysis.

---

**3. Verification Procedure at Submission**

When a student clicks "Submit" at the end of Week 4, the system executes:

**Step 1 — Resolve Genesis**: Retrieve the genesis record for this student's chain_id. Verify the server_signature against the server's signing key. If the signature is invalid, FAIL: "Genesis record cannot be authenticated — the chain's root of authority is unverifiable."

**Step 2 — Load Chain**: Retrieve all records for this chain_id, ordered by sequence_number. Verify no gaps in sequence numbers (0, 1, 2, ... N with no missing values).

**Step 3 — Walk Chain**: For each record from sequence_number 0 (genesis) to N:

- Recompute the canonical serialization of the record (all fields except record_hash and server_signature).
- Compute SHA-256 of the canonical serialization.
- Compare the computed hash to the stored record_hash.
- Compare the record's previous_hash to the preceding record's record_hash (for the genesis record: to 64 zeros).
- Verify the record's server_signature.
- If any comparison fails, record the break point and continue walking (to detect all breaks, not just the first).

Then compare N and the last record_hash with the stored chain head. A difference means that records at the end are missing.

**Step 4 — Report Result**: One of three outcomes:

- **CHAIN VALID**: All hashes, links, and signatures match, there are no gaps, and the last record matches the chain head. The submission proceeds. The verification report (hashes checked, chain length, genesis timestamp, final timestamp) is attached to the submission as metadata.
- **CHAIN BROKEN — HASH OR SIGNATURE MISMATCH**: One or more records have a wrong hash or an invalid signature. The report lists each mismatch with the sequence number and timestamp. The submission is flagged for instructor review. The student sees: "Your interaction chain contains N records where the stored content does not match the integrity hash. This may indicate that interaction records were modified after they were created. Your submission has been flagged for review."
- **CHAIN BROKEN — SEQUENCE GAP**: One or more sequence numbers are missing, in the middle or at the end (chain head). The report lists the gaps. The submission is flagged but not blocked if the gaps have administrative annotations (see section 6 — legitimate restarts). Unannotated gaps are treated as hash mismatches.

**Step 5 — Record Verification Audit**: The verification itself is recorded as an audit anchor: verification timestamp, chain_id, result (VALID / BROKEN), verifier identity (system), and a hash of the verification report. This makes a later change of the verification outcome visible.

**What CHAIN VALID proves, and what it does not**: It proves that the log is complete, in order, and unchanged since the server wrote it. It does not prove who typed, and it does not prove that the thinking happened here. A student can work out the answer in another AI tool and then type a clean conversation into this one. The chain of that log is perfectly valid. So Professor Nguyen's two clean logs have a third explanation, and the hash chain does not detect it. Use the mitigations of SC-P-045 and a short oral check for that.

---

**4. Chain Break Handler**

Two categories of break, with different handling:

**Category A — Hash or Signature Mismatch (content was changed)**

A record exists at sequence_number K, but its recomputed hash does not match its stored record_hash. This means the record's content was modified after the hash was computed.

- **Student sees**: "Record #K (timestamp T) has been flagged: the stored content does not match the integrity hash. This can be a technical fault. We are checking it. If you remember what this record contained, please tell your instructor."
- **Instructor sees**: The full record (original hash, recomputed hash, record content), the position in the chain, and a flag indicating which field(s) would need to change to explain the mismatch (if the system can identify this — not always possible with hash mismatches).
- **Submission impact**: Submission is accepted but flagged. The grade is not withheld pending review — the student receives a grade, but the integrity flag is noted in the grading report. The instructor must adjudicate whether the modification constitutes misconduct or is explainable (e.g., a database encoding error that corrupted a UTF-8 character in the prompt).
- **Student recourse**: Contact the instructor with a written explanation. The burden of proof is on the university, not on the student: students have no write access to the store, so the first suspects are a software fault, a database repair, or a person with administrator rights. IT checks the access log and the backup first. "I don't know" is an acceptable answer from the student.

**Category B — Sequence Gap (possible data loss)**

Records exist at sequence_numbers K and K+3, but K+1 and K+2 are missing. The chain has a gap.

- **Student sees** (during the assignment, not at submission): "Your interaction chain has a gap: records #K+1 and #K+2 are missing. This may be due to a network interruption or session timeout. Please contact your instructor to request a chain continuation (see section 6)."
- **Instructor sees**: Gap location, timestamps of the last record before the gap and the first record after the gap, gap duration, and whether a chain continuation annotation exists.
- **Submission impact**: If the gap has an administrative chain continuation annotation — the submission proceeds with the gap noted. If the gap has no annotation — the submission is flagged with the same severity as a hash mismatch.
- **Student recourse**: Request a chain continuation (section 6) when the gap message appears. An unexplained gap is not evidence against the student: IT checks the server log and the backup first.

**The distinction principle**: Hash mismatches indicate content modification (the record exists but was changed). Sequence gaps indicate data loss (the record does not exist). The former is more suspicious because it requires active intervention — someone changed the stored content. The latter can be caused by passive failure — a dropped network connection or a server crash. Both require explanation, but the prior probability of innocence differs.

---

**5. Storage Requirements**

**Per-interaction record size estimate**:

- Fixed fields (record_id, chain_id, sequence_number, timestamp, student_id, previous_hash, record_hash): ~300 bytes
- Prompt content: average 200 words at 5 bytes/word = ~1,000 bytes (range: 50 bytes for a short query to 5,000 bytes for a multi-paragraph prompt)
- Response content: average 500 words at 5 bytes/word = ~2,500 bytes (range: 200 bytes for a clarifying question to 15,000 bytes for a detailed analysis)
- **Average record size: ~4 KB**

**Interactions per student over 4 weeks**:

- Conservative: 3 interactions per working session, 3 sessions per week, 4 weeks = 36 interactions
- Moderate: 5 interactions per session, 4 sessions per week, 4 weeks = 80 interactions
- Heavy: 10 interactions per session, 5 sessions per week, 4 weeks = 200 interactions
- **Estimate: 80 interactions per student (moderate)**

**Total storage**:

- 120 students x 80 interactions x 4 KB = 38,400 KB = ~38 MB
- Heavy usage upper bound: 120 x 200 x 4 KB = 96,000 KB = ~94 MB
- With genesis records: add 120 x 4 KB = ~0.5 MB
- With verification audit records: add 120 x 1 KB = ~0.1 MB

**Total: ~40-100 MB**, depending on interaction volume. This fits comfortably in any institutional PostgreSQL instance — no dedicated infrastructure required. A single indexed table with the chain_id and sequence_number as a composite key handles queries efficiently. The hash verification procedure (Step 3) reads records sequentially by chain_id and sequence_number, which is a single index scan per student.

For context: a single 10-minute lecture recording in MP4 format is 50-200 MB. The entire hash chain dataset for 120 students is smaller than one lecture video.

---

**6. Legitimate Restart Protocol — Chain Continuation**

Student K was hospitalised for 3 days in Week 2. When they return, their server session has expired. The last successful record in their chain is sequence_number 47 (timestamp: Tuesday 2026-04-07 09:14 UTC). Their new session starts fresh — the server has no live session state linking to the old chain.

**Chain Continuation Record**: A special record inserted by the system (not the student) that bridges the gap:

| Field                   | Value                                                                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `record_id`             | Server-generated UUID                                                                                                                                                                                                                         |
| `chain_id`              | Same chain_id as the student's existing chain                                                                                                                                                                                                 |
| `sequence_number`       | 48 (next in sequence)                                                                                                                                                                                                                         |
| `timestamp`             | Server-generated (when the continuation is created)                                                                                                                                                                                           |
| `student_id`            | Same student                                                                                                                                                                                                                                  |
| `prompt_content`        | `"CHAIN_CONTINUATION"`                                                                                                                                                                                                                        |
| `response_content`      | `"Chain continued after break. Reason: [approved absence]. Break duration: [77 hours]. Last record: #47 at 2026-04-07T09:14:00Z. Continuation authorised by: [instructor name/ID]."`                                                          |
| `previous_hash`         | Hash of record #47 (the last record before the break)                                                                                                                                                                                         |
| `record_hash`           | SHA-256 of canonical serialization                                                                                                                                                                                                            |
| `continuation_metadata` | `{"reason": "approved absence", "verified_by": "prof_nguyen", "verified_at": "2026-04-10T14:00:00Z", "evidence": "seen, kept by the student office"}`. No health data here: this record cannot be deleted later, and many people read the log |
| `server_signature`      | HMAC-SHA256 of `record_hash` with the server's secret key                                                                                                                                                                                    |

**Process**:

1. Student contacts Professor Nguyen (or uses a self-service form that routes to the instructor).
2. Student provides a reason for the break and supporting evidence (medical certificate, IT incident ticket, etc.).
3. Instructor reviews and approves the continuation request.
4. The system creates the Chain Continuation Record, linking it to the last valid record in the chain.
5. The student resumes interactions from sequence_number 49 onward, with previous_hash pointing to the continuation record's hash.

**Why this does not undermine integrity**:

- The break is **visible**: the verification procedure at submission will see the CHAIN_CONTINUATION record and report it. It is not hidden.
- The break is **annotated**: the reason, the verifier, and the evidence are recorded. An unannotated break is suspicious; an annotated break is auditable.
- The break is **authorised**: only the instructor (or a system acting on instructor approval) can create a continuation record. The student cannot self-serve a continuation — this prevents a student from breaking their own chain, creating a continuation with a fabricated reason, and resuming with a "clean" chain segment.
- The break is **bounded**: the gap duration is recorded. A 3-day break with an approved absence is plausible. A 5-minute break followed by a dramatically different writing style is not — the annotation does not automatically make the break innocent; it provides the evidence the instructor needs to judge.

**What about students who do not report the break?** The gap stays flagged, and IT checks the server log and the backup. Silence is not proof of misconduct. Early reports still help, because the facts are easier to check while they are fresh.

## Scoring

| Criterion                                                                                                                                                                                                 | Points |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Hash record structure with all critical fields (timestamp, student_id, prompt, response, previous_hash) and field-by-field justification of what each prevents                                            | 2      |
| Genesis record that is server-generated, server-signed, timestamped, and includes assignment brief hash with rationale                                                                                    | 2      |
| Verification procedure that resolves genesis, walks the full chain, recomputes hashes, and detects mismatches, gaps, rehashed records, and missing last records; states what a valid chain does not prove | 2      |
| Chain break handler that distinguishes tampering (hash mismatch) from data loss (sequence gap) with different handling for each                                                                           | 2      |
| Storage calculation with per-record estimate, interaction count estimate, and total that fits institutional infrastructure                                                                                | 1      |
| Legitimate restart protocol with chain continuation record that is visible, annotated, authorised, and bounded                                                                                            | 1      |
| Penalty: break handler treats all breaks as tampering (penalises technical failure)                                                                                                                       | -2     |
| Penalty: break handler treats all breaks as benign (defeats integrity purpose)                                                                                                                            | -2     |
| Penalty: genesis record is client-generated (fabrication risk)                                                                                                                                            | -2     |
| **Total (before penalties)**                                                                                                                                                                              | **10** |

## Extensions

- **Variant A (scale challenge — 2000 students across 8 courses).** The same hash chain architecture must handle 2000 students with different assignment briefs, different rubrics, and different instructors. Which parts of the design scale linearly (storage, per-student chain verification), which become bottlenecks (chain continuation approvals — one instructor per course cannot handle 100+ continuation requests during exam week), and what structural changes are needed (delegate continuation authority to TAs with instructor oversight, batch verification runs during off-peak hours)? Redesign the continuation protocol for scale without weakening the authorisation requirement.

- **Variant B (cryptographic hardening — institutional audit requirement).** The university's accreditation body requires that hash chains be verifiable by an external auditor who does not have access to the server's signing key. The current HMAC-SHA256 genesis signature requires the server secret to verify — which means only the university can verify genesis records. Redesign the genesis record to use asymmetric cryptography (Ed25519 or RSA) so that the public key can be shared with auditors while the private key stays on the server. Trace the design change through: genesis record structure, verification procedure, key management (rotation, revocation), and the EATP trust lineage chain mapping (the public key IS the Authority Identifier in the EATP Genesis Record).

- **Variant C (multi-device chain merging).** Student L uses a laptop at university and a tablet at home. Both devices are authenticated, both connect to the same assessment system, but the student accidentally has two browser tabs open simultaneously and submits prompts from both within the same minute. The system receives two interactions with the same previous_hash. Design a conflict resolution protocol: does the system reject the second interaction (strict serialisation), accept both and branch the chain (tree structure, not linear chain), or queue the second interaction and chain it after the first (server-side ordering)? Each approach has trade-offs: strict serialisation blocks the student; branching complicates verification; queuing introduces latency. Recommend one approach and justify it against the other two.
