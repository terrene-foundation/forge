---
drill_id: DR-SC-P-046
source_atom: SC-P-046
name: "Implement hash chain integrity for academic assessment — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: advanced
time_box_minutes: 45
---

## How to drill it

An instructor is setting up a 4-week assignment where 120 students interact with AI via a web interface. The practitioner must:

1. **Design the hash chain record structure.** Specify what fields are hashed per interaction (timestamp, student ID, prompt, response, previous hash), the hash algorithm, and the canonical serialization format. Justify each included field by stating what attack it prevents if present and what attack it enables if absent.
2. **Create a genesis record template.** Define the genesis record's fields, who generates it (server, not client), when it is generated (before the student's first interaction), and what it contains (assignment brief hash, student identity, server timestamp, system signature). Explain why the assignment brief hash is included.
3. **Define the verification procedure for submission.** Specify the exact steps the system performs at Phase 5 (Submission): resolve genesis, walk chain, recompute each hash, compare to stored hash, report result. Define what "hash chain complete" means.
4. **Design the chain break handler.** Distinguish tampering (a stored record's content was modified) from data loss (a record is missing from the sequence). For each case, specify: what the student sees, what the instructor sees, what happens to the submission, and what the student's recourse is.
5. **Calculate storage requirements.** For 120 students, estimate per-interaction record size, expected interactions per student over 4 weeks, and total storage.
6. **Address the legitimate restart edge case.** A student's chain breaks due to illness or technical failure. Design a chain continuation protocol that preserves integrity without penalizing the student. Explain why this does not undermine the chain's integrity guarantee.

Score: 2 points for hash record structure with field-by-field justification, 2 points for genesis record with server-side enforcement, 2 points for verification procedure that walks the full chain, 2 points for chain break handler distinguishing tampering from technical failure, 1 point for storage calculation, 1 point for legitimate restart protocol. Minus 2 points if the break handler treats all breaks identically (all tampering or all benign).
