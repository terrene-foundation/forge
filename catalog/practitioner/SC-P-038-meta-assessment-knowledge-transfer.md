---
atom_id: SC-P-038
name: Design a meta-assessment for knowledge transfer to others
craft_layer: practitioner
destination: forge
craft_areas: [decide, attend-how]
applications: [COE]
spec_lineage:
  - CO § Step 1 Domain Analysis — COE Spectrum Level 4 (Meta)
  - CO § 8 Principles — Principle 8 Authentic Voice (student's design must enable authentic voice in others)
  - PACT § Operating Envelopes — student defines operating envelopes for others
journal_evidence:
  - path: atelier/co-education/.claude/agents/instructor/rubric-builder.md
    polarity: POSITIVE
    quote: "Descriptors must be behavioral, not comparative. 'Demonstrates comprehensive analysis of three or more perspectives' not 'Better than most submissions.'"
evidence_note: "Draft. Cites one design source, an agent definition that covers only rubric quality; the transfer assessment rests on the COE spec in spec_lineage. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the Level 4 definition (the student builds a setup for someone else, and its usability by others is assessed) and the rubric-quality standards. This atom's own suggestions, untested: the blind-trial protocol, the 60% weighting, the student's absence from the trial, and the reading of Principle 8 at one remove.

Design an assessment at COE Spectrum Level 4 (Meta) where the student creates a complete CO setup for SOMEONE ELSE to use. The assessment measures not whether the student's work is good, but whether someone else can successfully use the student's design without the student's help. This inverts the standard assessment question from "did you demonstrate competence?" to "did you transfer competence?" — knowledge transfer, not knowledge demonstration.

At Level 4, the student designs everything a Level 1 instructor would design: agent configurations, knowledge bases, guardrails, workflows, learning mechanisms, rubrics, and a teacher/user guide. But the student designs these for a domain they are not the end user of — for someone else's course, someone else's team, someone else's problem. The gap between "I can use CO well" (Level 3) and "I can make others use CO well without my help" (Level 4) is the gap between expertise and institutional knowledge authoring.

## When it fires

Two trigger conditions:

1. The student has demonstrated Level 3 competence (full-freedom constraint design for their own work) and the learning outcome requires knowledge transfer — the ability to author reusable institutional knowledge, not just apply it. This fires in graduate courses, teaching assistantships, and professional programmes where the exit outcome is "can you make others competent?"
2. The educational context requires students to author specifications, operating manuals, or onboarding materials that other people will actually use. The student is then authoring a spec that other practitioners will rely on, which is what Level 4 assesses.

## What it serves

COE § Step 1 Domain Analysis defines Level 4 (Meta): the instructor defines "Nothing," the student defines "Setup for SOMEONE ELSE," and what is assessed is "Setup usability by others (knowledge transfer)." The meta-competency tested is "designing constraints that transfer knowledge to others" — the highest level of the COE Spectrum.

CO § Principle 8 (Authentic Voice) can be read one step further at Level 4. The spec does not spell this out; the reading is this atom's. The student's design must enable authentic voice in the USERS of their design, not just in their own work. A Level 4 artifact that constrains its users into producing formulaic output fails Principle 8 even if the student's design process was genuinely creative. The student must solve the authentic-voice problem at one remove: "how do I design constraints that leave room for my users' genuine intellectual direction?"

PACT (spec) § Operating Envelopes defines envelope dimensions (Financial, Operational, Temporal, Data Access, Communication) that constrain agent action. At Level 4, the student defines operating envelopes for others — they set the boundaries within which another person's agents will operate. This is governance authoring: the student becomes the authority that defines what another practitioner's system can and cannot do.

## Evidence walkthrough

- **rubric-builder.md** (POSITIVE) — The rubric builder agent specifies quality standards for rubrics, which this atom applies to rubrics written by Level 4 students: "Descriptors must be behavioral, not comparative. 'Demonstrates comprehensive analysis of three or more perspectives' not 'Better than most submissions.'" At Level 4, the student authors rubrics, not just responds to them. The student must produce criteria that are "specific, observable behaviors or qualities at each level for each criterion" and performance levels where "a marker cannot reliably distinguish between two adjacent levels, the descriptors are too vague." This is a concrete skill: writing rubric descriptors that achieve inter-rater reliability. The Level 4 assessment evaluates whether the student's rubric WORKS — whether a blind marker using the rubric produces consistent scores.

## How to drill it

The practitioner designs a Level 4 assessment for a specific course context. Then:

1. Define what the student must produce for someone else: a complete CO setup (agents, knowledge base, guardrails, workflow, learning mechanism), a rubric with calibration anchors, and a user guide. Specify the "someone else" concretely — a colleague, a junior class, a different department.
2. Define the blind-trial protocol: how will you test whether the student's design works WITHOUT the student's help? The blind reviewer (colleague, TA, student from another section) attempts to use the student's setup. The student cannot explain, clarify, or fix anything during the trial.
3. Define the assessment criteria. This drill puts at least 60% of the weight on whether the blind reviewer SUCCEEDED — not on how elegant the student's design is. Elegance without transfer is Level 3, not Level 4.
4. Design the rubric the student must produce. The student's rubric is itself assessed for quality: are the criteria behavioral? Are the performance levels distinguishable? Do the weightings reflect the learning outcomes?
5. Identify the specific Principle 8 (Authentic Voice) risk at Level 4: can the student's design be used by someone with a different working style without forcing them into the student's preferred patterns?

Scoring: blind-trial design specificity (is the trial protocol executable without ambiguity?), assessment weight on transfer success (is the majority of the grade on whether the colleague succeeded?), rubric-quality criteria (does the practitioner know how to evaluate the student's rubric?), Principle 8 risk identification (did the practitioner name a real authentic-voice risk specific to Level 4?).

## Common failure mode

The practitioner designs a Level 4 assessment that grades the student's artifact instead of grading the transfer outcome. Telltale sign: the rubric has criteria like "thoroughness of documentation," "quality of agent design," or "comprehensiveness of guardrails" — all of which evaluate the student's work product, not whether someone else can use it. The correct criteria are: "blind reviewer successfully completed a task using the student's setup," "blind reviewer's output met quality thresholds without student assistance," "blind reviewer reported no ambiguities that required clarification." The artifact's quality is a means to the transfer outcome, not the assessment target.

A second failure mode: the practitioner allows the student to be present during the blind trial ("in case the reviewer has questions"). This converts Level 4 back into Level 3 — the student provides just-in-time clarification that compensates for gaps in the design. The whole point of Level 4 is that the design must stand on its own. If the reviewer has questions, that is assessment data: the design failed to transfer that piece of knowledge.

## Related atoms

- SC-P-037 (Level 3 — prerequisite): Level 3 teaches full-freedom constraint design for the student's own work. Level 4 adds the transfer requirement.
- SC-P-039 (meta-competency progression): the four levels as a coherent pedagogical design.
- SC-A-001 (codify with explicit NOT-codified): the Level 4 student must decide what to include in their setup and what to deliberately exclude — the same judgment as codify's "promote vs. don't promote" decision.
- SC-B-003 (variant classification): if the student's setup may serve users in different contexts (e.g., different class sizes, different disciplinary norms), the student must identify which elements are universal and which are variant — the same judgment as COC's global-vs-variant classification.
- SC-P-032 (margin note as deliberation): the student's user guide should include margin notes explaining non-obvious design decisions so the blind reviewer understands the reasoning, not just the instructions.
