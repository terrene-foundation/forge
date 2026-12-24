---
drill_id: DR-SC-P-047-FULL
source_atom: SC-P-047
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Apply Recursive Dual Plane to Educational Design

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Chen teaches PPOL6200 Urban Policy Analysis (graduate, 40 students, Semester 1) at a university piloting AI-assisted assessment. The third assignment (worth 30%) requires students to draft a policy brief on urban housing affordability for a fictional city council. Students receive a data pack containing: census housing data (5 years), three stakeholder interview transcripts (a developer, a tenant advocacy group director, and a city planner who disagree on whether density regulations should be relaxed), a comparative policy table (4 cities that tried different interventions), and an economic model showing projected rent trajectories under three regulatory scenarios.

The assignment operates at COE Spectrum Level 2 (Partial Freedom). Professor Chen defines:

- **Layer 3 (Guardrails):** Scope boundary (city council context only — no federal policy proposals), evidence standard (every claim supported by data pack or peer-reviewed source), no fabricated citations, model constraint (same model for all students), and a 2500-word limit on the final brief.
- **Layer 4 (Workflow):** Four phases — (1) Stakeholder Mapping (30 min), (2) Evidence Synthesis (45 min), (3) Policy Option Development (45 min), (4) Brief Drafting and Submission (30 min) — with a gate between phases 2 and 3 requiring the student to state their preliminary policy position and the strongest counter-argument.

Students define:

- **Layer 1 (Intent):** Which agent specializations to configure and how to route queries. Students choose from available agent templates (Policy Analyst, Economics Advisor, Stakeholder Simulator, Data Interpreter) and may configure up to 3 agents with specific knowledge scopes.
- **Layer 2 (Context):** Which documents from the data pack to prioritize in the agent's knowledge base, whether to load the full comparative policy table or only specific cities, and how to structure the progressive-disclosure hierarchy.

Professor Chen's concern: "I want to see whether students can design an AI setup that reflects genuine understanding of the policy problem. A student who loads everything and asks generic questions has a different understanding than one who strategically loads the tenant interviews first, configures a Stakeholder Simulator to test whether the developer's claims hold under the economic model, and only then loads the comparative data to find precedents. The design choices ARE the thinking."

The practitioner must draw the Dual Plane diagram, distinguish Trust Plane contributions from Execution Plane outputs, design process-grading rubric criteria, and explain the failure mode of output-only grading.

## Task

1. **Draw the Dual Plane diagram for this assessment.** Label the Trust Plane (instructor-defined elements) and the Execution Plane (student activities). Show the observation flow from Execution Plane to Trust Plane. Because this is Level 2, identify which elements are student-owned Trust Plane contributions (agent design and knowledge base choices) vs student Execution Plane activities (prompting, drafting).

2. **Identify which student behaviors are Trust Plane contributions vs Execution Plane outputs.** List at least 3 of each, correctly categorized. For Level 2, remember that the student's agent design and knowledge base choices are Trust Plane contributions even though they happen in the student's workspace — they define the constraint environment for the student's own AI interaction.

3. **Design 4 rubric criteria that assess Trust Plane contribution quality.** They are the process part of the grade; at Level 2 a separate output criterion comes on top (see SC-P-036), and you do not write it here. Each criterion must be unscorable without reading the deliberation log. For each criterion: name, what it measures, and performance descriptors at three levels (developing / proficient / distinguished).

4. **Explain what breaks when the assessment grades the policy brief's output quality instead of the student's orchestration process.** Connect the explanation to AI-resilience: why does output-only grading become invalid as models improve?

## Model Answer

**1. Dual Plane Diagram**

```
┌─────────────────────────────────────────────────────────┐
│                       TRUST PLANE                       │
│                   (Instructor-defined)                  │
│                                                         │
│  Rubric criteria          Grading calibration anchors   │
│  Layer 3 guardrails:      Layer 4 workflow:             │
│    • Scope boundary         • 4-phase structure         │
│    • Evidence standard      • Gate at phase 2→3         │
│    • No fabricated cites    • Time allocations          │
│    • Model constraint       • Submission seal           │
│    • 2500-word limit                                    │
│                                                         │
│  Final decision on every grade                          │
└──────────────────────┬──────────────────────────────────┘
                       │ Trust flows down
                       │ (constraints define the envelope)
                       ▼
┌─────────────────────────────────────────────────────────┐
│            STUDENT TRUST PLANE CONTRIBUTIONS            │
│                (Student-owned at Level 2)               │
│                                                         │
│  Layer 1 choices:           Layer 2 choices:            │
│    • Agent selection          • Document prioritization │
│      (which 3 of 4?)          • Knowledge hierarchy     │
│    • Agent configuration      • Exclusion decisions     │
│    • Routing rules              (what NOT to load)      │
│                                                         │
│  Judgment during the work:                              │
│    • Redirecting when the AI misses a perspective       │
│    • Rejecting or correcting AI output                  │
│    • Position and counter-argument at the gate          │
└──────────────────────┬──────────────────────────────────┘
                       │ Student's constraint
                       │ environment shapes execution
                       ▼
┌─────────────────────────────────────────────────────────┐
│                     EXECUTION PLANE                     │
│                     (AI interaction)                    │
│                                                         │
│  Prompts sent to the configured agents                  │
│  AI outputs                                             │
│  Drafting the policy brief                              │
│  Formatting and citation mechanics                      │
│  Final deliverable text                                 │
└──────────────────────┬──────────────────────────────────┘
                       │ Observation flows up
                       │ (deliberation log)
                       ▼
┌─────────────────────────────────────────────────────────┐
│                     OBSERVATION FLOW                    │
│                                                         │
│  Deliberation log captures:                             │
│    • Agent configuration decisions + rationale          │
│    • Knowledge base construction choices                │
│    • Every query, redirection, correction               │
│    • Gate evidence (preliminary position + counter-arg) │
│    • Time allocation across phases                      │
│                                                         │
│  Assessment agents (Rubric Scorer, Pattern Detector,    │
│  ...) read the log and prepare evidence.                │
│  They are tools, not part of the Trust Plane.           │
│                                                         │
│  Flows to → the instructor, who decides                 │
└─────────────────────────────────────────────────────────┘
```

**Key structural insight:** At Level 2, the diagram has THREE tiers, not two. The instructor's Trust Plane sits at the top (fixed constraints). The student's Trust Plane contributions (agent design and knowledge base choices) sit in the middle — these are constraint-setting activities that the student now owns. The Execution Plane (actual AI interaction) sits at the bottom. The assessment agents are not in the Trust Plane, because CARE says that no AI agent operates there: they prepare evidence, and the instructor decides. This three-tier structure IS the recursive Dual Plane: the student's Trust Plane contributions create a local constraint environment within the instructor's global constraint envelope. The assessment must evaluate both the instructor-bounded judgment (redirections and corrections during the work) AND the student's design judgment (Layer 1 and Layer 2 choices).

**2. Trust Plane Contributions vs Execution Plane Outputs**

**Trust Plane contributions (student behaviors that define constraints or exercise judgment):**

| #   | Behavior                                                                                                                                                                                                                                                                                           | Why it is a Trust Plane contribution                                                                                                                                                                                                                              |
| --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Agent selection — choosing to configure a Stakeholder Simulator rather than a generic Policy Analyst                                                                                                                                                                                               | Defines the constraint environment for subsequent interaction. This choice reflects domain understanding: the student recognizes that the stakeholder conflict is the analytical crux, not the economic data.                                                     |
| 2   | Knowledge base exclusion — choosing NOT to load the full comparative policy table initially, loading only cities with similar demographics                                                                                                                                                         | Exercises judgment about what information the AI should have access to. This is a Trust Plane decision because it bounds the AI's knowledge, forcing the student to introduce comparative data deliberately rather than letting the AI draw uncritical analogies. |
| 3   | Redirection during analysis — telling the AI "your rent projection ignores the tenant advocacy group's point about informal housing markets, re-run the scenario with that variable"                                                                                                               | Exercises judgment within constraints. The student identifies a gap between AI output and case evidence and specifies the correction. This requires domain knowledge the AI does not have.                                                                        |
| 4   | Gate evidence — stating "my preliminary position is that targeted density relaxation near transit corridors is viable, but the strongest counter-argument is that the developer's projections assume construction costs that the economic model shows have risen 40% since the data was collected" | Demonstrates the student's ability to hold a position and identify its vulnerability. This is judgment, not output.                                                                                                                                               |

**Execution Plane outputs (products of AI interaction, not student judgment):**

| #   | Output                                                              | Why it is an Execution Plane output                                                                                                                         |
| --- | ------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | The AI's generated policy option summaries                          | Produced by the AI within the constraints the student set. The quality of these summaries reflects the model's capability, not the student's judgment.      |
| 2   | The final policy brief text (2500 words)                            | The deliverable is the output of the orchestration process. Its polish, structure, and persuasiveness are partly model-determined.                          |
| 3   | Citation formatting and reference list                              | Mechanical output that any AI can produce correctly given the right sources loaded in the knowledge base.                                                   |
| 4   | The AI's initial stakeholder analysis before the student intervened | This is what the AI produced before the student exercised judgment. It is Execution Plane output that the student's Trust Plane contribution then modified. |

**3. Rubric Criteria (Trust Plane Contribution Quality)**

| Criterion                               | What It Measures                                                                                                                                         | Developing (1-2)                                                                                                                                                                                                  | Proficient (3-4)                                                                                                                                                                                                       | Distinguished (5-6)                                                                                                                                                                                                                                                                                                                                                |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Agent design rationale**              | Whether the student's Layer 1 choices (which agents, what routing rules) reflect domain understanding of the policy problem                              | Selects agents arbitrarily or loads all available templates without differentiation; no stated rationale for configuration choices; routing rules are absent or generic ("send everything to the Policy Analyst") | Selects agents that address the problem's key dimensions (e.g., a Stakeholder Simulator for the conflict, a Data Interpreter for the economic model); states a rationale that connects agent choice to analytical need | Agent selection reveals a strategy: agents are configured with complementary scopes that force the student to synthesize across perspectives; routing rules reflect deliberate analytical sequencing (e.g., "stakeholder analysis before economic modeling because the conflict frames which economic variables matter")                                           |
| **Knowledge base construction**         | Whether the student's Layer 2 choices (what to load, what to exclude, how to structure the hierarchy) demonstrate judgment about information relevance   | Loads everything available without prioritization; no progressive-disclosure structure; cannot explain why any document was included or excluded                                                                  | Prioritizes documents relevant to their preliminary analytical angle; excludes at least one source with stated reason; structures knowledge so that session-level context differs from on-demand reference             | Constructs a knowledge hierarchy that reflects an analytical theory: loads stakeholder interviews at session level (the conflict is the starting point), puts economic model on demand (data is consulted to test claims, not to generate them), and excludes or defers comparative data until the student's own position is formed — preventing premature analogy |
| **Redirection effectiveness**           | Whether the student corrected or redirected the AI when it produced analysis that missed key case evidence or stakeholder perspectives                   | No redirections in the deliberation log, or redirections that restate the original prompt without specifying what was wrong; accepts AI output at face value even when it contradicts case data                   | At least one effective redirection that specifies what the AI missed (e.g., "you ignored the tenant advocacy group's data on informal housing"), resulting in substantively changed analysis                           | Multiple redirections that demonstrate the student knows what good policy analysis looks like: catches AI assumptions that conflict with case evidence, specifies the correction in domain terms, and uses the corrected output to strengthen the argument rather than just noting the error                                                                       |
| **Judgment under stakeholder conflict** | What the student did when the AI merged the three-way stakeholder disagreement (developer vs tenant advocate vs city planner) into one "balanced" answer | Accepts the AI's default synthesis; the log contains no question about interests, incentives, or data quality of the three stakeholders                                                                           | Asks the AI at least once whose information supports a claim, and records before drafting which stakeholder gets more weight and why                                                                                   | Tests the stakeholders' claims against each other or against the data in the log (e.g., "the developer's cost projections are self-interested; compare them with the economic model"), changes or confirms the first position because of the result, and records the reason                                                                                        |

**Log-dependency verification:** Every criterion above requires reading the deliberation log to score. Agent design rationale is visible only in the student's configuration decisions and stated reasoning at session start. Knowledge base construction is visible only in the loading and exclusion decisions logged before analysis begins. Redirection effectiveness requires reading the interaction transcript to see when the student pushed back. Judgment under stakeholder conflict needs care: a good brief also weighs the stakeholders, and an AI can write that text. So the criterion asks for the steps in the log (question, test, change of position) and not for the weighing in the brief. A blind reviewer reading only the 2500-word policy brief could not score any of these four criteria.

**Not the whole grade:** At Level 2 the COE spec assesses agent design, knowledge base, AND output. These four criteria are the process part. The full rubric adds an output criterion, as SC-P-036 does. What must not happen is a grade from the output alone.

**4. What Breaks With Output-Only Grading**

If Professor Chen grades the policy brief's output quality — persuasiveness of the argument, depth of economic analysis, number of citations, professional formatting — the assessment collapses in three ways:

**First, AI-completability.** A more powerful model next semester will produce a more persuasive argument, deeper economic analysis, more precise citations, and better formatting. Output quality tracks model capability, not student capability. The student's contribution to a Level 2 assessment is their design judgment (which agents, which knowledge, which redirections) — and the final output shows little of it. Grading only the brief's quality means grading mostly the AI's work and attributing it to the student.

**Second, invisible design judgment.** The difference between a student who strategically configured a Stakeholder Simulator to test the developer's claims and a student who loaded everything and asked "write me a policy brief" is invisible in the final output if the model is good enough. Both students may produce an equally polished brief. But the first student exercised Trust Plane judgment — agent design, knowledge hierarchy, targeted redirection — while the second delegated the entire Trust Plane to the AI. Output-only grading cannot distinguish these two students.

**Third, spectrum regression.** A Level 2 assessment that grades only the output falls below even Level 1, which at least grades the judgment in the log: it evaluates what the student handed in, not how the student designed part of the constraint environment. The rubric must assess the student's Layer 1 and Layer 2 design choices as Trust Plane contributions. If it does not, the "partial freedom" is cosmetic — the student has the freedom to configure agents and knowledge bases, but the freedom is not assessed, so exercising it well is indistinguishable from exercising it poorly. The assessment no longer measures "designing within constraints" (Level 2 meta-competency).

## Scoring

| Criterion                                                                                                                                                  | Points                      |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------- |
| Dual Plane diagram correctly shows instructor Trust Plane, student Trust Plane contributions (Level 2), and Execution Plane as structurally distinct tiers | 2                           |
| Observation flow drawn from Execution Plane back to Trust Plane via deliberation log                                                                       | (included in diagram score) |
| At least 3 Trust Plane contributions correctly identified and explained                                                                                    | 1.5                         |
| At least 3 Execution Plane outputs correctly identified and explained                                                                                      | 1.5                         |
| 4 rubric criteria that each require the deliberation log to score; no criterion grades output polish, citation count, or deliverable quality               | 3                           |
| Failure-mode explanation connects output-only grading to AI-completability and to spectrum regression                                                      | 2                           |
| Penalty: any rubric criterion scorable from the final policy brief alone without the deliberation log                                                      | -2 each                     |
| **Total (before penalties)**                                                                                                                               | **10**                      |

## Extensions

- **Variant A (Level 1 comparison).** Redesign the same assessment at Level 1 (Full Constraint): the instructor defines all five layers, students operate only within the constraint envelope. Redraw the Dual Plane diagram — the middle tier shrinks: only judgment during the work stays with the student. Rewrite the rubric: which criteria from the Level 2 rubric no longer apply (agent design rationale and knowledge base construction disappear because the instructor defined those layers), and what replaces them (criteria that assess judgment within the fixed constraints, such as redirection quality and contradiction recognition)? The practitioner must explain how the Trust Plane boundary shift between Level 1 and Level 2 changes the assessment surface.

- **Variant B (Level 3 escalation).** Redesign the assessment at Level 3 (Full Freedom): the instructor defines nothing except minimal safety guardrails (no fabricated citations, academic integrity). The student defines all five layers. Redraw the Dual Plane diagram — the student now owns nearly the entire Trust Plane. The rubric must assess the student's constraint design quality: are the guardrails they set for themselves appropriate for the policy domain? Is their workflow structured to produce rigorous analysis, or does it skip the phases that enforce quality (no gate, no evidence requirements)? The practitioner must explain why Level 3 is harder to grade than Level 2 and what makes the assessment valid when the student controls the constraints.

- **Variant C (cross-domain transfer to clinical healthcare).** Apply the recursive Dual Plane to a nursing assessment where students use AI to develop a patient care plan. The instructor defines guardrails (medication safety constraints, scope-of-practice boundaries, patient confidentiality) and workflow (assessment → diagnosis → planning → evaluation). The student defines agent specializations (Clinical Advisor, Pharmacology Checker, Patient Advocate) and knowledge base (patient records, clinical guidelines, medication database). Redraw the Dual Plane diagram for this domain and identify which Trust Plane contributions are domain-specific (a nursing student's redirection when the AI suggests a medication contraindicated by the patient's history is a different Trust Plane contribution than a policy student's redirection when the AI ignores a stakeholder). The practitioner must demonstrate that the recursive structure transfers while the content of each tier is domain-specific.
