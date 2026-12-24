---
drill_id: DR-SC-P-036-FULL
source_atom: SC-P-036
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Design a Partial-Freedom Assessment (Spectrum Level 2)

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Elena Marchetti teaches a graduate-level course on **Sustainable Supply Chain Management** at a European business school. The course learning outcome under assessment is: "Students will analyse a real supply chain segment, identify sustainability risks, and recommend evidence-based interventions using AI-assisted research tools."

Professor Marchetti has decided to move from Level 1 (full constraint) to Level 2 (partial freedom) for the final assessment. She has defined the Layer 3 guardrails and Layer 4 workflow. Students must design their own Layer 1 (agent specializations) and Layer 2 (knowledge base).

---

**Instructor-defined Layer 3 guardrails (LOCKED):**

| Guardrail                                                                                                                                                                               | Classification | Enforcement                                                                                           |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------- | ----------------------------------------------------------------------------------------------------- |
| Data sources must be peer-reviewed journals, official EU/UN reports, or verified company sustainability reports (no blog posts, no news articles as primary sources, no fictional data) | Critical       | Hard — submissions citing non-qualifying sources receive zero marks for the affected analysis section |
| Supply chain scope limited to EU operations only (no global supply chain analysis)                                                                                                      | Critical       | Hard — analysis extending beyond EU operations is excluded from scoring                               |
| No fabricated or simulated data — all quantitative claims must cite a verifiable source with page number or dataset identifier                                                          | Critical       | Hard — unverifiable quantitative claims treated as academic misconduct                                |
| AI use must be disclosed: students submit a 1-page "AI collaboration log" documenting which AI agents they used, what tasks they delegated, and what they modified from AI outputs      | Advisory       | Soft — missing log triggers a conversation, not a penalty, in this first Level 2 assessment           |
| Ethical constraint: recommendations must not propose solutions that shift environmental burden from EU to non-EU jurisdictions                                                          | Advisory       | Soft — flagged in feedback, weighted in the output quality dimension of the rubric                    |

**Instructor-defined Layer 4 workflow (LOCKED):**

| Phase | Name                                          | Duration  | Gate                                                                                                                                                                       |
| ----- | --------------------------------------------- | --------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1     | Scope Definition                              | Week 1    | Submit: 1-page scope statement identifying the supply chain segment, 3 sustainability risks, and rationale for selection. Instructor approves scope before Phase 2 begins. |
| 2     | Data Collection & Knowledge Base Construction | Weeks 2-3 | Submit: annotated bibliography (minimum 15 sources) + knowledge base configuration document describing what the student loaded and why.                                    |
| 3     | Analysis                                      | Weeks 4-5 | Submit: draft analysis (3000 words) with all claims sourced. Peer review exchange with one classmate.                                                                      |
| 4     | Recommendation & Defence                      | Week 6    | Submit: final report (4000 words) + 15-minute oral defence where the student explains their agent design choices and knowledge base rationale.                             |

---

**Student-defined (OPEN):**

- **Layer 1 — Agent specializations**: Which AI agent roles to configure and how to route tasks between them. The student decides: Do I need a domain expert agent for supply chain analysis? A separate sustainability metrics agent? A regulatory compliance agent for EU directives? How many agents, with what specialties, and what routing logic?
- **Layer 2 — Knowledge base**: Which documents, datasets, and domain expertise to load into the knowledge base. The student decides: Which EU directives are relevant? Which sustainability reporting frameworks (GRI, SASB, EU Taxonomy)? Which industry-specific databases? How to structure the knowledge hierarchy for progressive disclosure?

---

The practitioner must design the complete Level 2 assessment: task description, three-dimension rubric, AI-resilience analysis, and boundary specification.

## Task

1. **Write the assessment task description** (150-200 words) that a student would receive. It must clearly state what is locked (L3, L4) and what the student must design (L1, L2). The task description should make the design freedom explicit — students must understand that choosing their agent specializations and building their knowledge base IS the assessment, not just a prerequisite to the assessment.

2. **Design the rubric with three Level 2 dimensions**. Each dimension needs: criterion name, 4 performance levels (Fail / Pass / Merit / Distinction), and descriptors specific enough that two markers would agree on the level.

3. **Write the AI-resilience analysis** answering: How does this assessment perform if a student uses AI to complete it? What about the Level 2 design surface makes trivial AI completion difficult? What would a submission that "faked" the design choices look like vs one that demonstrated genuine domain understanding?

4. **Specify the boundaries** between locked and open layers. For each guardrail in L3, confirm it constrains what the student MUST NOT do (not what they should design). For each workflow phase in L4, confirm it structures HOW the student proceeds (not what agents or knowledge they select). Flag any boundary that is ambiguous.

## Model Answer

**1. Assessment task description:**

You will analyse a segment of a European supply chain for sustainability risks and recommend evidence-based interventions. Your analysis workflow and quality guardrails are defined for you (see Sections 3 and 4 of this brief). Your job is to design the AI-assisted research setup and then use it to produce the analysis.

Specifically, you must:

- **Design your agent team** (Layer 1): Decide which AI agent specializations you need for this analysis. You might configure a supply chain domain expert, a sustainability metrics specialist, a regulatory analyst for EU directives, or other roles. Justify each agent's purpose and explain your routing logic — when does the analysis go to which agent?
- **Build your knowledge base** (Layer 2): Select and load the documents, datasets, frameworks, and reference materials your agents will use. Structure your knowledge base with a hierarchy: what is loaded at session start, what is loaded on demand, what is deep reference? Justify your selection criteria.

Your final submission includes both the analysis output AND the design documentation. The design is assessed alongside the analysis — a strong report built on a poorly designed agent team or thin knowledge base will not achieve top marks.

---

**2. Three-dimension rubric:**

**Dimension A: Agent Design Quality (30% of total mark)**

| Level           | Descriptor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Distinction** | Agent specializations cover the three necessary competency areas for the chosen supply chain segment (domain analysis, sustainability measurement, regulatory compliance). Routing logic is explicit and justified — the student explains why certain tasks go to certain agents with reference to the domain. At least one agent specialization demonstrates insight beyond the obvious (e.g., a stakeholder-perspective agent that analyses the supply chain from different actor viewpoints, or a temporal-analysis agent that models how regulations evolve). |
| **Merit**       | Agent specializations cover the three necessary competency areas. Routing logic is present and reasonable. Specializations are appropriate but do not demonstrate insight beyond standard configurations.                                                                                                                                                                                                                                                                                                                                                         |
| **Pass**        | Agent specializations cover at least two of three necessary competency areas. Routing logic is present but incomplete (e.g., "I sent everything to the domain expert first" without differentiating task types). One competency area is missing or the student configured a generic "research assistant" without meaningful specialization.                                                                                                                                                                                                                       |
| **Fail**        | Fewer than two competency areas covered, or no meaningful specialization (all tasks routed to a single generic agent). No routing logic articulated. The agent design shows no evidence of domain understanding — a student analysing pharmaceutical supply chains and one analysing automotive supply chains would produce the same agent configuration.                                                                                                                                                                                                         |

**Dimension B: Knowledge Base Quality (30% of total mark)**

| Level           | Descriptor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Distinction** | Knowledge base includes sources from all three required categories: regulatory (relevant EU laws in their current version — e.g., the CSRD directive, whose scope the EU has narrowed, the Taxonomy Regulation, or sector laws), measurement frameworks (ESRS, GRI, SASB, or sector-specific standards), and empirical data (company reports, Eurostat, sector databases). Knowledge hierarchy demonstrates progressive disclosure — session-level context (the assignment brief + key regulatory text), on-demand reference (full directive text, methodology guides), and deep reference (raw datasets, historical reports). Selection rationale shows discipline-specific judgment: the student explains why certain sources are relevant to their specific supply chain segment, not just to sustainability in general. |
| **Merit**       | Knowledge base includes sources from all three categories. Hierarchy is present (at least two tiers). Selection is appropriate for the chosen segment. Rationale is present but generic (e.g., "GRI is a standard sustainability framework" rather than "GRI 308: Supplier Environmental Assessment is directly relevant because our segment involves Tier 2 chemical suppliers").                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| **Pass**        | Knowledge base includes sources from at least two of three categories. Hierarchy is flat (everything loaded at the same level) or absent. Selection includes relevant sources but also irrelevant ones without filtering rationale.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                         |
| **Fail**        | Knowledge base draws from fewer than two categories, or sources are not verifiable, or no selection rationale is provided. The knowledge base would be equally (in)appropriate for any supply chain segment — no evidence of domain-specific curation.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |

**Dimension C: Output Quality (40% of total mark)**

| Level           | Descriptor                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |
| --------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Distinction** | Analysis identifies at least three sustainability risks specific to the chosen EU supply chain segment, supported by quantitative evidence from the knowledge base. Recommendations are actionable within the EU scope constraint, address the ethical guardrail (no burden-shifting), and demonstrate analytical reasoning that connects the agent-gathered evidence to a justified intervention. The oral defence demonstrates that the student can explain WHY they made specific agent and knowledge base choices and how those choices shaped the analysis. |
| **Merit**       | Analysis identifies three risks with supporting evidence. Recommendations are actionable and compliant with guardrails. Oral defence demonstrates understanding of agent and knowledge base choices, but connections between design choices and analysis quality are not explicitly drawn.                                                                                                                                                                                                                                                                       |
| **Pass**        | Analysis identifies two or more risks with some supporting evidence. Recommendations are present but may be generic (applicable to any EU supply chain, not specific to the chosen segment). Oral defence answers direct questions about design choices but does not proactively connect them to analysis quality.                                                                                                                                                                                                                                               |
| **Fail**        | Fewer than two risks identified, or risks lack supporting evidence, or critical claims cite non-qualifying sources. (Burden-shifting alone is not a Fail, because that guardrail is advisory: it excludes Distinction and appears in the feedback.) Oral defence reveals the student cannot explain their design choices or the choices are inconsistent with the submitted work.                                                                                                                                                                                |

---

**3. AI-resilience analysis:**

This assessment resists trivial AI completion at Level 2 because the student must justify a chain of choices over six weeks: a scope, sources, a knowledge hierarchy, an agent design, and an oral defence. A design document alone does not resist: an AI can write one.

**What AI can do**: An AI can generate a plausible-looking agent configuration ("use a domain expert, a regulatory analyst, and a sustainability specialist") and a generic knowledge base ("load GRI standards, EU Taxonomy, CSRD directive"). This produces a submission that looks structurally complete. If the student also types in the segment, the AI makes the configuration segment-specific (for pharmaceuticals: REACH, EMA guidance). So segment-specific names alone prove nothing.

**What is hard to fake**: The fit between the parts. The agent design must fit the CHOSEN segment. A pharmaceutical supply chain in the EU has different regulatory exposure (EMA, REACH regulation for chemical inputs) than an automotive supply chain (EU Battery Regulation, end-of-life vehicle rules). A student who understands the segment can say what they removed from the first AI proposal and why, and can show that the sources in Phase 2 led to the claims in Phase 3. A student who delegated everything has the documents but not these reasons.

**The knowledge base is the strongest AI-resilience mechanism at Level 2.** Building a knowledge base requires judgment about what is relevant, what is authoritative, and what level of the hierarchy each source occupies. A student who understands GRI 308 (Supplier Environmental Assessment) will load it differently from a student who searched "sustainability frameworks" and loaded whatever appeared first. The selection rationale — why this source, at this tier, for this segment — is where genuine understanding surfaces.

**What a "fake" submission looks like**: Agents with no reason why this segment needs them. Knowledge base sources that are correct-in-general but not tailored (e.g., loading the full EU Taxonomy when only the climate-change-mitigation screening criteria for the relevant NACE sector codes are needed). An analysis that reads well but whose claims do not trace back to the specific knowledge base the student built — indicating the analysis was generated independently of the knowledge base.

**What a genuine submission looks like**: Agent specializations that name specific regulatory instruments relevant to the segment. A knowledge base with a clear hierarchy where the student can explain in the oral defence why Source X is at Tier 1 and Source Y is at Tier 3. An analysis whose claims demonstrably flow from the loaded knowledge — the marker can trace a recommendation back through the analysis to a specific source in the knowledge base.

**The oral defence is the final AI-resilience gate.** A student who designed the agents and built the knowledge base can explain their choices fluently. A student who delegated the design to AI will struggle to explain why a particular agent exists or why a particular source was loaded at a particular tier.

---

**4. Boundary specification:**

**L3 guardrails — confirming each constrains MUST NOT, not SHOULD DESIGN:**

| Guardrail                             | Constrains MUST NOT?                                                                                                                               | Boundary clear?          |
| ------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------ |
| Peer-reviewed / official sources only | Yes — restricts source types, does not dictate which specific sources to select                                                                    | Clear                    |
| EU operations scope only              | Yes — restricts geographic scope, does not dictate which EU supply chain segment to analyse                                                        | **Ambiguous**: see below |
| No fabricated data                    | Yes — restricts data provenance, does not dictate which datasets to use                                                                            | Clear                    |
| AI collaboration log                  | No — this is a duty (MUST do), not a prohibition. It belongs in L3 anyway, because it asks for disclosure and does not dictate which agents to use | Clear                    |
| No burden-shifting recommendations    | Yes — restricts recommendation space, does not dictate what to recommend                                                                           | Clear                    |

No guardrail dictates the design. No guardrail collapses Level 2 back to Level 1.

**L4 workflow — confirming each structures HOW, not WHAT:**

| Phase                                                                  | Structures process?                                                                | Boundary clear? |
| ---------------------------------------------------------------------- | ---------------------------------------------------------------------------------- | --------------- |
| Phase 1: Scope Definition (1-page statement, instructor approval gate) | Yes — defines the process step and its gate, does not dictate the scope itself     | Clear           |
| Phase 2: Data Collection (annotated bibliography, config document)     | Yes — defines deliverables and timeline, does not dictate which sources to collect | Clear           |
| Phase 3: Analysis (3000-word draft, peer review)                       | Yes — defines format and review process, does not dictate analytical approach      | Clear           |
| Phase 4: Recommendation & Defence (4000-word report, 15-min oral)      | Yes — defines submission format and assessment method                              | Clear           |

All four phases structure the process without constraining the design choices. No phase dictates agent specializations or knowledge base content.

**Ambiguity 1**: Guardrail 2 excludes all analysis outside EU operations, but the burden-shifting guardrail asks students to avoid harm outside the EU. A student cannot show that a recommendation shifts no burden without looking outside the EU. Repair: "The analysis covers EU operations. One short section on effects outside the EU is allowed and is scored."

**Ambiguity 2**: Phase 2 requires "minimum 15 sources" in the annotated bibliography. This is a quantity floor, not a design constraint — but a practitioner should note that if the minimum were raised to 40, it could functionally constrain the knowledge base design by forcing breadth over depth, collapsing the student's curatorial judgment. The current minimum of 15 is low enough to preserve genuine design freedom while ensuring a non-trivial knowledge base.

## Scoring

| Criterion                                                                                                                                                                                              | Points |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------ |
| Assessment task description clearly separates locked (L3, L4) from open (L1, L2) and makes design freedom explicit to the student                                                                      | 2      |
| Rubric covers all three Level 2 dimensions (agent design, knowledge base, output) with performance descriptors specific enough for marker agreement                                                    | 2      |
| AI-resilience analysis identifies the specific mechanism by which Level 2 design choices resist trivial AI completion (not generic "AI can't do critical thinking")                                    | 2      |
| Boundary specification checks every L3 guardrail (a limit or a duty, not SHOULD DESIGN) and every L4 phase (HOW, not WHAT)                                                                             | 2      |
| Rubric distinguishes between domain-specific and domain-generic submissions at every performance level — the marker can tell whether the student understood their chosen segment or applied a template | 1      |
| At least one boundary ambiguity identified and analysed (even if the conclusion is "boundary is clear")                                                                                                | 1      |
| **Total**                                                                                                                                                                                              | **10** |

## Extensions

- **Variant A (level shift):** Redesign this assessment at Level 3 (Full Freedom). The student now also defines Layer 3 guardrails and Layer 4 workflow. What changes in the rubric? What new dimensions appear? How does the AI-resilience analysis change when the student controls the guardrails?
- **Variant B (domain transfer):** Design a Level 2 assessment for a graduate nursing clinical placement course. The instructor defines guardrails (patient safety protocols, scope of practice boundaries, evidence hierarchy for clinical decisions) and workflow (placement → reflection → case study → oral defence). What does agent design mean in a clinical education context? What does knowledge base construction look like when the "sources" include clinical observations and patient interactions, not just published literature?
- **Variant C (boundary stress test):** A colleague proposes adding a guardrail: "Students must use at least one regulatory-analysis agent." Does this guardrail belong in Layer 3 (MUST NOT / safety boundary) or does it dictate Layer 1 (agent design)? Argue both sides, then make a recommendation.
