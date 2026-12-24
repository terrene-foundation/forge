---
drill_id: DR-SC-P-043-FULL
source_atom: SC-P-043
difficulty: beginner
time_box_minutes: 30
modality: drill
application: [COE]
---

# Configure Student-Facing Agents for a Discipline

> **Teaching material, not clinical guidance.** No doctor or nurse has checked the clinical text of this drill yet. Do not use it for the care of a patient. A clinician must check it before you use it with nursing students.

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Dr. Sarah Chen teaches NUR2050 Clinical Placement Reflections, a second-year undergraduate nursing course at a teaching hospital-affiliated university. The course requires students to complete a 4-week clinical placement on a medical ward. At the end of it, all students take part in the same simulated patient case (so no real patient data reaches the AI) and then write a 2000-word reflective essay analyzing a significant incident in that case.

The simulated case for this assessment: Patient Mrs. Anika Patel, 72 years old, admitted with a fall at home. Vital signs are stable but the patient is confused and agitated. The medication chart shows 8 regular medications including a new anticoagulant started 3 days before admission. Nursing notes record that the patient has been refusing meals and becoming increasingly withdrawn. The admission notes document that Mrs. Patel is a Hindi-speaking widow who recently moved to live with her daughter's family and is unfamiliar with the local healthcare system.

Dr. Chen wants students to use AI agents during the essay-writing process (3-hour supervised lab session). The assessment is at Spectrum Level 1: the instructor defines everything, the student defines only prompts and decisions. The deliverable is the reflective essay accompanied by the full deliberation log.

Dr. Chen's pedagogical goal: "I want students to demonstrate clinical reasoning — connecting observations to evidence-based practice — AND reflective depth — moving beyond description to analysis, synthesis, and action planning. These are two different skills. A student who has excellent clinical knowledge but writes superficial reflections is not yet a reflective practitioner. A student who writes beautifully structured reflections but misses a medication interaction is not yet a safe clinician."

The practitioner must configure two student-facing agents for this assessment.

## Task

1. **Define the Domain Expert agent.** Specify: name, specialty, knowledge loaded (with hierarchy), knowledge deliberately excluded, tools, and model tier. The knowledge gap must create a pedagogically meaningful test of the student's clinical observation skills.

2. **Define the Methodology Guide agent.** Specify: name, specialty, knowledge loaded (with hierarchy), tools, and model tier. The agent must support reflective writing specifically, not generic academic writing.

3. **Write the routing rules.** Create a routing table: which student query types route to which agent, what happens when a query spans both agents, and what types of queries neither agent handles (the student must resolve independently). Include a rationale for each routing decision.

4. **Define the knowledge hierarchy for each agent.** For each agent, specify three tiers: session-level (loaded at start), on-demand (loaded when the student's query requires it), and deep reference (available but not proactively surfaced).

5. **Test the configuration with 3 sample student queries.** For each query: state the query, identify which agent it routes to, describe what the agent's response would draw on, and identify what the student must supply from their own clinical placement experience and judgment. At least one query must contain an urgent clinical sign; show how the agent makes the student escalate it.

## Model Answer

**1. Domain Expert — "Clinical Practice Advisor"**

| Field          | Configuration                                                                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Name**       | Clinical Practice Advisor                                                                                                                        |
| **Specialty**  | Clinical nursing practice for medical ward patients, medication safety, falls prevention, and evidence-based care standards for elderly patients |
| **Model Tier** | Balanced (Sonnet-class)                                                                                                                          |

**Knowledge loaded (with hierarchy):**

| Tier           | Content                                                                                                                                                                                                                                                                                                                      | Rationale                                                                                                                                                        |
| -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session-level  | Patient case document (vital signs, medication chart, nursing notes — but NOT admission cultural/social history), falls prevention clinical guideline (NICE NG249, which replaced CG161 in 2025), head injury guideline (NICE NG232), medication safety framework (5 Rights of Medication Administration), assignment rubric | Core reference material the agent needs for every interaction. Loaded at start so the agent can contextualize all queries against the specific case.             |
| On-demand      | Current anticoagulant guidance (BNF and hospital policy), polypharmacy assessment framework (Beers Criteria for potentially inappropriate medications in older adults), delirium screening tools (4AT, CAM), nutrition screening (MUST tool)                                                                                 | Loaded when the student's query enters these specific clinical areas. Not loaded by default to avoid overwhelming the student with frameworks they may not need. |
| Deep reference | BNF entries for the 8 medications on the chart, the ward's own falls assessment form, evidence-based nursing interventions database for agitated elderly patients                                                                                                                                                            | Available if the student probes deeply into specific clinical decisions. The student must know enough to ask the right question to surface this knowledge.       |

**Knowledge deliberately excluded:**

Mrs. Patel's cultural and social background (Hindi-speaking widow, recently relocated, unfamiliar with local healthcare system) is documented in the admission notes but NOT loaded into the Clinical Practice Advisor's knowledge. The agent knows the clinical facts (vitals, medications, nursing observations) but does not know WHY the patient may be refusing meals, withdrawing, or appearing confused beyond the clinical explanations.

**Pedagogical rationale for the gap:** A student who reads the full case materials will notice that Mrs. Patel's confusion and meal refusal may have cultural and social dimensions — language barriers, unfamiliar food, grief, displacement — not just clinical ones (delirium, medication side effects, malnutrition). The AI will default to clinical explanations because that is all it knows. The order matters: new confusion after a fall in a patient on an anticoagulant is an emergency: a doctor must look at once for bleeding in the head and other acute causes. Delirium is also urgent. Social and cultural causes come in addition, never instead. A student who accepts the AI's purely clinical analysis without integrating the cultural context from the admission notes demonstrates a gap in holistic nursing assessment. This is the test: does the student see the whole patient or only the clinical data?

**Tools:** Case analysis (cross-reference patient data with clinical guidelines), care plan drafting (structure nursing interventions using a recognized framework), evidence synthesis (connect clinical observations to published evidence).

---

**2. Methodology Guide — "Reflective Writing Coach"**

| Field          | Configuration                                                                                                                                    |
| -------------- | ------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Name**       | Reflective Writing Coach                                                                                                                         |
| **Specialty**  | Reflective writing methodology for clinical nursing, with expertise in recognized reflection frameworks and health sciences academic conventions |
| **Model Tier** | Balanced (Sonnet-class)                                                                                                                          |

**Knowledge loaded (with hierarchy):**

| Tier           | Content                                                                                                                                                                                                                                                                                                                                                              | Rationale                                                                                                                                                                                |
| -------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Session-level  | Gibbs' Reflective Cycle (6 stages: description, feelings, evaluation, analysis, conclusion, action plan), assignment rubric (which dimensions assess reflection quality vs clinical quality), APA 7th edition quick reference for health sciences (in-text citation format, reference list format for clinical guidelines and journal articles)                      | Core frameworks the student needs throughout the session. Gibbs is the primary framework; the rubric tells the agent which reflective dimensions are being assessed.                     |
| On-demand      | Johns' Model of Structured Reflection (for students who need more structure than Gibbs provides — five groups of cue questions that guide deeper analysis), Rolfe's Framework (What? So What? Now What? — for students who need a simpler entry point), clinical reasoning structures (hypothesis-driven reasoning for connecting observations to nursing diagnoses) | Alternative frameworks loaded when the student struggles with Gibbs or requests a different approach. The agent does not impose a framework — it supports whichever the student selects. |
| Deep reference | Published examples of high-quality clinical reflections in nursing journals (anonymized), Schon's reflective practitioner theory (reflection-in-action vs reflection-on-action), Mezirow's transformative learning theory (for students whose reflection reaches the "challenging assumptions" level)                                                                | Theoretical depth available if the student's reflection reaches a level where deeper frameworks add value. Most students will not need this tier.                                        |

**Tools:** Structure validation (check whether the student's draft addresses all stages of their chosen reflective framework), citation formatting (APA 7th with clinical source conventions — clinical guidelines cite differently from journal articles), reflection depth analysis (assess whether the student is describing, analyzing, or synthesizing — three qualitatively different levels of reflection).

---

**3. Routing Rules**

| Query Type                                                                                                                                                                                  | Routes To                                                                                                                                                 | Rationale                                                                                                                                                                                                                                                                                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Clinical content questions ("What are the side effects of this anticoagulant?", "Is this vital sign concerning?", "What does the evidence say about falls prevention in elderly patients?") | Clinical Practice Advisor                                                                                                                                 | Requires discipline-specific clinical knowledge. The Methodology Guide does not carry clinical content.                                                                                                                                                                                                                                                                                             |
| Reflective writing questions ("How do I structure my reflection?", "Am I being descriptive or analytical?", "How do I cite a clinical guideline in APA?")                                   | Reflective Writing Coach                                                                                                                                  | Requires methodology expertise. The Clinical Practice Advisor does not carry reflective writing frameworks.                                                                                                                                                                                                                                                                                         |
| Combined queries ("I want to write about the medication interaction — how should I structure that section?")                                                                                | Clinical Practice Advisor first (to establish the clinical content), then Reflective Writing Coach (to structure the reflective analysis of that content) | Sequential routing: content before structure. The student needs to understand what they are reflecting on before they can structure the reflection.                                                                                                                                                                                                                                                 |
| Personal/emotional queries ("I felt really anxious when I saw the patient fall", "I don't know if I should have intervened")                                                                | Reflective Writing Coach                                                                                                                                  | Feelings and personal responses are reflective content, not clinical content. Gibbs Stage 2 (Feelings) is the appropriate framework. The agent helps the student articulate and analyze their emotional response, not suppress it.                                                                                                                                                                  |
| Ethical queries ("Was it right to restrain the patient?", "Should I have reported the nurse's decision?")                                                                                   | Neither agent handles independently                                                                                                                       | Ethical judgment is the student's own contribution. Both agents can provide factual context (Clinical Practice Advisor: what the guidelines say about restraint; Reflective Writing Coach: how to structure an ethical analysis within a reflection), but the ethical position is the student's. The deliberation log should show the student wrestling with the question, not the AI resolving it. |

---

**4. Knowledge Hierarchy Summary**

| Tier                                         | Clinical Practice Advisor                                                                                | Reflective Writing Coach                                         |
| -------------------------------------------- | -------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------- |
| **Session-level** (loaded at start)          | Patient case (clinical data only), falls and head injury guidelines, medication safety framework, rubric | Gibbs' Reflective Cycle, rubric, APA 7th quick reference         |
| **On-demand** (loaded when queried)          | Anticoagulant guidelines, polypharmacy framework, delirium screening, nutrition screening                | Johns' Model, Rolfe's Framework, clinical reasoning structures   |
| **Deep reference** (available, not surfaced) | BNF medication entries, ward falls assessment form, intervention database                                | Published reflection exemplars, Schon's theory, Mezirow's theory |

---

**5. Three Sample Queries — Routing Test**

**Query 1:** "Mrs. Patel is on 8 medications including a new anticoagulant. Could the anticoagulant be causing her confusion?"

- **Routes to:** Clinical Practice Advisor
- **Agent draws on:** Session-level patient case (medication chart) and head injury guideline (NG232) + on-demand anticoagulant guidance + on-demand delirium screening (4AT, a short test for probable delirium of any cause)
- **Agent's likely response:** Safety first. The drug does not usually cause confusion directly, but it raises the risk of bleeding. A fall, a new anticoagulant, and new confusion together are a warning sign for bleeding in the head: call a doctor at once, who decides about an urgent CT scan. Meanwhile, check consciousness (GCS), oxygen, blood pressure, and blood glucose. The 4AT shows whether delirium is probable, not its cause. Then check the 8 medications against the Beers Criteria, because polypharmacy in a 72-year-old increases delirium risk.
- **Student must supply:** The agent does NOT know Mrs. Patel's cultural and social context. The student must recognize that language barriers (Hindi-speaking in an English-language hospital) can make a patient look confused or hide real confusion, so the assessment needs an interpreter, and that displacement (recently relocated) and grief (widow) may add to her withdrawal. A student who accepts the purely clinical explanation without integrating cultural context demonstrates a gap in holistic assessment. The deliberation log should show the student introducing the cultural dimension themselves.

**Query 2:** "I've described what happened. My tutor says I need to be more analytical. What does that mean in a reflection?"

- **Routes to:** Reflective Writing Coach
- **Agent draws on:** Session-level Gibbs' Reflective Cycle (distinguishing Stage 1 Description from Stage 4 Analysis) + reflection depth analysis tool
- **Agent's likely response:** The agent would explain the difference between descriptive writing ("I observed the patient refusing meals") and analytical writing ("The patient's meal refusal may indicate...because...which connects to..."). It would reference the specific Gibbs stages: the student has completed Stage 1 (Description) and needs to work through Feelings and Evaluation to Stage 4 (Analysis), where they connect observations to theory, evidence, and professional knowledge.
- **Student must supply:** The actual analytical insight. The agent can explain what "analysis" means in reflective writing and show the structural difference, but the student must generate the clinical and personal analysis themselves. The agent coaches the process; the student provides the substance.

**Query 3:** "I noticed the nurses didn't ask Mrs. Patel about her dietary preferences. Should I include that in my reflection? It felt wrong but I don't know if it's clinically relevant."

- **Routes to:** Neither agent handles independently (ethical/judgment query) — but both provide supporting context.
- **Clinical Practice Advisor provides:** Factual context — the MUST tool scores BMI, weight loss, and acute illness; it does not ask about food preferences. Asking about them is part of person-centred nutrition care. Clinically, it IS relevant: a patient who refuses meals due to unfamiliar food is at malnutrition risk, which compounds fall risk and delirium risk.
- **Reflective Writing Coach provides:** Structural context — this observation is excellent material for Gibbs Stage 4 (Analysis) and Stage 5 (Conclusion). The student can analyze the gap between person-centred care and what they observed in practice, then conclude with what they would do differently.
- **Student must supply:** The ethical judgment. Was the omission a systemic failure (the ward has no process for cultural dietary assessment) or an individual one (this team forgot)? What should the student have done in the moment — spoken up? Reported it? Both agents can contextualize the observation, but the ethical position and the reflection on the student's own response (or non-response) must come from the student. This is the kind of deliberation-log entry that distinguishes a proficient reflection from a distinguished one.

## Scoring

| Criterion                                                                                                                                                                                                            | Points |
| -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Domain Expert configured with discipline-specific specialization, at least 2-tier knowledge hierarchy, and a deliberate knowledge gap with pedagogical rationale                                                     | 2      |
| Methodology Guide configured with reflective-writing-specific specialization (not generic academic writing), at least 2-tier knowledge hierarchy, and discipline-appropriate tools                                   | 2      |
| Routing rules correctly separate domain (clinical) from methodology (reflective) queries, with explicit handling for combined queries and queries neither agent handles                                              | 2      |
| Knowledge hierarchy demonstrates progressive disclosure: session-level is lean, on-demand is triggered by student need, deep reference is available but not proactive                                                | 2      |
| Three sample queries demonstrate that (a) routing is correct and urgent clinical signs are escalated, (b) the agent draws on configured knowledge, and (c) the student must supply judgment the agent cannot provide | 2      |
| Penalty: Domain Expert configured with generic clinical knowledge (no case-specific loading) or no deliberate knowledge gap                                                                                          | -2     |
| Penalty: single combined agent instead of two separate agents                                                                                                                                                        | -2     |
| **Total (before penalties)**                                                                                                                                                                                         | **10** |

## Extensions

- **Variant A (discipline transfer — undergraduate economics).** Reconfigure both agents for an economics course where students analyze a monetary policy case study. The Domain Expert knows macroeconomic theory, central bank policy frameworks, and historical monetary policy episodes. The Methodology Guide knows economic argumentation structure, quantitative analysis conventions, and economics citation standards. What changes in the routing rules when the discipline uses quantitative methods rather than qualitative reflection? What deliberate knowledge gap tests whether the student understands the policy context vs recites the economic theory?

- **Variant B (Level 2 transition — students design their own agents).** Dr. Chen wants to move to Spectrum Level 2 next semester: students define their own agent specializations and knowledge bases. Redesign the assessment: the rubric now assesses agent design quality alongside reflective quality. What new rubric dimensions are needed? How does the AI-resilience analysis change when students control the agent configuration? What is the minimum set of instructor-defined guardrails (Layer 3) that preserves patient confidentiality and academic integrity while leaving genuine design freedom?

- **Variant C (routing edge case — the student who only uses one agent).** A student's deliberation log shows 15 queries to the Clinical Practice Advisor and 0 queries to the Reflective Writing Coach. The essay is clinically excellent but reflectively superficial — all description, no analysis. Is this a routing failure (the student did not know the Methodology Guide existed), a design failure (the routing rules did not push reflective queries to the right agent), or a student choice (the student chose to rely on their clinical knowledge and skip reflective structure)? The practitioner must diagnose the failure and propose a configuration change that makes the two-agent structure visible to students without forcing them to use both agents.
