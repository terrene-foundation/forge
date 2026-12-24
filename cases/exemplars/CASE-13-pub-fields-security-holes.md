---
case_id: CASE-13
source_path: private review notes, entry 3
title: "Public Fields as Security Holes"
atoms_served: [encapsulation-as-security-boundary, signed-struct-integrity]
spec_concepts: [EATP §16, PACT §10, CO §5, EATP §33]
craft_layer: brokerage
recommended_use: teaching
destination: both
application: COC
---

# CASE-13: Public Fields as Security Holes

> The library in this case, Stavora, is fictional. The fault is of a kind that real reviews find.

## 1. The Situation

The `grants` module of the Rust library Stavora contained an `AuthorityGrant` struct that represented a signed delegation of authority from one entity to another. The struct tracked who delegated what capability to whom, under what constraints, and whether the delegation had been revoked. The delegation chain was the backbone of the trust protocol -- every capability assertion in the system traced back through a chain of grants.

All fields on `AuthorityGrant` were declared `pub` (public), following a Rust convention common in data-oriented structs. This included fields that were security-sensitive: `revoked` (whether the delegation had been revoked), `signature` (the cryptographic signature validating the record), `allowed_areas` (the envelope dimensions the delegation was limited to), `cosign_rule` (how many signatures are needed), and `cosignatures` (the collected signatures).

## 2. The Trigger

A security review during a red team phase examined what operations were possible with a cloned `AuthorityGrant`. Because all fields were `pub`, code holding a cloned record could directly mutate any field. The reviewer identified two specific attack vectors: flipping `revoked` from `true` to `false` on a cloned record (un-revoking a revoked delegation) and widening `allowed_areas` on a cloned record (expanding the authority beyond what was originally granted). On that copy, both mutations break the monotonic tightening invariant -- the PACT principle that delegated authority can only be narrowed, never widened, as it flows down the chain.

The attentional pattern is **access-level audit on trust-bearing structs**: the reviewer did not look for bugs in the delegation logic but instead asked what the type system allowed any holder of the struct to do.

## 3. The Move

The move is **encapsulation-as-security-boundary** combined with **signed-struct-integrity**. The five security-sensitive fields change from `pub` to `pub(crate)`, so that only code inside the module's own crate can access them directly. Read-only getter methods serve external consumers that need to inspect these fields. An `AuthorityGrant::new()` constructor is the only way to create records, and an `add_cosignatures()` method is the single approved mutation path for the one field that legitimately needs a change after construction.

All external consumers -- tests, examples, language bindings -- must use the getter methods instead of direct field access. This part is mechanical: every external access site needs the same transformation (field access to method call). The skill is in identifying which fields are security-sensitive and which can safely remain public.

## 4. The Outcome

The fix removes the attack surface for cloned-record mutation. Records returned by query methods become read-only at the field level. The review notes say that cloning a record and modifying it already had no effect on the chain's internal state (the chain validates signatures on every operation), but the public fields created a false affordance: code that mutated a cloned record's `revoked` field would compile and run without error, silently producing an invalid record that would only fail when presented back to the chain. The encapsulation change moves the failure from runtime signature validation to compile-time access denial -- a strictly better error surface.

The review also looked at what risk remains. Records inside the chain's own storage were already protected. The getters give external consumers the same read access as before, but no way to change a field.

## 5. The Spec Connection

**EATP §16 (Delegation Record)** defines the delegation record as a signed record of trust delegation from one entity to another. The records form a chain, and each record's validity depends on the records above it. Public mutable fields violated this requirement not by breaking the chain's internal validation but by making it trivially easy to construct records that looked valid in isolation but would fail chain validation. The integrity requirement implies that the record type itself should resist mutation, not just the chain that contains it.

**PACT §10 (Monotonic Tightening)** states that delegated authority can only be narrowed as it flows down the organizational hierarchy -- a child delegation's envelope must be a subset of its parent's. The `pub allowed_areas` field allowed any code holding a cloned record to widen the scope, violating monotonic tightening at the data level. The fix enforces tightening at the type level by removing the public setter path for scope.

**CO §5 (Deterministic Enforcement)** requires that constraints be enforced automatically rather than relying on developers to remember them. The original design relied on the developer knowing not to mutate security-sensitive fields on a delegation record -- a guardrail-by-convention. The fix replaces convention with compilation: the Rust type system enforces the constraint, making the guardrail automatic.

**EATP §33 (Cascade Revocation)** requires that revoking a delegation also revokes every delegation below it. This works only if the `revoked` state can be trusted. With a public field, any code that holds a copy could set `revoked` back to `false`, and the copy would look valid. The chain would catch this on the next validation pass, but until then the wrong state could exist in application memory without any compile-time warning. The same was true for the public `signature` field. With getters only, code outside the crate can read these values but cannot change them.

## 6. Discussion Questions

1. The review notes say that cloning and mutating a record already had no effect on the chain's state because signatures are validated on every operation. If the runtime already caught the mutation, why is the compile-time fix still valuable? Under what conditions would the runtime check alone be insufficient?

2. The fix changes five fields from `pub` to `pub(crate)`. In a language without crate-level visibility (e.g., Python), how would you achieve the same security boundary? What are the trade-offs of each approach?

3. The `add_cosignatures()` method is an approved mutation path for multi-signature bundles. Why does multi-signature collection require post-construction mutation when other fields do not? What invariants must `add_cosignatures()` enforce to remain safe?

4. If you were designing a new trust-bearing struct from scratch, would you start with all fields private and add getters as needed, or start with all fields public and restrict as security reviews identify risks? What are the failure modes of each approach in a fast-moving codebase?
