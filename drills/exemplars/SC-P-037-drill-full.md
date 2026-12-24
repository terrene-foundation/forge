---
drill_id: DR-SC-P-037-FULL
source_atom: SC-P-037
difficulty: advanced
time_box_minutes: 45
modality: drill
application: [COE]
---

# Scope a Full-Freedom Capstone Assessment (COE Spectrum Level 3)

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Nadia Kamil teaches a final-year course, **CS 490: Intelligent Systems Capstone**, at a mid-size research university. The course has 24 students in teams of 4. Each team must design and build a complete CO application for a domain of their choice. Previous offerings used Level 1 (instructor defines everything, students execute) and Level 2 (instructor defines guardrails and workflow, students design agents and knowledge base). Student evaluations consistently say: "We learned to follow the template, but we never had to decide WHY those constraints exist."

Professor Kamil wants to move to Level 3 (Full Freedom) for the capstone. She has asked you to design the assessment.

**Course context:**

- **Duration**: 14-week semester, capstone is weeks 10-14
- **Prerequisites**: Students have passed Level 2 assessments in weeks 1-9 (designed agent configurations, built knowledge bases, operated within instructor-set guardrails and workflows)
- **Team composition**: 4 students per team, self-selected with instructor approval
- **Available infrastructure**: University-provisioned Claude API access (all model tiers, $50/team token budget), university GitLab instance, shared compute cluster
- **Domains students have proposed**: legal contract review, clinical trial monitoring, municipal budget analysis, student advising automation, supply chain risk assessment, journalism fact-checking

**Professor Kamil's constraints** (she has decided these are non-negotiable):

1. Academic integrity: all work must be original, all AI assistance must be disclosed in the project report, and code must pass plagiarism detection
2. Token budget: $50/team maximum API spend (prevents brute-force approaches and forces resource-allocation decisions)
3. Submission deadline: end of week 14 with a mandatory midpoint check at end of week 12
4. Ethical review: any project touching personal data (clinical trials, student advising) must have a decision from the IRB (the ethics board: approved, exempt, or no review needed) before the team touches the data. Teams ask in week 10; a team without a decision by the end of week 11 works with synthetic data

**Professor Kamil's question to you**: "I want to let them design everything else — agents, knowledge bases, guardrails, workflows, learning mechanisms. But how do I grade the DESIGN, not just the output? And how do I make sure the freedom doesn't produce chaos?"

## Task

1. **Audit the instructor's retained constraints.** For each of Professor Kamil's four constraints, assess: is it a genuine safety boundary (must retain at Level 3), or is it instructor control that should be released? If any constraint should be released, explain why. If all four should be retained, explain why an additional candidate constraint (e.g., "all teams must use the same model tier") correctly stays released.

2. **Define assessment criteria for each CO layer.** For each of the five CO layers the student designs, write 2-3 specific, marker-usable assessment criteria. "Good agent design" is not a criterion. "Agent specializations are distinct and non-overlapping, with routing rules that cover all expected task types" is a criterion.

3. **Construct the rubric.** Create a rubric with 5-6 criteria, performance levels (Excellent / Good / Satisfactory / Inadequate), and weightings that sum to 100%. At least 50% of the weight must be on CO setup quality. Include behavioral descriptors at each level for at least 2 criteria.

4. **Design the midpoint check (week 12).** What does Professor Kamil review at week 12? Define 3-4 specific deliverables that provide early signal on whether the team's Level 3 design is on track — without converting the midpoint into a Level 2 intervention (telling them what to fix).

5. **Identify 2 Level-3-specific failure modes.** These must be failures that REQUIRE Level 3 freedom to occur — they cannot happen at Level 2 because the instructor's constraints prevent them. For each failure mode, describe the telltale signs and the instructor's appropriate response (which must preserve Level 3 freedom while preventing the team from failing silently).

## Model Answer

**1. Audit of retained constraints:**

All four of Professor Kamil's constraints are genuine safety boundaries appropriate for Level 3:

| Constraint                                      | Assessment                                               | Rationale                                                                                                                                                                                                                                     |
| ----------------------------------------------- | -------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Academic integrity                              | **Retain** — genuine safety                              | Academic integrity is a university-level rule that cannot be delegated to students regardless of assessment level. Even at Level 4, academic integrity remains non-negotiable.                                                                |
| Token budget ($50/team)                         | **Retain** — genuine safety AND pedagogically productive | The budget forces resource-allocation decisions (which tasks justify expensive API calls? where do cheap models suffice?) that are a real-world constraint-design skill. Removing the budget would eliminate a valuable learning opportunity. |
| Deadline (week 14 + midpoint week 12)           | **Retain** — genuine safety                              | Without a deadline, teams with Level 3 freedom will scope-creep indefinitely. The midpoint provides a structural check without constraining the design.                                                                                       |
| Ethical review (IRB for personal-data projects) | **Retain** — genuine safety AND regulatory compliance    | IRB requirements are external constraints the student cannot opt out of. Level 3 freedom does not extend to regulatory bypass.                                                                                                                |

**Correctly released candidate**: "All teams must use the same model tier (Sonnet-class)." This should NOT be retained at Level 3. At Level 2, standardizing the model tier ensures fairness: all students operate within the same capability boundary. At Level 3, model selection is a design decision — a team doing legal contract review may allocate budget to Opus-class for complex reasoning tasks and Haiku-class for classification, while a team doing fact-checking may use Sonnet throughout. The token budget already constrains total spend; the model-tier choice is a resource-allocation decision the student should make and defend.

**2. Assessment criteria per CO layer:**

**Layer 1 — Intent (Agent Specializations):**

- Agent specializations are distinct and non-overlapping: each agent handles a different task type, and routing rules cover all expected user inputs without gaps or ambiguity.
- Agent capabilities match the domain: the team has read at least 3 domain-specific sources (papers, guidelines, practitioner handbooks) and can cite where each agent's knowledge comes from.
- Model tier selection is justified: the team explains why each agent uses the model tier it uses (reasoning complexity, speed requirement, cost constraint) rather than defaulting to one tier for all agents.

**Layer 2 — Context (Knowledge Base):**

- Knowledge is structured in progressive disclosure: the system loads domain essentials at session start and retrieves detailed references only when relevant, rather than loading everything upfront.
- Knowledge sources are cited and verified: every fact, formula, or procedure in the knowledge base traces to a source the team has read — not synthesized from model training data.
- The knowledge base handles gaps explicitly: when the system encounters a question outside its knowledge, it says so rather than hallucinating an answer.

**Layer 3 — Guardrails (Constraints):**

- Guardrails distinguish critical from advisory: the team has classified each rule as critical (hard enforcement — violations are blocked) or advisory (soft enforcement — violations are flagged but allowed). The classification is justified.
- Guardrails are domain-appropriate: the team has identified domain-specific risks (e.g., clinical trial monitoring requires patient safety guardrails; legal contract review requires confidentiality guardrails) and designed rules that address them.
- Anti-amnesia is designed: the system has a mechanism to re-inject critical constraints when context grows long, preventing the AI from "forgetting" domain rules mid-session.

**Layer 4 — Instructions (Workflow):**

- The workflow has phases with defined entry/exit criteria: each phase specifies what inputs are needed to start and what outputs constitute completion.
- Evidence requirements are meaningful: each phase specifies what evidence the system must produce (not just "output generated" but "output verified against rubric criterion X").
- The workflow has at least one human-judgment gate: at least one transition requires a human decision, preventing full automation of a process that requires human oversight.

**Layer 5 — Learning (Knowledge Growth):**

- Observation targets are defined: the team specifies what their system should observe (usage patterns, error rates, domain-specific metrics) and why.
- Confidence thresholds are set: the team defines how many observations are needed before a pattern is formalized, preventing premature rule creation from one-off events.
- A knowledge curation process exists: someone is responsible for reviewing observed patterns before they become permanent knowledge. The team has named who and defined a review cadence.

**3. Rubric:**

| Criterion                                                                                       | Weight | Excellent (A)                                                                                                                                                      | Good (B)                                                                                                                                | Satisfactory (C)                                                                                               | Inadequate (F)                                                                                                                   |
| ----------------------------------------------------------------------------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| **CO Setup Coherence** — Do the 5 layers work as a system?                                      | 20%    | All 5 layers reference each other. Guardrails constrain what agents can do. Workflow phases produce evidence the learning layer observes. No orphaned components.  | 4 of 5 layers are connected. One layer (typically Learning) is designed independently and does not feed back into the system.           | 3 of 5 layers cohere. Two layers are disconnected from the rest but individually reasonable.                   | Layers are designed independently. No cross-layer references. The system is five separate designs, not one coherent application. |
| **Constraint Design Quality** — Are guardrails and workflow appropriate for the domain?         | 15%    | Critical vs advisory classification is complete and justified. Domain-specific risks are identified with evidence. Anti-amnesia mechanism is present and tested.   | Classification is complete but some justifications are thin. Most domain risks are identified. Anti-amnesia is designed but not tested. | Classification is partial. Some domain risks are identified. No anti-amnesia.                                  | No classification. Guardrails are generic (not domain-specific). No evidence of domain risk analysis.                            |
| **Agent and Knowledge Design** — Are agents specialized and knowledge sourced?                  | 15%    | Agent specializations are distinct with justified model-tier selection. Knowledge base has verified sources with progressive disclosure. Gap handling is explicit. | Agent specializations are reasonable but model-tier selection is not justified. Knowledge is sourced but not progressively disclosed.   | Agents exist but overlap significantly. Knowledge base relies on model training data without external sources. | Single generic agent. No structured knowledge base.                                                                              |
| **Output Quality** — Does the system produce correct, useful results?                           | 25%    | System handles 5+ test scenarios correctly. Outputs are domain-appropriate and actionable. Edge cases are handled or flagged.                                      | System handles 3-4 test scenarios correctly. Outputs are mostly appropriate. Some edge cases missed.                                    | System handles 1-2 basic scenarios. Outputs are partially correct. Edge cases not addressed.                   | System produces incorrect or generic outputs. No evidence of domain-specific reasoning.                                          |
| **Deliberation Quality** — Did the team make and document good design decisions?                | 15%    | Every non-obvious design decision is documented with rationale. Trade-offs are explicit. The team can explain what they considered and rejected.                   | Most decisions are documented. Trade-offs are mentioned but not fully explored.                                                         | Some decisions are documented. Most are undocumented.                                                          | No decision documentation. Design choices appear arbitrary.                                                                      |
| **Presentation and Defence** — Can the team explain their design to non-technical stakeholders? | 10%    | Team explains design decisions in terms stakeholders can act on. Responds to hostile questions with evidence. Acknowledges limitations honestly.                   | Team explains most decisions clearly. Some responses to questions are vague.                                                            | Team describes what they built but cannot explain why. Struggles with questions.                               | Team reads from slides. Cannot answer questions about their own design.                                                          |

**Setup quality total: 50%** (Coherence 20% + Constraint Design 15% + Agent/Knowledge 15%).
**Output quality total: 25%.** Deliberation 15% + Presentation 10% = remaining 25%.

**4. Midpoint check (week 12) deliverables:**

| Deliverable                                                                                                                                                  | What it reveals                                                                                                                                                                                                        | NOT a Level 2 intervention                                                                                                                                                 |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **1. Layer map** — A one-page diagram showing how the 5 CO layers connect in the team's design.                                                              | Whether the team has thought about the system as a whole, not just individual components. A disconnected layer map at week 12 is the earliest signal of the "five separate designs" failure mode.                      | The professor reviews the map but does not tell the team which connections to add. She asks questions: "I see Layer 5 has no connection to Layer 3 — is that intentional?" |
| **2. Three test scenarios with expected outcomes** — The team defines 3 domain-specific scenarios, predicts what their system should produce, and runs them. | Whether the team has tested their design against reality. Teams that have only designed but not tested will discover at week 14 that their agents don't route correctly or their guardrails fire on legitimate inputs. | The professor evaluates whether the test scenarios are realistic, not whether the system's outputs are correct. She does not suggest additional scenarios.                 |
| **3. Decision log with at least 5 entries** — Each entry: what was decided, what alternatives were considered, why this choice.                              | Whether the team is making deliberate design decisions or stumbling forward. A thin decision log at week 12 correlates with a thin deliberation score at week 14.                                                      | The professor reads the log and may ask "I notice you considered X but rejected it — tell me more." She does not tell the team to reconsider.                              |
| **4. Budget burn report** — Current token spend vs. $50 total, projected spend by week 14.                                                                   | Whether the team is managing their resource constraint. Teams that have spent $35 by week 12 have made a resource-allocation error that Level 3 requires them to solve themselves.                                     | The professor flags if spend > 70% by week 12 ("you have 30% of your budget for 40% of the project") but does not tell the team where to cut.                              |

**5. Level-3-specific failure modes:**

**Failure Mode 1: Incoherent constraint design masked by good output.**

A team produces an excellent final artifact (legal contracts reviewed accurately, clinical trials flagged appropriately) but their CO setup is internally inconsistent: guardrails contradict each other, the workflow has phases with no exit criteria, agents have overlapping specializations that produce redundant work. The output is good because the team members compensated for the design flaws through manual intervention — they kept fixing things by hand instead of fixing the design.

- **Telltale signs at midpoint**: Layer map has dotted-line connections ("we're still figuring this out"). Test scenarios passed but the team cannot explain which agent handled which part. Decision log has entries like "we decided to just handle it manually for now."
- **Why this cannot happen at Level 2**: At Level 2, the instructor provides the guardrails and workflow, so internal consistency is the instructor's responsibility. Only at Level 3 does the student own the constraint-design coherence.
- **Instructor response**: At midpoint, ask: "If I removed your team and gave your system to a new team, could they operate it from your documentation alone?" This question exposes manual-compensation debt without telling the team what to fix.

**Failure Mode 2: Over-engineered guardrails as a substitute for domain understanding.**

A team that is uncertain about their domain builds an elaborate guardrail system — 15 rules, 8 hard constraints, 3 layers of validation — that prevents the system from producing any output that the team has not explicitly pre-approved. The guardrails are so tight that the system can only handle the exact scenarios the team anticipated. Novel inputs are blocked, not handled. The system is safe but useless.

- **Telltale signs at midpoint**: The team's guardrail list is longer than their knowledge base. Test scenarios are narrow and predictable. The team says "we're being careful" but cannot explain what domain-specific risks they identified — the guardrails are generic precaution, not domain-informed constraint.
- **Why this cannot happen at Level 2**: At Level 2, the instructor designs the guardrails, calibrating them to the domain. Over-engineering is the instructor's error to make, not the student's.
- **Instructor response**: At midpoint, ask: "What happens if I give your system a scenario you didn't anticipate? Show me." Then provide a realistic but novel domain scenario. The system's response (block, crash, hallucinate, or gracefully degrade) reveals whether the guardrails are informed or fearful.

## Scoring

| Criterion                                                                                                                       | Points |
| ------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Constraint audit distinguishes genuine safety from instructor control, with at least one correctly-released candidate explained | 1      |
| Layer criteria are specific enough for a second marker to apply independently (behavioral, not evaluative)                      | 2      |
| Rubric has >= 50% weight on CO setup quality with behavioral descriptors at each performance level                              | 2      |
| Midpoint deliverables provide early signal without converting to Level 2 intervention (questions, not directives)               | 2      |
| Both failure modes require Level 3 freedom and include telltale signs the instructor can observe                                | 2      |
| Failure mode responses preserve Level 3 freedom (questions and observations, not instructions)                                  | 1      |
| **Total**                                                                                                                       | **10** |

## Extensions

- **Variant A (parameter change — different team size):** Redesign the assessment for solo students instead of teams of 4. Which assessment criteria change? The deliberation criterion requires explicit self-documentation since there is no team dialogue to assess. The midpoint check becomes more critical because a solo student has no teammates to catch design incoherence. Does the rubric weight on CO setup quality increase or decrease for solo students?
- **Variant B (cross-domain — professional training):** Apply the Level 3 assessment design to a corporate training programme where mid-career professionals (not students) must design a complete CO application for their department. The token budget is replaced by a licence cost ceiling. The academic integrity constraint is replaced by an IP sensitivity constraint (the CO application must not expose proprietary business logic to the AI provider). How does the midpoint check change when the "student" has more domain expertise than the instructor?
