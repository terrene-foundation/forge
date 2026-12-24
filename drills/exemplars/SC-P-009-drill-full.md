---
drill_id: DR-SC-P-009-FULL
source_atom: SC-P-009
difficulty: beginner
time_box_minutes: 15
---

# Treat Architecture Documents as Testable Claims Against the Actual Codebase

## Setup

The library in this drill, Stavora, and the five Rust crates in its dependency list are fictional. The faults are of a kind that real reviews find.

The practitioner receives an architecture document and a module containing 8 source files.

**Architecture document** (2 pages, written before anybody checked the code):

> **Stavora Models: Architecture**
>
> Dependencies: framequill 0.21, gridmath 0.7, infer-rt 3.0 (stable), tensorlite (ONNX backend), classikit 0.5 (required for all inference).
>
> Structure: the Python bindings are a separate package, as for all other modules of Stavora. Tables go from Python to Rust and back as JSON messages.
>
> Capabilities: The module provides ONNX inference via tensorlite, classical ML via classikit, and DataFrame operations via framequill. All three backends are required for v1.
>
> Missing: No feature store, no model registry, no drift monitoring. These must be implemented from scratch. The training pipeline does not exist.
>
> Estimated scope: Full greenfield implementation, 8-10 sessions.

**What the dependencies do.** framequill works with data tables. gridmath works with arrays of numbers. infer-rt runs ONNX models and uses gridmath 0.8 inside. tensorlite runs neural networks. classikit is for classical ML. ONNX and safetensors are two file formats for models.

**Source files** (8 files). The files are not supplied. The notes below stand for what you see when you open each file:

1. `Cargo.toml` -- declares framequill = "0.34", gridmath = "0.8", infer-rt = "3.0.0-rc.4" (pre-release; the newest stable version is 2.4.0)
2. `src/run/graph_model.rs` (170 lines) -- ONNX inference using the `infer-rt` crate (NOT tensorlite)
3. `src/run/neural.rs` (130 lines) -- loads safetensors models with tensorlite (NOT ONNX)
4. `src/classical/bridge.rs` (110 lines) -- optional classikit integration behind `#[cfg(feature = "classikit")]`
5. `src/tables/mod.rs` (210 lines) -- framequill DataFrame operations; shares the memory of a table with Python, without a copy
6. `src/python/mod.rs` (70 lines) -- Python bindings INSIDE this crate (the other modules of Stavora have a separate package for them)
7. `src/model_store.rs` (140 lines) -- basic model registry with save/load
8. `src/watch/simple.rs` (100 lines) -- basic statistical drift detection

## Task

1. Read each factual claim in the architecture document. Extract at least 10 claims into a numbered checklist. Some claims are correct.
2. For each claim, read the relevant source file(s) and classify the claim as:
   - **CONFIRMED** -- code matches the document's assertion
   - **CORRECTED** -- code contradicts the document, with the specific discrepancy
   - **ABSENT** -- code does not address the claim at all
3. Produce a numbered correction list. For each CORRECTED claim, write the specific discrepancy (not just "version is wrong" but "doc says framequill 0.21, codebase uses 0.34, 13 minor versions of API changes").
4. Revise the effort estimate based on your corrections. Explain whether the estimate should go up, down, or stay the same for each correction.

## Model Answer

| #   | Claim                                                           | Disposition | Evidence                                                                                                                                                                                                                                                                              |
| --- | --------------------------------------------------------------- | ----------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | framequill 0.21                                                 | CORRECTED   | `Cargo.toml` declares framequill = "0.34". The document is 13 minor versions behind the code. Before 1.0, each minor version may change the API. Effort impact: reduces risk (the newer version is already in use), but do not expect code examples for 0.21 to compile against 0.34. |
| 2   | gridmath 0.7                                                    | CORRECTED   | `Cargo.toml` declares gridmath = "0.8". It must match the version inside infer-rt. Using 0.7 would create incompatible types where the two meet.                                                                                                                                      |
| 3   | infer-rt 3.0 (stable)                                           | CORRECTED   | `Cargo.toml` declares infer-rt = "3.0.0-rc.4" (pre-release). Cargo does not choose a pre-release by itself. The project must name the exact pre-release version or use stable 2.4.0.                                                                                                  |
| 4   | tensorlite is the ONNX backend                                  | CORRECTED   | `src/run/neural.rs` loads safetensors models, not ONNX. The ONNX backend is `infer-rt` (see `src/run/graph_model.rs`). The two crates serve different purposes.                                                                                                                       |
| 5   | classikit 0.5 required for all inference                        | CORRECTED   | `src/classical/bridge.rs` is behind `#[cfg(feature = "classikit")]` -- it is optional, not required. Only needed for classical ML, not for ONNX or neural inference.                                                                                                                  |
| 6   | Python bindings are a separate package                          | CORRECTED   | `src/python/mod.rs` is inside this crate. The other modules of Stavora use a separate package. This module would be the first exception.                                                                                                                                              |
| 7   | Tables travel as JSON messages                                  | CORRECTED   | `src/tables/mod.rs` shares the memory of a table with Python. There is no copy and no JSON.                                                                                                                                                                                           |
| 8   | No model registry                                               | CORRECTED   | `src/model_store.rs` has 140 lines of basic model registry with save/load. The doc says it does not exist.                                                                                                                                                                            |
| 9   | No drift monitoring                                             | CORRECTED   | `src/watch/simple.rs` has 100 lines of statistical drift detection. The doc says it does not exist.                                                                                                                                                                                   |
| 10  | 8-10 sessions full greenfield                                   | CORRECTED   | With a working model registry, drift detection, ONNX inference, neural inference, classikit bridge, DataFrame operations, and bindings already present, the effort is closer to 3-4 sessions of enhancement, not 8-10 sessions of greenfield.                                         |
| 11  | No feature store                                                | CONFIRMED   | None of the 8 files contains a feature store.                                                                                                                                                                                                                                         |
| 12  | The training pipeline does not exist                            | CONFIRMED   | None of the 8 files contains one.                                                                                                                                                                                                                                                     |
| 13  | DataFrame operations via framequill, classical ML via classikit | CONFIRMED   | `src/tables/mod.rs` and `src/classical/bridge.rs`.                                                                                                                                                                                                                                    |

**Score: 3 CONFIRMED, 10 CORRECTED, 0 ABSENT.** Your list can have more or fewer rows. An audit of this size is realistic: the one in the evidence for SC-P-009 found 12 corrections, 3 of them critical.

**Effort revision:** Down from 8-10 sessions to 3-4 sessions. The codebase already has most components in partial or complete form. The primary work is enhancing existing implementations and fixing the dependency version issues, not building from scratch.

## Scoring

| Criterion                     | Points |
| ----------------------------- | ------ |
| Claim extraction completeness | 3      |
| Correction specificity        | 3      |
| Effort estimate direction     | 2      |
| Dependency version audit      | 2      |
| **Total**                     | **10** |

Give the points for a criterion only if the answer passes it. The list explains when it passes:

1. **Claim extraction completeness** (pass: 8 claims or more): The practitioner must extract at least 8 testable claims from the document. Practitioners who extract only 4-5 obvious claims (the version numbers) and skip the structural claims (place of the bindings, JSON messages, purpose of tensorlite) are missing the highest-impact corrections.
2. **Correction specificity** (pass: at least 7 specific corrections): Vague corrections like "version wrong" score zero. Specific corrections like "doc says framequill 0.21, Cargo.toml says 0.34, 13 minor versions with possible API changes" score full. Each correction must name the doc's claim, the code's reality, and the impact.
3. **Effort estimate direction** (pass/fail): The revised estimate must decrease. A practitioner who finds 10 corrections (some of which reveal existing capabilities the doc said were missing) and arrives at the same estimate has not connected the corrections to planning.
4. **Dependency version audit** (pass/fail): The practitioner must catch all 3 dependency version corrections (framequill, gridmath, infer-rt). These are the critical corrections -- missing them would cause compilation failures.

## Common Mistakes

1. **Treating the architecture document as authoritative.** The practitioner reads the doc, nods along, and proceeds to implementation. Mid-implementation they discover that framequill 0.34 has a different API than 0.21, that tensorlite does not do ONNX, and that the model registry they were about to build already exists. Each discovery is a context switch. The evidence for SC-P-009 shows the extreme: 12 corrections including 3 critical ones.

2. **Checking only dependency versions and missing structural claims.** The practitioner catches the framequill, gridmath, and infer-rt version differences but does not verify the place of the bindings, the JSON claim, or the claim that tensorlite is the ONNX backend. Structural corrections are often higher-impact than version corrections because they change the implementation approach, not just a version pin.

3. **Assuming "doc says missing" means "genuinely missing."** The doc says no model registry and no drift monitoring. The practitioner takes this at face value. But `src/model_store.rs` and `src/watch/simple.rs` exist with working code. Review note 16 (see the atom) shows the same pattern: 5 issues claimed capabilities were "missing" but a code audit revealed ~60% already existed.

## Extensions

1. **Stale issue tracker audit.** Take 5 open issues of a project that you can read, each of which says that something is missing. Audit each issue against the code and make a table: still valid, partly done, or stale. (In review note 16, about 60% of the claimed gap already existed.)

2. **Architecture doc with internal contradictions.** Add claims that contradict each other within the same document (e.g., "tensorlite provides ONNX inference" in the Dependencies section vs "ONNX inference uses the infer-rt crate" in the Capabilities section). The practitioner must detect the internal contradiction as a signal that the document was written incrementally without verification.

3. **Write the corrected document.** After producing the correction list, the practitioner rewrites the architecture document to reflect the actual codebase state. Score on whether every factual claim in the rewrite is verifiable against the source files, with file:line references for each.
