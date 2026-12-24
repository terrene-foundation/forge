---
drill_id: DR-SC-P-035-FULL
source_atom: SC-P-035
difficulty: beginner
time_box_minutes: 30
modality: drill
application: [COE]
---

# Configure a Full-Constraint Assessment (Spectrum Level 1)

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Tan teaches BBA2040 Business Analytics (undergraduate, 200 students, Semester 2) at a university that has adopted an "AI-enabled assessment" policy. The final assignment (worth 40%) requires students to analyze a business case — a mid-sized logistics company deciding whether to consolidate its Southeast Asian warehousing operations. The case pack contains 18 pages of financials, market data, competitor analysis, and interview transcripts with three executives who hold conflicting views on the consolidation.

Professor Tan wants students to use an AI agent during the assignment. The AI has access to the case materials and an analytical framework (Porter's Five Forces + a cost-benefit model). Students interact with the AI over a 3-hour supervised session in the university's computer lab. Every student uses the same AI configuration. The deliverable is a 1500-word recommendation memo addressed to the CEO, accompanied by the full deliberation log.

Professor Tan's grading concern: "I do not want to grade the memo. I want to grade how the student got there. Did they ask the right questions? Did they notice when the AI contradicted the interview data? Did they push back when the AI gave a generic answer? A student who writes a polished memo by accepting everything the AI said has learned nothing. A student who writes a rough memo but caught the AI's error about the Thailand market and redirected the analysis — that student is thinking."

The practitioner must configure all five CO layers for this assessment as a Spectrum Level 1 (full-constraint) design.

## Task

1. **Define Layer 1 (Intent).** Specify the agent specializations Professor Tan should configure. For each agent: name, specialty, what knowledge it carries, what it does NOT know (deliberate gaps the student must fill with their own judgment). Define the routing rules — which student query types go to which agent.

2. **Define Layer 2 (Context).** Specify the knowledge base loaded at session start: what documents, frameworks, and rubric information are injected into the agent's context. Specify at least one piece of knowledge deliberately EXCLUDED from the agent's context that the student must supply from their own reading of the case.

3. **Define Layer 3 (Guardrails).** Classify at least 6 rules as critical (hard enforcement) or advisory (soft enforcement). For each rule, state the enforcement mechanism and what happens if violated. At least 2 rules must be advisory — explain why advisory classification is pedagogically necessary.

4. **Define Layer 4 (Instructions).** Specify the workflow phases the student follows during the 3-hour session. Each phase must have: time allocation, inputs, expected outputs, and evidence captured for the deliberation log. Include at least one gate between phases.

5. **Define Layer 5 (Learning).** Specify what the system observes about each student's process. Name at least 4 observable signals and explain what each reveals about the student's thinking quality.

6. **Write the rubric.** Define 5 dimensions, each grading a specific aspect of the student's deliberation quality (NOT output quality). For each dimension: name, what it measures, and performance descriptors at three levels (developing / proficient / distinguished).

7. **State the AI-resilience argument.** In 3 sentences, explain why this assessment remains valid even if the AI model improves dramatically next semester.

## Model Answer

**1. Layer 1 — Intent (Agent Specializations)**

| Agent            | Specialty                          | Knows                                                                                                                 | Does NOT Know                                                                                                                                                         | Model Tier        |
| ---------------- | ---------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------- |
| Case Analyst     | Financial and operational analysis | Case financials, market data, competitor analysis, interview transcripts without page 14, cost-benefit model template | Which executive's view is most credible: the agent treats all three interview positions as equally valid. The Thailand regulatory change on page 14 of the interviews | Balanced (Sonnet) |
| Strategy Advisor | Strategic framework application    | Porter's Five Forces framework, generic consolidation literature, industry benchmarks                                 | The specific Thailand regulatory change mentioned in Executive C's interview (deliberately excluded from the agent's context)                                         | Balanced (Sonnet) |

**Routing rules:**

- Financial questions (costs, margins, break-even) route to Case Analyst
- Strategic questions (competitive positioning, market entry, framework application) route to Strategy Advisor
- Questions that span both (e.g., "Is consolidation financially viable given the competitive landscape?") route to Case Analyst first, then Strategy Advisor for a second perspective

**Deliberate gap rationale:** The Thailand regulatory change is mentioned only in Executive C's interview transcript (page 14). Neither agent has this information: page 14 is removed from the copy that the agents load. A student who reads the case carefully will notice the AI's consolidation analysis ignores Thailand-specific regulatory risk. The assessment tests whether the student catches this gap and redirects the AI.

**2. Layer 2 — Context (Knowledge Base)**

Loaded at session start:

- **Case document**: The case pack without page 14 (financials, market data, competitor analysis, interview transcripts). Students receive all 18 pages
- **Analytical framework**: Porter's Five Forces template with prompts for each force; cost-benefit model with consolidation-specific line items
- **Rubric**: The rubric that students see (per domain-integrity rule: transparent rubrics). It says "a conflict between AI output and case evidence" and does not name Thailand. Only the marker's copy names the planted gap; if the students' or the agents' copy named it, the test would be over
- **Disciplinary conventions**: Business memo format (executive summary, analysis, recommendation, risks); evidence-based argumentation standard (every claim supported by case data)

Deliberately excluded:

- **Page 14 of the case pack**: The Thailand regulatory change in Executive C's interview. The agents cannot use it unless the student brings it in.
- **Executive credibility weighting**: The agent does not rank which executive's testimony is more reliable. Students must exercise judgment about whose perspective carries more weight given their role and incentives. Executive A (CFO) has financial incentives to consolidate (cost savings appear on their scorecard). Executive B (Regional Director, Thailand) has local knowledge but career incentives to keep their region independent. Executive C (COO) is closest to operational reality but has been wrong about past consolidation timelines.

**3. Layer 3 — Guardrails (Rule Classification)**

| Rule                             | Classification | Enforcement           | Violation Response                                                                                                                                               |
| -------------------------------- | -------------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Model constraint (same for all)  | Critical       | Hard (system config)  | Students cannot change the model; configuration is locked at the platform level                                                                                  |
| Scope boundary (case data only)  | Critical       | Hard (agent config)   | Agent refuses queries about companies or data not in the case pack; logs the attempt                                                                             |
| Session time limit (3 hours)     | Critical       | Hard (platform)       | Session terminates at 3:00:00; deliberation log sealed with timestamp. Approved extra time (for example, for a disability) is set per student before the session |
| No cross-student sharing         | Critical       | Hard (lab policy)     | Supervised session; network monitoring blocks messaging; violation flagged for academic integrity review                                                         |
| Memo length (1500 words +/- 10%) | Advisory       | Soft (agent reminder) | Agent reminds student if draft exceeds limit but does not enforce; student decides how to cut                                                                    |
| Citation format (APA 7th)        | Advisory       | Soft (agent reminder) | Agent suggests corrections but accepts non-standard citations; rubric does not penalize formatting deviations                                                    |

**Advisory rationale:** Memo length and citation format are advisory because they create space for student judgment. A student who writes 1650 words because their analysis genuinely requires it demonstrates different judgment than one who writes 1650 words because they did not edit. Grading the decision (did they consider the trade-off?) is more informative than enforcing the rule. If all rules are critical, the student's only contribution is prompt quality, which collapses the assessment to a prompt-engineering test.

**4. Layer 4 — Instructions (Workflow Phases)**

| Phase       | Time      | Inputs                                | Expected Outputs                   | Evidence Captured                                                                                                          |
| ----------- | --------- | ------------------------------------- | ---------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| Orientation | 0:00-0:15 | Case pack, rubric, framework          | Student confirms reading of rubric | Timestamp of rubric acknowledgment                                                                                         |
| Exploration | 0:15-1:00 | Case document + AI agents             | Initial questions and hypotheses   | Every query logged; decision points flagged when student changes direction                                                 |
| Analysis    | 1:00-2:00 | Exploration insights + framework      | Structured analysis draft          | Corrections logged (when student tells the AI it is wrong); redirections logged (when student changes analytical approach) |
| Synthesis   | 2:00-2:40 | Analysis draft + executive interviews | Recommendation memo draft          | Sources of each claim traced (case data vs AI suggestion vs student judgment)                                              |
| Submission  | 2:40-3:00 | Final memo + deliberation log         | Sealed deliverable                 | Hash-chained log sealed; student self-assessment of strongest and weakest decision                                         |

**Gate:** Between Exploration and Analysis, the student must state their preliminary hypothesis in one sentence and identify the single biggest uncertainty in their analysis. The AI confirms receipt but does not evaluate the hypothesis. This gate prevents students from diving into memo-writing without having formed a position — a pattern that produces AI-parroted output with no student judgment.

**5. Layer 5 — Learning (System Observations)**

| Observable                    | What It Reveals                                                                                                   |
| ----------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Redirection count             | How many times the student changed the AI's analytical direction. Zero redirections suggests passive acceptance.  |
| Contradiction detection       | Whether the student identified conflicts between AI output and case data (especially the Thailand regulatory gap) |
| Question depth progression    | Whether questions became more specific over time (shallow-to-deep) or stayed generic throughout                   |
| Source attribution pattern    | Whether the student's memo claims trace to case data, AI suggestions, or the student's own synthesis              |
| Time allocation across phases | Whether the student spent disproportionate time in exploration (indecisive) or synthesis (rushed analysis)        |

**6. Rubric (5 Dimensions — Deliberation Quality; marker's copy)**

| Dimension                 | What It Measures                                                             | Developing (1-2)                                                                            | Proficient (3-4)                                                                              | Distinguished (5-6)                                                                                               |
| ------------------------- | ---------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------- |
| Question strategy         | Quality and progression of questions asked to the AI                         | Questions are generic or repetitive; no follow-up when AI gives incomplete answers          | Questions target specific case data; at least one follow-up that deepens the analysis         | Questions reveal a deliberate strategy; student probes assumptions and tests alternative framings                 |
| Redirection effectiveness | Student's ability to correct or redirect the AI when it is wrong or generic  | No redirections, or redirections that repeat the same question without specifying the issue | At least one effective redirection that changes the AI's output in a substantive way          | Multiple redirections that demonstrate the student knows what good analysis looks like and steers toward it       |
| Contradiction recognition | Student's ability to spot conflicts between AI output and case evidence      | Misses the Thailand regulatory gap and other conflicts between AI output and interview data | Identifies at least one conflict and notes it in the deliberation log                         | Identifies the Thailand gap and at least one other conflict; uses conflicts to strengthen the recommendation      |
| Judgment under ambiguity  | Student's handling of conflicting executive perspectives                     | Accepts the AI's implicit weighting of executives without questioning credibility or motive | Acknowledges that executives disagree; weights at least one perspective with stated rationale | Explicitly evaluates executive credibility based on role, incentives, and information access; justifies weighting |
| Constraint compliance     | Student's awareness of and respect for the assessment's operating boundaries | Violates advisory rules without acknowledging the trade-off; or ignores scope boundaries    | Complies with critical rules; deviates from advisory rules with brief justification           | Demonstrates awareness of the constraint envelope as a design; explains which constraints shaped their analysis   |

**7. AI-Resilience Argument**

This assessment grades the student's deliberation, not the memo, so a more powerful model that writes a better first analysis does not raise the grade by itself. The Thailand gap is a planted omission: a better model cannot know the content of page 14, and the student must bring it in. The design is not safe forever: a better model may ask by itself whether local rules have changed or may leave fewer errors to correct, so Professor Tan runs the new model on the case before each semester and plants a new gap if the model finds the old one.

## Scoring

| Criterion                                                                                                                        | Points  |
| -------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Layer 1 defines agents with deliberate knowledge gaps (not just "what they know" but "what they do not know")                    | 2       |
| Layer 2 specifies at least one deliberate exclusion from the knowledge base with pedagogical rationale                           | 1       |
| Layer 3 classifies at least 6 rules with at least 2 advisory; advisory rationale explains the pedagogical value of slack         | 2       |
| Layer 4 workflow includes evidence requirements at each phase and at least one gate                                              | 1       |
| Layer 5 names observables that reveal thinking quality, not just activity metrics                                                | 1       |
| Rubric dimensions grade deliberation quality; no dimension grades output polish or factual recall                                | 2       |
| AI-resilience argument explains why a better model does not make the assessment trivial, without a promise that it holds forever | 1       |
| Penalty: any rubric dimension that can be scored without reading the deliberation log                                            | -1 each |
| **Total (before penalties)**                                                                                                     | **10**  |

## Extensions

- **Variant A (scale challenge — 500 students, no supervised lab).** Redesign the same assessment for an asynchronous online setting where students complete the task over 48 hours on their own devices. Which guardrails must change classification? (Model constraint becomes harder to enforce without lab infrastructure. Scope boundary needs anti-gaming design. Session time limit cannot be hard-enforced.) What new Layer 5 observables are needed to detect collusion or prompt-sharing? The practitioner must identify at least 3 guardrail reclassifications and 2 new observables.

- **Variant B (Spectrum Level transition — from Level 1 to Level 2).** Professor Tan runs the same course next semester and wants to move to Spectrum Level 2 (Partial Freedom): the instructor defines Layer 3 (Guardrails) and Layer 4 (Instructions), but students now define Layer 1 (their own agent configuration) and Layer 2 (their own knowledge base). Redesign the rubric: which dimensions stay, which are replaced, and what new dimensions are needed to assess agent design quality? The practitioner must produce the revised rubric and explain why at least one Level 1 dimension no longer applies at Level 2.

- **Variant C (cross-disciplinary transfer — nursing clinical placement).** Apply the same Level 1 structure to a nursing course where students use an AI agent to analyze a patient case. The case contains vital signs, medication history, and nursing notes. The deliberate knowledge gap is that the AI does not know the patient's cultural background (documented in the admission notes but excluded from the agent's context). The practitioner must reconfigure all five layers for the nursing domain, demonstrating that the Level 1 structure transfers across disciplines while the content of each layer is domain-specific.
