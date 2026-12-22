---
atom_id: SC-P-047
name: Apply recursive Dual Plane to educational design
craft_layer: practitioner
destination: forge
craft_areas: [attend-how, intervene-how]
applications: [COE]
spec_lineage:
  - CARE § 02-architecture/01-dual-plane — Trust Plane / Execution Plane canonical definition
  - CO § Step 1 Domain Analysis — COE Spectrum (instructor as Trust Plane, student as Execution Plane)
  - CO § COE Principle 8 Authentic Voice — Trust Plane contributions reveal authentic engagement
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Each level increases the student's CO Architect responsibility while simultaneously increasing the assessment surface. Level 1 assesses only Trust Plane contributions (judgment within constraints). Level 4 assesses the student's ability to create institutional knowledge for others."
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "The dual workflow mirrors COE's recursive application of the Dual Plane model."
  - path: terrene/foundation/docs/02-standards/care/02-architecture/01-dual-plane.md
    polarity: POSITIVE
    quote: "The Trust Plane belongs to humans. It is where the following live: Accountability... Values... Boundaries... Social contracts... No AI agent operates in the Trust Plane. No algorithm sets boundaries."
evidence_note: "Draft. Cites design sources only: the COE and CARE specs. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the CARE planes, principles, and verification categories, and the COE statement that its dual workflow mirrors a recursive use of the Dual Plane. This atom's own suggestions, untested: the detailed mapping of instructor and student onto the planes, how the boundary moves at Levels 2 to 4, and the test for whether a criterion grades process or output.

When designing an AI-assisted educational assessment, explicitly map the CARE Dual Plane Model onto the instructor-student relationship. The instructor occupies the Trust Plane: they define the rubric, set the constraint envelope, choose the assessment criteria, and establish calibration anchors. The student occupies the Execution Plane: they make prompts, exercise judgment, redirect the AI when it errs, and produce deliverables — all within the instructor's constraints. The assessment then evaluates the quality of the student's Trust Plane contributions (their decisions, corrections, redirections) rather than the Execution Plane output (the polished deliverable the AI helped produce).

The COE spec states the recursion in one sentence; this atom develops it. The same Dual Plane structure that governs AI governance in CARE also governs teaching. The instructor constrains the student's AI interaction the same way a trust authority constrains an agent's execution. When the instructor defines guardrails and the student operates within them, the educational relationship IS a Trust Plane / Execution Plane separation. When the assessment grades the student's judgment calls rather than the AI's output, it is measuring Trust Plane contribution quality — the same quality dimension CARE identifies as uniquely human.

This atom treats the recursion as architectural, not metaphorical. In production CO systems, the Trust Plane defines constraint envelopes and the Execution Plane operates within them. In COE, the instructor defines the constraint envelope (rubric, model constraint, scope boundary, workflow structure) and the student operates within it. The student's interaction with the AI is itself an Execution Plane activity, but the student's decisions about how to steer that interaction — when to redirect, when to reject, when to push back — are Trust Plane contributions. Assessment at every COE Spectrum level evaluates these Trust Plane contributions, not the AI's execution output.

The recursion deepens across the COE Spectrum. At Level 1, the instructor owns the entire Trust Plane and the student's only Trust Plane contributions are judgment calls within fixed constraints. At Level 2, the student begins defining parts of the Trust Plane (agent configuration, knowledge base construction). At Level 3, the student defines the constraints themselves. At Level 4, the student must construct a Trust Plane that works for someone else — the ultimate recursive test, because designing a Trust Plane requires understanding why each constraint exists and how it serves a different person's needs. Each level shifts the Trust Plane boundary toward the student.

## When it fires

Three trigger conditions:

1. An instructor or assessment designer is creating an AI-assisted assignment and needs to decide what to grade. The default instinct is to grade the final output (the memo, the analysis, the report). This atom fires to redirect: grade the student's orchestration of the AI, not the AI's output. The Dual Plane mapping makes this concrete — Trust Plane contributions (decisions, redirections, corrections) are what the rubric should measure.

2. A curriculum designer is reviewing existing AI-assisted assessments and finds that rubric criteria grade output quality (depth, accuracy, polish) rather than process quality (questioning strategy, redirection effectiveness, contradiction recognition). The Dual Plane mapping diagnoses the problem: the assessment is measuring Execution Plane output when it should be measuring Trust Plane contributions.

3. An instructor is moving from one COE Spectrum level to another and needs to understand what changes structurally. The Dual Plane mapping shows that what changes is the Trust Plane boundary: who owns which constraints shifts, and the rubric must shift to assess the newly student-owned Trust Plane dimensions.

## What it serves

CARE § 02-architecture/01-dual-plane establishes the canonical separation. The Trust Plane is "the Human Domain" where "Accountability... Values... Boundaries... Social contracts" live. "No AI agent operates in the Trust Plane. No algorithm sets boundaries. No model decides what matters. Humans do this work because it requires judgment — the kind of judgment that comes from lived experience, organizational memory, and moral reasoning that no current AI system possesses." The Execution Plane is "the shared domain — humans can observe, intervene, and redirect at any time, while AI handles the process work that humans have authorized."

The CARE spec defines five architectural principles that govern the Dual Plane:

1. **Trust Flows Down, Observation Flows Up** — trust and authority flow from the Trust Plane into execution; observations, metrics, and escalations flow from the Execution Plane up to human observers.
2. **Constraints Are Never Self-Modified** — an AI agent cannot expand its own constraint envelope; if it needs broader authority, it must escalate.
3. **The Trust Plane Is Always Accessible** — humans can inspect, modify, or revoke any Trust Plane configuration at any time.
4. **Execution Is Observable by Default** — everything in the Execution Plane is visible to authorized humans; transparency is architectural, not optional.
5. **Separation Is Not Isolation** — the planes are separate but connected via the Trust Verification Bridge.

This atom applies all five to educational design. Principle 1: the instructor's rubric and constraints define what the student may do (trust flows down), and the deliberation log surfaces the student's process for the instructor to evaluate (observation flows up). Principle 2: the student cannot modify the rubric, change the model constraint, or override critical guardrails. Principle 3: the instructor can inspect, adjust, or revoke constraints mid-assessment. Principle 4: every student action in the AI session is logged and reviewable — there is no opaque interaction. Principle 5: the instructor does not simply hand off the assignment and vanish; the constraint envelope connects instructor intent to student action, and observation flows keep the relationship active.

COE applies this structure recursively to education. The COE spec states: "The dual workflow mirrors COE's recursive application of the Dual Plane model." The dual workflow is the student workflow (five phases) alongside the instructor assessment workflow (four phases). The spec stops there. This atom fills in the mapping: the instructor's side sets and checks the standards (Trust Plane), and the student's side does the work within them (Execution Plane). The student's Trust Plane contributions — the judgment calls they make within that bounded space — then become the assessment surface.

The COE spec is explicit about what gets assessed at each level: "Level 1 assesses only Trust Plane contributions (judgment within constraints). Level 4 assesses the student's ability to create institutional knowledge for others." This means the COE Spectrum is not about making the task harder within the same assessment dimension. It is about progressively transferring Trust Plane ownership to the student. At Level 1, the student contributes judgment within someone else's Trust Plane. At Level 4, the student constructs a Trust Plane that enables someone else to contribute judgment. The same architectural pattern — Trust Plane defines constraints, Execution Plane operates within them — recurses at every level, with the student moving from operator to architect.

The Trust Verification Bridge from CARE can be carried into COE as well, though the COE spec does not do so. The CARE spec describes four verification categories: auto-approved (within envelope, logged but not delayed), flagged (near boundary, executed but highlighted), held (exceeds soft limit, queued for human approval), and blocked (violates hard constraint, rejected). In COE, the same gradient applies to student actions within an assessment. A student who asks the AI a question within scope is auto-approved. A student whose query approaches the scope boundary triggers a soft reminder (flagged). A student who attempts to use an out-of-scope data source is blocked by the guardrail. The verification gradient gives the student structured freedom: not binary allow/deny but a spectrum of constraint response that teaches awareness of boundaries, not just compliance with them.

CO § COE and Principle 8 (Authentic Voice) connects the Dual Plane to assessment validity. The spec states that "the deliberation log IS the assessment artifact" and that "COE makes authentic engagement the thing being measured." The COE spec's Principle 8 section is explicit: "COE is uniquely positioned on Principle 8 because the entire framework is designed to make student-AI collaboration transparent and assessable... Unlike other CO domains where authentic voice preservation protects against false detection, COE makes authentic engagement the thing being measured. The COE Spectrum (4 levels) progressively increases student responsibility for demonstrating genuine intellectual direction."

Trust Plane contributions — redirections, corrections, decisions to reject AI output — are inherently authentic because they require the student to exercise judgment the AI cannot supply. A student who accepts everything the AI produces has zero Trust Plane contributions. A student who catches an error, pushes back, and redirects the analysis has demonstrated the exact quality the Trust Plane was designed to surface: human judgment that no algorithm can substitute. This is the case for the mapping: without something like it, the assessment has no principled way to distinguish student contribution from AI output, and AI-resilience depends on being able to make that distinction structurally.

## Evidence walkthrough

- **COE spec, Spectrum section** (POSITIVE) — The spec defines four levels where "each level increases the student's CO Architect responsibility while simultaneously increasing the assessment surface." This atom's claim is that each level shifts the Trust Plane boundary. Level 1 places the entire Trust Plane with the instructor and assesses "only Trust Plane contributions (judgment within constraints)." Level 4 requires the student to construct a Trust Plane for someone else. This is the recursive Dual Plane in its purest form: the same structural pattern governs governance (CARE), codegen (COC), research (COR), and education (COE), with each domain instantiating the Trust/Execution separation for its own practitioners.

- **COE spec, Layer 4 reference** (POSITIVE) — The spec describes separate student and instructor workflows and states explicitly: "The dual workflow mirrors COE's recursive application of the Dual Plane model." This is the spec's own language for the recursive pattern. The rest of this paragraph is this atom's reading. The instructor workflow (calibration → AI scoring → review → moderation) operates in the Trust Plane, establishing and verifying standards. The student workflow (setup → exploration → development → refinement → submission) operates in the Execution Plane, producing work within constraints. The workflows are parallel but not symmetric: the Trust Plane workflow governs the Execution Plane workflow, not the reverse.

- **CARE Dual Plane spec** (POSITIVE) — The canonical definition establishes five architectural principles: "Trust Flows Down, Observation Flows Up," "Constraints Are Never Self-Modified," "The Trust Plane Is Always Accessible," "Execution Is Observable by Default," and "Separation Is Not Isolation." All five apply recursively to education. Trust flows down: the instructor's rubric and constraints define what the student may do. Observation flows up: the deliberation log surfaces the student's process for the instructor to evaluate. Constraints are never self-modified: the student cannot change the rubric or the model constraint. The Trust Plane is always accessible: the instructor can inspect, modify, or revoke constraints mid-assessment. Execution is observable: every student action in the AI session is logged and reviewable.

## How to drill it

Give the practitioner a specific assessment scenario (e.g., a graduate course where students use AI to draft a policy brief). The practitioner must:

1. **Draw the Dual Plane diagram for the assessment.** Label the Trust Plane (instructor-defined elements: rubric criteria, model constraint, scope boundaries, workflow structure, grading calibration anchors) and the Execution Plane (student activities: prompting the AI, analyzing output, making corrections, producing the deliverable). Draw the observation flow (deliberation log) from Execution Plane to Trust Plane.

2. **Identify which student behaviors are Trust Plane contributions vs Execution Plane outputs.** Trust Plane contributions: redirections (student tells the AI it is wrong and specifies why), corrections (student edits AI output based on their own domain knowledge), constraint adherence decisions (student chooses to stay within scope rather than wander), rejection decisions (student discards an AI suggestion and explains the reason). Execution Plane outputs: the final deliverable, the AI's generated text, formatting and citation mechanics.

3. **Design rubric criteria that assess Trust Plane contribution quality, not output quality.** Each rubric criterion must name a specific Trust Plane behavior and describe what developing/proficient/distinguished looks like for that behavior. The criterion must be unscorable without reading the deliberation log — if it can be scored from the final output alone, it is an output-quality criterion and does not belong.

4. **Explain what breaks when the assessment grades output without grading process.** The practitioner must articulate the specific failure: output-only grading is trivially AI-completable because a more powerful model produces better output, and the student's contribution becomes invisible. The AI-resilience argument depends on grading Trust Plane contributions because no model improvement can substitute for the student's judgment.

Score: 3 points for a correct Dual Plane diagram with all elements labeled and observation flow drawn, 3 points for accurately distinguishing Trust Plane contributions from Execution Plane outputs (at least 3 of each identified correctly), 3 points for rubric criteria that are genuinely unscorable without the deliberation log, 2 points for the failure-mode explanation that articulates the AI-resilience dependency on Trust Plane assessment. Minus 2 points for any rubric criterion that grades output polish, factual accuracy of the deliverable, or any property scorable from the final output alone.

## Common failure mode

The practitioner draws the Dual Plane diagram correctly but then writes rubric criteria that grade Execution Plane outputs. "Quality of analysis (depth, accuracy, insight)" grades the AI's output. "Quality of redirection strategy (did the student catch errors and specify corrections?)" grades the student's Trust Plane contribution. The diagnostic test: can this criterion be scored by a blind reviewer who sees only the final deliverable and not the deliberation log? If yes, it grades the Execution Plane. If no, it grades the Trust Plane. Every Level 1 criterion must require the deliberation log to score.

A second failure mode: the practitioner treats the recursive Dual Plane as a metaphor rather than an architectural claim. They say "it is like the instructor is the Trust Plane" rather than "the instructor IS the Trust Plane — they define accountability, values, boundaries, and social contracts for the assessment, which is exactly what CARE § 02-architecture/01-dual-plane specifies the Trust Plane does." On this atom's reading, the recursion is structural: the five architectural principles (trust flows down, observation flows up, constraints never self-modified, trust plane always accessible, execution observable by default) apply literally, not analogically. The fix is to verify each principle against the educational design and confirm it holds architecturally.

A third failure mode: the practitioner applies the Dual Plane only at Level 1 and does not articulate how the Trust Plane boundary shifts across the spectrum. At Level 1 the instructor owns the full Trust Plane. At Level 2 the student begins owning Layer 1 (agents) and Layer 2 (knowledge) — these are now student-owned Trust Plane elements that the rubric must assess as design quality, not just execution quality. Failing to track the boundary shift produces a rubric that stays static across levels when the assessment surface should be widening.

## Related atoms

- SC-P-035 (Level 1 — full constraint) — the clearest recursive Dual Plane instantiation: the instructor defines all constraints (full Trust Plane ownership), the student's Trust Plane contributions (judgment within constraints) are all that is assessed
- SC-P-039 (meta-competency progression) — each spectrum level shifts the Trust Plane boundary, which is the recursive Dual Plane in motion across a course
- SC-P-048 (deliberation log assessment) — the deliberation log captures Trust Plane contributions; this atom provides the architectural rationale for why the log is the assessment artifact
- SC-P-032 (margin note as deliberation) — the COR parallel to educational deliberation: margin notes in research serve the same Trust Plane function as redirections in educational assessment
- SC-P-034 (overclaim prevention) — the Trust Plane must not overclaim what the student contributed; overclaim breaks the Dual Plane separation by attributing Execution Plane outputs to the student's Trust Plane judgment
- SC-P-036 (Level 2 — partial freedom) — the first boundary shift: the student begins owning Trust Plane elements (agent design, knowledge base), and the rubric must assess design quality as a Trust Plane contribution
