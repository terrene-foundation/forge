---
atom_id: SC-P-036
name: Design a partial-freedom assessment (Spectrum Level 2)
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how]
applications: [COE]
spec_lineage:
  - CO § Step 1 Domain Analysis — COE Spectrum Level 2 (Partial Freedom)
  - CO § Layer 1 Intent — Agent specializations (student-defined at Level 2)
  - CO § Layer 2 Context — Knowledge hierarchy (student-constructed at Level 2)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| 2 | Partial Freedom | L3 guardrails, L4 workflow | L1 agents, L2 knowledge | Agent design + knowledge base + output |"
  - path: atelier/co-education/.claude/agents/instructor/assessment-designer.md
    polarity: POSITIVE
    quote: "Assessments resist trivial AI completion when they: Require context-specific application (the student's own data, their institution, their clinical placement), Involve process documentation (showing the reasoning journey, not just the destination)"
evidence_note: "Draft. Cites design sources only: the COE spec and an agent definition. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the Level 2 split (instructor defines guardrails and workflow, student defines agents and knowledge), what is assessed, and the AI-resilience strategies. This atom's own suggestions, untested: the readiness indicators, the three rubric dimensions' wording, the boundary and domain-specificity tests, and the three design principles.

Design an assessment task at COE Spectrum Level 2 (Partial Freedom): the instructor locks Layer 3 (guardrails — what the system must not violate) and Layer 4 (workflow — how the student proceeds through phases and gates), while the student defines Layer 1 (which agent specializations to configure and how to route tasks between them) and Layer 2 (which documents, datasets, and domain expertise to load into the knowledge base, and how to structure that knowledge in a progressive-disclosure hierarchy).

The assessment surface expands from "quality of thinking within constraints" (Level 1) to three dimensions: (1) did the student design appropriate agent specializations for the domain — not just "use a research agent" but specific specializations that reflect domain understanding? (2) did the student construct a comprehensive, discipline-appropriate knowledge base — with a hierarchy that distinguishes session-level context from on-demand reference from deep reference? (3) does the output demonstrate genuine analytical skill that flows demonstrably from the agent design and knowledge base choices?

The instructor authors rubric criteria for all three dimensions, plus an AI-resilience analysis showing that the assessment resists trivial AI completion. The key AI-resilience mechanism at Level 2 is that the student's agent design and knowledge base choices are context-specific — the student must justify them. An AI can write a plausible configuration, also a domain-specific one if it knows the domain, so the documents alone prove little. What an instructor can check is the reasons: what the student changed and why, and whether the claims follow from the loaded sources.

## When it fires

When an instructor moves beyond fully-constrained assignments (Level 1) and wants students to exercise design judgment within a bounded problem space. The trigger is the pedagogical readiness signal: students have demonstrated competence operating within full constraints and are ready to make design decisions about which agents to deploy and what knowledge to load.

The COE Spectrum meta-competency at Level 2 is "designing within constraints" — the student is no longer just following instructions but making architectural choices about their own CO setup, while the instructor retains control of the safety boundaries and process structure. This mirrors the progression the COE spec describes: "Following instructions → Designing experiments → Designing methodologies → Teaching."

Readiness indicators that the cohort is ready for Level 2: students consistently produce quality work within Level 1 constraints without needing to be corrected on constraint compliance; students begin asking "why this agent and not another?" or "could I use different sources?" — signals that they are ready to own those decisions. Anti-pattern: moving to Level 2 before Level 1 is solid produces students who cannot distinguish between design freedom and constraint violation — they exercise freedom in Layer 3 (guardrails) when they should only exercise it in Layer 1 and Layer 2.

## What it serves

COE Spectrum Level 2 is the pedagogical inflection point where assessment shifts from measuring execution to measuring design. CO § Step 1 Domain Analysis defines the four-level spectrum as the central pedagogical design of COE, with Level 2 explicitly splitting layer ownership: the instructor defines "L3 guardrails, L4 workflow" and the student defines "L1 agents, L2 knowledge." The spec does not explain the split. One reading is that it gives the student ownership of the two layers that require domain understanding (which agents to use, what knowledge to load) while the instructor retains the two layers that require pedagogical authority (what constraints protect academic integrity, what process structure ensures quality).

CO § Layer 1 Intent defines two student-facing agents, Domain Expert and Methodology Guide, which the instructor configures by default. At Level 2 that design work passes to the student, who decides which specializations their domain requires. The five assessment agents stay on the instructor's side. CO § Layer 2 Context defines the knowledge hierarchy (Assignment Brief → Rubric → Disciplinary Conventions → Methodology Guide → Assessment Context) that at Level 2 the student must construct rather than inherit. The hierarchy follows the same progressive-disclosure pattern as COC's CLAUDE.md → rules/ → skills/ → full docs: what is loaded at session start, what is loaded on demand, what is deep reference.

The assessment-designer agent in COE lists an AI-resilience analysis among the five things to specify for every assessment, at any level. This ensures the instructor has explicitly reasoned about how the assessment performs when students use AI — not as an afterthought but as a design constraint that shapes the rubric.

Constructive alignment (the assessment-designer's core framework) at Level 2 means: the learning outcome is "design within constraints," the teaching activity gives students practice making agent and knowledge base choices within instructor-defined boundaries, and the assessment directly measures those choices. The alignment breaks when the assessment only measures the output (analysis quality) without separately assessing the design decisions (agent specializations and knowledge base construction) — because a student who copies another student's agent configuration and knowledge base could produce a decent analysis without exercising the design competency the learning outcome requires.

## Evidence walkthrough

- **co-for-education.md** (POSITIVE) — The COE spec defines the Spectrum table with four levels of student freedom (§ "The COE Spectrum: Four Levels of Student Freedom"). Level 2 (Partial Freedom) assigns Layer 1 and Layer 2 to the student while the instructor retains Layer 3 and Layer 4. The meta-competency tested is "designing within constraints" — the second of four listed, between operating within constraints (Level 1) and designing the constraints themselves (Level 3). The spec also notes that "each level increases the student's CO Architect responsibility while simultaneously increasing the assessment surface. Level 1 assesses only Trust Plane contributions (judgment within constraints)." At Level 2, the assessment surface expands to include the student's design decisions about agents and knowledge. The spec's student-facing agents (Domain Expert, Methodology Guide) and its knowledge hierarchy (Assignment Brief → Rubric → Disciplinary Conventions → Methodology Guide → Assessment Context) are natural starting points for that design.

- **assessment-designer.md** (POSITIVE) — The COE assessment-designer agent defines the assessment design framework: every assessment must specify the learning outcomes assessed, the task description, the conditions, the rubric, and an AI-resilience analysis. At Level 2, the AI-resilience analysis is the critical design element. The agent specifies six strategies that resist trivial AI completion. Two are directly relevant to Level 2: "require context-specific application (the student's own data, their institution, their clinical placement)" and "involve process documentation (showing the reasoning journey, not just the destination)." At Level 2, the student's agent design and knowledge base construction are inherently context-specific — a pharmaceutical supply chain requires different agent specializations than an automotive supply chain, and that difference depends on domain understanding, not prompting skill. The process documentation requirement maps to the design rationale: the student must explain why each agent exists and why each source was loaded at each tier. The assessment-designer also specifies that every assessment must "flag when an assessment is vulnerable to AI completion and suggest modifications" — at Level 2, this means checking whether the agent design and knowledge base choices can be generated from the assignment brief alone (vulnerable) or require domain knowledge beyond the brief (resilient).

## How to drill it

The practitioner designs a Level 2 assessment for a graduate course in a specified domain. The four deliverables test whether the practitioner can hold the Level 2 invariant: the design freedom is real (not collapsed to Level 1 by over-constraining), the constraints are real (not collapsed to Level 3 by under-constraining), the rubric assesses the design (not just the output), and the assessment resists trivial AI completion (through domain-specificity, not through access restriction).

The drill provides:

- **Given**: A domain, a course level, and a learning outcome.
- **Given**: Layer 3 guardrails (data source restrictions, scope boundaries, ethical constraints) and Layer 4 workflow (phased process with defined gates).

The practitioner must produce:

1. **Assessment task description** (150-200 words) — what the student must design (agent specializations) and construct (knowledge base), with the instructor-defined guardrails and workflow stated explicitly. The task description must make the design freedom explicit — students must understand that choosing agents and building the knowledge base IS the assessment, not just a prerequisite to the real work.
2. **Rubric with three dimensions** — agent design quality (appropriateness of specializations, coverage of the domain's competency areas, justification for routing logic), knowledge base quality (comprehensiveness, discipline-appropriateness, source credibility, hierarchy structure), and output quality (analytical depth, constraint compliance, genuine insight that flows demonstrably from the design choices).
3. **AI-resilience analysis** — how does this assessment perform if a student uses AI to complete it? What specific mechanism at Level 2 makes trivial AI completion difficult? What would a "fake" submission look like (generic agent names, untailored knowledge base, analysis disconnected from the loaded sources) vs a genuine one (segment-specific specializations, curated hierarchy, traceable claim-to-source chains)?
4. **Boundary specification** — for each L3 guardrail, confirm it constrains what the student MUST NOT do (not what they should design). For each L4 workflow phase, confirm it structures HOW the student proceeds (not what agents or knowledge they select). Flag any boundary that is ambiguous or that risks collapsing the assessment back to Level 1.

Scoring: Does the rubric assess all three Level 2 dimensions with performance descriptors specific enough for inter-marker agreement? Is the AI-resilience analysis specific to this domain (not generic "AI cannot do critical thinking")? Are the L3/L4 boundaries precise enough to enforce without constraining design freedom? Does the boundary specification identify at least one potential ambiguity? Does the task require domain understanding that cannot be substituted by prompting skill alone?

## Common failure mode

The practitioner designs an assessment that is nominally Level 2 but functionally Level 1: the guardrails and workflow are so detailed that the student's "design" choices are trivially determined. For example, if the guardrails specify "you must use a Domain Expert agent and a Methodology Guide agent" and the workflow specifies which documents to load into the knowledge base, then the student has no real design freedom — the assessment collapses back to Level 1. The fix is the boundary test: for each L3/L4 constraint, ask "does this constrain what the student MUST NOT do (guardrail) or HOW the student proceeds (workflow)?" If the constraint instead dictates what the student SHOULD design, it belongs in L1/L2 and must be removed from the instructor-defined layers.

A second failure mode is the reverse: the guardrails are so loose that the assessment is functionally Level 3 (Full Freedom). If the only guardrail is "be ethical" and the workflow is "submit by Friday," the student has no meaningful constraints to design within. Level 2 requires genuine tension between the student's design freedom and the instructor's structural constraints — the pedagogical value is in navigating that tension, not in unconstrained choice.

A third failure mode is rubric collapse: the practitioner designs three rubric dimensions on paper but the performance descriptors for agent design and knowledge base quality are so vague ("appropriate agents selected," "good knowledge base") that markers cannot distinguish a domain-specific design from a generic one. The fix is the domain-specificity test: at every rubric level, the descriptor must differentiate between a student who understands their specific domain segment and one who applied a template. If the same descriptor applies equally well to any domain, it is not specific enough to assess Level 2 design competency.

## Design principles for Level 2

Three principles distinguish a well-designed Level 2 assessment from a nominally Level 2 but functionally Level 1 or Level 3 assessment:

1. **The layer split is load-bearing.** The student's design choices (L1, L2) must visibly affect the output. If two students with different agent configurations and different knowledge bases produce indistinguishable analyses, the layer split is decorative — the assessment is functionally Level 1 because the design choices did not matter.

2. **The constraints shape without dictating.** Each L3 guardrail defines a boundary (must not use non-peer-reviewed sources) rather than a direction (must use GRI standards). Each L4 workflow phase defines a process step (submit a scope statement for approval) rather than a content requirement (your scope must cover EU Taxonomy). When a constraint tells the student WHAT to design rather than what NOT to violate, it has leaked from L3/L4 into L1/L2 and the level is no longer 2.

3. **Add an oral defence.** Oral defence is one of the assessment-designer agent's six AI-resilience strategies. This atom suggests it for every Level 2 assessment, because it tests the student's ability to explain their design rationale verbally. A student who designed their own agents and built their own knowledge base can explain why a particular specialization exists and why a particular source sits at a particular tier. A student who delegated the design to AI will find that much harder. The oral defence converts the design documentation from a potentially AI-generated artifact into a live demonstration of design understanding.

## Related atoms

- SC-P-035 (Spectrum Level 1 — Full Constraint): prerequisite; Level 2 builds on the student's demonstrated ability to operate within full constraints.
- SC-P-037 (Spectrum Level 3 — Full Freedom): next step; the student defines everything including guardrails and workflow.
- SC-P-039 (meta-competency progression): the four-level progression from operating → designing → constraining → teaching.
- SC-A-013 (agent specialization routing): the agent design competency tested at Level 2 connects to routing rules and specialization selection.
- SC-A-012 (CLAUDE.md as Layer 2 context): the knowledge base construction competency tested at Level 2 connects to authoring institutional knowledge.
- SC-A-009 (progressive disclosure architecture): the knowledge hierarchy the student constructs at Level 2 follows progressive disclosure principles.
