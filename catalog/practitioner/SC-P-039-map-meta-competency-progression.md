---
atom_id: SC-P-039
name: Map meta-competency progression across spectrum levels
craft_layer: practitioner
destination: forge
craft_areas: [attend-how, intervene-how]
applications: [COE]
spec_lineage:
  - CO § Step 1 Domain Analysis — COE Spectrum (full 4-level progression)
  - CO § Step 1 Domain Analysis — Meta-competency progression (operating → designing → designing constraints → teaching)
  - CARE § 02-architecture/01-dual-plane — Trust Plane / Execution Plane boundary shifts per level
journal_evidence: []
evidence_note: "Draft. Cites no evidence entry; rests on the COE and CARE specs in spec_lineage. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the four levels, who defines what at each, the meta-competency per level, and the traditional-education parallel. This atom's own suggestions, untested: the mapping of each level to a Trust Plane boundary, the readiness indicators, and the test for a fake progression.

When designing a multi-assessment course, map each assessment to a specific COE Spectrum level (1-4) and verify that the four assessments form a coherent meta-competency progression. The COE Spectrum defines four levels of student freedom, each testing a different meta-competency:

| Level               | Meta-competency                     | Instructor defines           | Student defines            | Traditional parallel    |
| ------------------- | ----------------------------------- | ---------------------------- | -------------------------- | ----------------------- |
| 1 — Full Constraint | Operating within constraints        | Everything (all 5 CO layers) | Only prompts and decisions | Following instructions  |
| 2 — Partial Freedom | Designing within constraints        | L3 guardrails, L4 workflow   | L1 agents, L2 knowledge    | Designing experiments   |
| 3 — Full Freedom    | Designing the constraints           | Nothing (minimal safety)     | Everything                 | Designing methodologies |
| 4 — Meta            | Designing constraints that transfer | Nothing                      | Setup for someone else     | Teaching others         |

The progression is not about making the task harder in the same dimension. Each level shifts the Trust Plane / Execution Plane boundary. At Level 1, the instructor owns the entire Trust Plane (all constraint definitions, all knowledge access controls, all escalation policies). At Level 4, the student owns the Trust Plane AND must design it so that a different person can operate effectively within it. The meta-competency at each level is qualitatively different, not quantitatively harder.

The practitioner must also identify readiness indicators: observable signals that a student has mastered the current level's meta-competency and is ready for the next. A student who produces excellent output within Level 1 constraints but cannot explain WHY those constraints exist is not ready for Level 2, where they must design some of the constraints themselves.

## When it fires

Three trigger conditions:

1. An instructor is designing a course with multiple major assessments and needs to sequence them so that each assessment tests a genuinely different capability — not just the same capability at greater difficulty.
2. A curriculum reviewer is auditing an existing course and notices that assessments at different "levels" actually test the same meta-competency (e.g., all four assessments test output quality within instructor-defined constraints — that is four Level 1 assessments wearing different labels).
3. A student is struggling at a particular level and the instructor needs to diagnose whether the student lacks the meta-competency for that level or was simply not ready to leave the previous level.

## What it serves

CO § Step 1 Domain Analysis defines the COE Spectrum as "the central pedagogical design of COE" with four levels that change "what the instructor defines vs. what the student defines." The spec is explicit about the meta-competency tested at each level: "Level 1: Operating within constraints (most stable — robust to AI advancement). Level 2: Designing within constraints. Level 3: Designing the constraints themselves. Level 4: Designing constraints that transfer knowledge to others." The spec also connects the progression to the Dual Plane: "Level 1 assesses only Trust Plane contributions (judgment within constraints). Level 4 assesses the student's ability to create institutional knowledge for others."

CARE § 02-architecture/01-dual-plane establishes the Trust Plane as "the Human Domain" where accountability, values, boundaries, and social contracts live — "No AI agent operates in the Trust Plane. No algorithm sets boundaries." The spectrum progression systematically transfers Trust Plane ownership from instructor to student. At Level 1, the instructor holds the entire Trust Plane. At Level 4, the student must construct a Trust Plane that works for someone else — the hardest meta-competency because it requires understanding not just what constraints to set, but why those constraints serve a different person's needs.

## Evidence walkthrough

This atom has spec mooring but no cited entry showing the progression being designed or taught (no evidence in corpus as of 2026-12-22). It rests on the two spec passages quoted in "What it serves":

- **COE spec § COE Spectrum** — Names one meta-competency per level, from "Operating within constraints" to "Designing constraints that transfer knowledge to others." The table in "The move" follows this list. The spec makes the four levels different in kind, which is why this atom tests for a shift in layer ownership and not for harder tasks.

- **CARE § 02-architecture/01-dual-plane** — Defines what the Trust Plane holds. That definition is what lets the practitioner state, for each level, which part of the Trust Plane has moved from instructor to student.

The readiness indicators and the "same split means a fake progression" test are inferences this atom draws, not quotations from the spec. Treat them as design guidance until teaching evidence confirms or corrects them.

## How to drill it

Given a course domain and student population, design four assessment briefs (one per spectrum level) that form a coherent progression:

1. For each assessment, specify which CO layers the instructor defines and which the student defines.
2. Identify the meta-competency tested at each level and write one rubric criterion per level that captures it.
3. Map the traditional-education parallel (following instructions → designing experiments → designing methodologies → teaching) to specific assessment activities.
4. Identify readiness indicators that signal a student is ready to progress from one level to the next.
5. Verify that the four assessments test genuinely different meta-competencies (not the same skill at four difficulty levels).

Scoring: coherence of the 4-assessment progression (does each level test a qualitatively different meta-competency?), Trust Plane boundary accuracy (are the instructor-defines / student-defines splits correct per the COE Spectrum table?), readiness indicator quality (are they observable, not just aspirational?), and rubric criterion specificity (does each criterion distinguish the level's meta-competency from adjacent levels?).

## Common failure mode

The practitioner designs four assessments that are actually four variants of Level 1 or Level 2 — the task gets harder, but the student's relationship to the constraints does not change. A "beginner" assessment where the student writes a report within instructor constraints, an "intermediate" assessment where the student writes a longer report within the same constraints, and an "advanced" assessment where the student writes an even longer report within the same constraints is three Level 1 assessments, not a progression through L1→L2→L3. The test: if the instructor-defines / student-defines split is identical across all four assessments, the progression is fake. Each level MUST shift which CO layers the student owns.

A second failure mode is designing a Level 4 assessment that is actually Level 3 with a presentation. Level 4 requires the student to design a CO setup that someone else can use effectively. If the "teaching" component is a slide deck explaining what the student did (retrospective), it is Level 3 with a presentation. If the component is a working CO configuration that a different student can operate without the author's help (prospective), it is Level 4.

## Related atoms

- SC-P-035 (Level 1 assessment design), SC-P-036 (Level 2), SC-P-037 (Level 3), SC-P-038 (Level 4) — each level's specific assessment design; this atom covers the progression across all four
- SC-A-009 (progressive disclosure architecture) — the spectrum IS progressive disclosure applied to assessment: each level reveals more of the CO architecture to the student
- SC-P-005 (friction gradient inversion) — the quality standard stays constant across levels while the student's design space widens
- SC-B-017 (verification gradient zone assignment) — each spectrum level has a different verification requirement; Level 1 verifies output quality, Level 4 verifies transferability
