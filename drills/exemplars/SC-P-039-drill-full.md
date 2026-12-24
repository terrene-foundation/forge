---
drill_id: DR-SC-P-039-FULL
source_atom: SC-P-039
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Map Meta-Competency Progression Across Spectrum Levels

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

An instructor is designing a semester-long MBA course: **"Introduction to AI-Augmented Business Analysis."** The course has 30 students, most with business backgrounds and limited technical experience. The course uses CO-based tooling: students interact with AI agents configured within constraint envelopes to produce business analysis deliverables.

The course has 4 major assessments, one at each COE Spectrum level. The instructor's goal is a coherent progression where each assessment tests a genuinely different meta-competency — not the same skill at increasing difficulty.

The instructor has drafted the following initial assessment ideas, but has not yet mapped them to spectrum levels or verified the progression:

| #   | Working Title                  | Description                                                                                                                                                                   |
| --- | ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| A1  | Market Analysis Report         | Students use an instructor-configured AI agent to analyze a provided dataset and produce a market sizing report following a provided template.                                |
| A2  | Competitive Intelligence Brief | Students choose their own data sources and configure the AI's knowledge base, but work within instructor-defined guardrails on methodology and output format.                 |
| A3  | Strategic Recommendation       | Students design the complete AI-augmented analysis pipeline for a business problem of their choosing — agents, knowledge, guardrails, workflow, and output.                   |
| A4  | Analysis Playbook              | Students create a reusable AI-augmented analysis setup that a different student (from a parallel section) can use to produce a quality deliverable without the author's help. |

The practitioner must verify the spectrum mapping, design the CO layer splits, write rubric criteria, identify readiness indicators, and confirm the progression is genuine.

## Task

1. **Map each assessment to a spectrum level.** For each of the four assessments, specify which CO layers the instructor defines and which the student defines. Use the COE Spectrum table as reference.

2. **Verify the progression is genuine.** Confirm that each assessment tests a qualitatively different meta-competency, not just the same skill at greater difficulty. Apply the test: does the instructor-defines / student-defines split change between levels?

3. **Write one rubric criterion per level.** Each criterion must capture the meta-competency specific to that level and be distinguishable from the criteria at adjacent levels.

4. **Map the traditional-education parallel.** For each assessment, state which traditional-education stage it mirrors (following instructions, designing experiments, designing methodologies, teaching) and identify a specific activity in the assessment that embodies it.

5. **Identify readiness indicators.** For each transition (L1→L2, L2→L3, L3→L4), specify one observable behaviour that signals the student is ready to progress. The indicator must be something the instructor can see in the student's work or behaviour, not an internal state.

## Model Answer

**1. Spectrum mapping with CO layer splits:**

**A1 — Market Analysis Report → Level 1 (Full Constraint)**

| CO Layer                               | Defined by            | Specifics                                                                                                                                             |
| -------------------------------------- | --------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1 Intent (agents)                     | Instructor            | Market-analysis agent pre-configured with industry knowledge, financial modelling capability, and report-generation tools                             |
| L2 Context (knowledge)                 | Instructor            | Dataset provided; template provided; industry benchmarks loaded                                                                                       |
| L3 Guardrails (rules)                  | Instructor            | Methodology rules (TAM/SAM/SOM framework required), output format rules (executive summary + 3 sections + appendix), citation rules                   |
| L4 Instructions (workflow)             | Instructor            | 4-phase workflow: data exploration → segmentation → sizing → report generation                                                                        |
| L5 Learning (what the system observes) | Instructor            | Logs which AI suggestions the student accepted, changed, or rejected                                                                                  |
| Student defines                        | Prompts and decisions | Which segments to prioritize, which assumptions to make, how to interpret ambiguous data points, which findings to highlight in the executive summary |

**Meta-competency tested:** Operating within constraints. The student's judgment is visible in the quality of decisions made within a fully defined system. Did they choose the right assumptions? Did they prioritize the segments that matter? Did they catch the data anomaly that the agent surfaced but did not flag?

**A2 — Competitive Intelligence Brief → Level 2 (Partial Freedom)**

| CO Layer                               | Defined by                        | Specifics                                                                                                                                                                                                              |
| -------------------------------------- | --------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1 Intent (agents)                     | Student                           | Student selects and configures which AI agent specializations to use (e.g., web research agent, financial analysis agent, news monitoring agent) and how they route between them                                       |
| L2 Context (knowledge)                 | Student                           | Student curates the knowledge base: which competitors to track, which data sources to include, which industry reports to load                                                                                          |
| L3 Guardrails (rules)                  | Instructor                        | Methodology guardrails (must use at least 3 independent sources per claim, must distinguish verified from unverified intelligence, must flag confidence levels), output format (structured brief with evidence grades) |
| L4 Instructions (workflow)             | Instructor                        | 3-phase workflow: intelligence gathering → analysis and cross-referencing → brief production                                                                                                                           |
| L5 Learning (what the system observes) | Instructor                        | The COE table does not name L5 at Level 2. Here the instructor keeps it, because it feeds the grading                                                                                                                  |
| Student defines                        | Agent design + knowledge curation | Which agents, what knowledge, how agents interact — but within instructor-set methodology and format constraints                                                                                                       |

**Meta-competency tested:** Designing within constraints. The student must make design decisions (which agents, which data sources) that affect output quality, while respecting methodology guardrails they did not set. The assessment surface expands from "quality of decisions" to "quality of decisions PLUS quality of design choices."

**A3 — Strategic Recommendation → Level 3 (Full Freedom)**

| CO Layer                               | Defined by     | Specifics                                                                                                                                                                             |
| -------------------------------------- | -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1 Intent (agents)                     | Student        | Full agent architecture — which specializations, how many, routing logic                                                                                                              |
| L2 Context (knowledge)                 | Student        | Full knowledge curation — sources, organization, access strategy                                                                                                                      |
| L3 Guardrails (rules)                  | Student        | Student designs their own methodology guardrails: what counts as evidence, what confidence thresholds trigger caveats, what ethical boundaries apply to their specific problem domain |
| L4 Instructions (workflow)             | Student        | Student designs the full workflow: phases, gates, evidence requirements, iteration strategy                                                                                           |
| L5 Learning (what the system observes) | Student        | Student decides what the setup observes and when an observation changes a rule                                                                                                        |
| Instructor defines                     | Minimal safety | Academic integrity rules, data privacy constraints, deadline                                                                                                                          |

**Meta-competency tested:** Designing the constraints themselves. The student must not only produce a good deliverable but must design the system that produces it. The assessment now includes the constraint design itself: did the guardrails prevent foreseeable failure modes? Did the workflow have appropriate gates? Were the methodology rules rigorous enough for the problem domain?

**A4 — Analysis Playbook → Level 4 (Meta)**

| CO Layer           | Defined by                        | Specifics                                                                                                                      |
| ------------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ |
| L1-L5 (all layers) | Student                           | Student designs the complete CO setup — BUT the setup must be usable by a different student who was not involved in the design |
| Instructor defines | Nothing                           | The assessment is whether the playbook works for someone else                                                                  |
| The "user"         | A student from a parallel section | Receives the playbook, uses it to produce an analysis deliverable, and rates the experience                                    |

**Meta-competency tested:** Designing constraints that transfer knowledge to others. The student must anticipate what a different person needs to operate effectively: clear agent descriptions, well-organized knowledge, guardrails that prevent foreseeable mistakes the new user might make, a workflow that is self-explanatory. The assessment artifact is not the student's own output — it is whether someone else can produce quality output using the student's setup.

**2. Progression verification:**

The instructor-defines / student-defines split changes at every level:

| Level | Instructor defines | Student defines               | Shift from previous                                            |
| ----- | ------------------ | ----------------------------- | -------------------------------------------------------------- |
| L1    | All 5 layers       | Prompts + decisions only      | (baseline)                                                     |
| L2    | L3 + L4            | L1 + L2                       | Student gains agent design and knowledge curation              |
| L3    | Safety only        | All 5 layers                  | Student gains guardrail design and workflow design             |
| L4    | Nothing            | All 5 layers for someone else | Student must design for transferability, not just personal use |

The progression is genuine: each level tests a qualitatively different meta-competency. The L3→L4 shift is the subtlest — both levels have the student defining everything, but L4 adds the constraint that the system must work for a different person. This is not "harder L3"; it is a different meta-competency (transfer) that many L3-proficient students will initially fail because designing for yourself and designing for others require different reasoning.

**3. Rubric criteria (one per level):**

| Level | Criterion                                                                                                                                                                                                                                                                            | What it distinguishes                                                                                                                                      |
| ----- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1    | **Judgment quality within constraints:** The student's decisions (assumptions chosen, segments prioritized, anomalies flagged) demonstrate domain reasoning that goes beyond accepting the AI's first suggestion.                                                                    | Distinguishes students who think critically within the system from those who passively accept AI output. Does NOT assess design ability.                   |
| L2    | **Design-for-purpose in agent and knowledge choices:** The student's agent configuration and knowledge curation demonstrably improve output quality compared to a naive default configuration. The student can articulate why they chose these agents and sources over alternatives. | Distinguishes students who make intentional design choices from those who use whatever is available. Does NOT assess guardrail design.                     |
| L3    | **Constraint fitness:** The student's self-designed guardrails and workflow prevent at least one foreseeable failure mode that would have occurred without them. The student can name the failure mode and explain how their constraint prevents it.                                 | Distinguishes students who design constraints from those who design deliverables. Does NOT assess transferability.                                         |
| L4    | **Transfer effectiveness:** A different student, using only the playbook and its configured setup, produces a deliverable that meets a minimum quality bar without assistance from the author.                                                                                       | Distinguishes students who can design for others from those who can only design for themselves. Measured by the OTHER student's success, not the author's. |

**4. Traditional-education parallels:**

| Level                        | Traditional parallel                                                                                            | Specific activity                                                                                                                                                                                                    |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| L1 — Following instructions  | A chemistry student follows a lab protocol exactly and records observations                                     | The MBA student follows the instructor's 4-phase workflow with the instructor's agent, dataset, and template. Their contribution is the quality of observations and decisions within the protocol.                   |
| L2 — Designing experiments   | A chemistry student designs an experiment within a given methodology (hypothesis testing, controlled variables) | The MBA student designs their own intelligence-gathering approach (which agents, which sources) within the instructor's methodology guardrails. Their contribution is the experimental design, not just the results. |
| L3 — Designing methodologies | A chemistry student develops a novel analytical method for a new class of compounds                             | The MBA student designs their own methodology guardrails, workflow, and quality gates for a self-chosen problem. Their contribution includes the method itself, not just the analysis produced by the method.        |
| L4 — Teaching others         | A chemistry student writes a lab manual that a junior student can follow to replicate the method                | The MBA student creates a playbook that a peer can use to produce quality analysis. Their contribution is measured by whether the peer succeeds, not by the author's own analytical skill.                           |

**5. Readiness indicators (one per transition):**

**L1→L2 readiness:** The student, unprompted, identifies a limitation of the instructor's agent configuration or knowledge base and proposes a specific alternative. Example: "The market-analysis agent doesn't have access to recent earnings call transcripts. If I could add those to the knowledge base, the competitive positioning section would be stronger." This signals the student is thinking about the design of the system, not just operating within it.

**L2→L3 readiness:** The student, when given a new problem domain, spontaneously questions whether the instructor's guardrails are appropriate for this domain rather than applying them uncritically. Example: "The methodology guardrails require 3 independent sources per claim, but for this emerging-market analysis, there may only be 1-2 credible sources per data point. Should the confidence-flagging threshold change?" This signals the student is reasoning about constraints as design choices, not as fixed rules.

**L3→L4 readiness:** The student documents their design decisions with explanations addressed to a future user, not just to themselves or the instructor. Example: the student's guardrails include comments like "This rule prevents the common mistake of treating press releases as independent sources — new users often miss this" rather than just "Require 3 independent sources." This signals the student is already anticipating another person's failure modes, which is the core of Level 4.

## Scoring

| Criterion                                                                                                                                                               | Points |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| CO layer splits are correct per COE Spectrum table for all 4 levels (instructor-defines / student-defines match the spec)                                               | 2      |
| Progression verification demonstrates qualitatively different meta-competencies at each level (not just harder versions of the same skill)                              | 2      |
| Rubric criteria are level-specific: each criterion distinguishes its level from adjacent levels, and the L4 criterion measures transfer effectiveness, not author skill | 2      |
| Traditional-education parallels are mapped to concrete assessment activities, not just labels                                                                           | 1      |
| Readiness indicators are observable behaviours the instructor can see in student work, not internal states or aspirations                                               | 2      |
| The L3→L4 distinction is correctly drawn: L4 requires designing for someone else, not just presenting what you designed for yourself                                    | 1      |
| **Total**                                                                                                                                                               | **10** |

## Extensions

- **Variant A (parameter change — technical audience):** Redo the four assessments for a graduate computer science course on "AI System Design." The meta-competencies are identical but the CO layers manifest differently: L1 students use an instructor-configured coding agent; L2 students configure their own agent specializations and code libraries; L3 students design the full development pipeline including test guardrails and deployment workflow; L4 students create a development environment that a junior developer can use productively. The readiness indicators shift to technical signals (e.g., L1→L2 readiness: the student identifies a missing library in the instructor's agent configuration and proposes adding it).
- **Variant B (failure diagnosis):** Given a course where 60% of students fail the Level 3 assessment, diagnose whether the failure is (a) students lack the L3 meta-competency (designing constraints), (b) students were not ready to leave L2 (the L2→L3 readiness indicators were not checked), or (c) the L3 assessment actually tests L2 skills at higher difficulty (the instructor-defines / student-defines split did not actually change). Each diagnosis leads to a different intervention: (a) add explicit constraint-design practice between L2 and L3; (b) add a readiness checkpoint before L3; (c) redesign the L3 assessment to genuinely shift the Trust Plane boundary.
