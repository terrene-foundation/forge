---
drill_id: DR-SC-P-036
source_atom: SC-P-036
name: "Design a partial-freedom assessment (Spectrum Level 2) — drill"
craft_area: intervene-how
practice_modality: drill
difficulty: intermediate
time_box_minutes: 30
---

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
