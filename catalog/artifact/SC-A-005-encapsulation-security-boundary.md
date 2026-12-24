---
atom_id: SC-A-005
name: Encapsulation as security boundary in signed structs
craft_layer: artifact
destination: co-codegen
craft_areas: [attend-how, intervene-how]
applications: [COC]
spec_lineage:
  - EATP §16 — Element 2 — Delegation Record
  - PACT §10 — Monotonic Tightening Invariant
  - CO §5 — Deterministic Enforcement Over Probabilistic Compliance
journal_evidence:
  - path: private review notes, entry 3
    polarity: NEGATIVE
    quote: "A security review found that all fields of the signed struct AuthorityGrant were public, also the sensitive ones: revoked, signature, allowed_areas, cosign_rule, cosignatures. Code that holds a cloned record could set revoked = false or widen allowed_areas, and so bypass the monotonic tightening invariant."
  - path: private review notes, entry 10
    polarity: MIXED
    quote: "AuthorityGrant is a signed struct: the signature covers the serialized payload. A new optional field allowed_areas changes the serialized form and could make all existing signatures invalid."
practice_modality: case
status: verified
---

## The move

When a struct carries a cryptographic signature or participates in a governance chain (delegation records, capability attestations, operating envelopes), default every field to private with read-only accessors. Provide a single approved-mutation constructor path. Field visibility on signed/governed structs is a security boundary, not an ergonomics decision. The question is not "will callers want to read this field?" (they will) but "can callers mutate this field without invalidating the security invariant?" (they must not).

## When it fires

Every time a struct is created or modified that (a) is signed, (b) participates in a trust chain, or (c) enforces a monotonic constraint (values can tighten but never widen). The trigger is the presence of a signature field or a constraint-bearing field on the struct — if either exists, all fields must be audited for visibility.

## What it serves

EATP §16 (Element 2 — Delegation Record) defines the delegation record as "a signed record of trust delegation from one entity to another." The signature covers the serialized payload — any field mutation after signing invalidates the signature. PACT §10 (Monotonic Tightening Invariant) is the safety guarantee that "no operating envelope at any level can be wider than the envelope at any ancestor level." Public mutable fields on a delegation record allow callers to widen its scope, violating monotonic tightening without triggering a signature check. CO §5 (Deterministic Enforcement) requires that critical rules be enforced deterministically, not probabilistically — relying on callers to not mutate public fields is probabilistic enforcement.

## Evidence walkthrough

- **Review note 3** (NEGATIVE) — In Stavora, a fictional Rust library, a security review found that all fields on `AuthorityGrant` were `pub`, including `revoked`, `signature`, `allowed_areas`, `cosign_rule`, and `cosignatures`. Code holding a cloned record could flip `revoked = false` or widen `allowed_areas`, directly bypassing the monotonic tightening invariant. The fix changes these five security-sensitive fields to `pub(crate)` with read-only getters and adds an `AuthorityGrant::new()` constructor as the single approved mutation path. This is the canonical negative case: the struct was correct in its logic but open in its visibility, and the visibility gap was a trust-model bypass. CASE-13 tells the whole story.
- **Review note 10** (MIXED) — The plan was to add `allowed_areas` to `AuthorityGrant`. The review found that any change to the serialized representation risks invalidating all existing signatures in the chain. The answer is conditional payload inclusion (in Rust with serde: `skip_serializing_if = "Option::is_none"`), so that existing records without the field still verify. This is the secondary constraint: even adding a new field to a signed struct requires backward-compatible serialization, and the team must choose what a missing field means. If `None` means "all dimensions", old records keep working, but the default is the most permissive one and must be tightened by explicit scoping. For a new kind of authority, let `None` mean "no authority".

## How to drill it

Present the practitioner with a Rust or Python struct that has five fields, three of which are security-sensitive (a signature, a revocation flag, and a scope set). All fields are public. The drill: (a) identify which fields must be private, (b) design the accessor API (read-only getters vs. approved-mutation methods), (c) write one test that demonstrates the bypass if the fields remain public (let the chain accept the signed record, then widen the scope set on a clone without re-signing, and confirm that later code which only reads the record grants the wider scope), and (d) write one test that demonstrates the fix blocks the bypass. Score on: all three security-sensitive fields identified, the approved-mutation path is a constructor or builder (not a setter), and the bypass test is a real executable scenario, not a hypothetical.

## Common failure mode

Practitioner defaults to `pub` for convenience during initial implementation, intending to tighten visibility later. "Later" never arrives because the struct works — callers read the fields they need, tests pass, the API is ergonomic. The security boundary is invisible until a red team reviewer or a real attacker discovers that mutation is unrestricted. The cure is the default: private + accessor + constructor. The ergonomic cost is paid once at struct creation; the security cost of `pub` is paid on every future audit.

## Related atoms

- SC-A-003 (defense-in-depth codification) — the encapsulation boundary is one enforcement surface; the signature verification is a second; the chain's internal validation is a third. All three must hold independently.
- SC-A-004 (Layer 3 hook security audit) — hooks that manipulate signed structs must respect encapsulation; a hook with elevated privilege bypassing private fields is worse than application code doing the same.
- SC-A-006 (negative tests for deny-by-default) — both atoms address the pattern of "default-open unless explicitly closed." Encapsulation is the struct-level version; deny-by-default is the middleware-level version.
- SC-A-007 (zero-config security audit) — zero-config constructors that default signed-struct fields to permissive values (e.g., `allowed_areas = None` meaning "all dimensions") must be audited for the same encapsulation violations.
- SC-P-010 (timing race condition red team) — timing attacks on signed structs (e.g., signature verification that leaks key length) are a cross-cutting security concern that encapsulation alone does not prevent.
