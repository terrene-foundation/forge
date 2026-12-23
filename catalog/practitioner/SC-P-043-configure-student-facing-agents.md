---
atom_id: SC-P-043
name: Configure student-facing agents for a discipline
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, attend-how]
applications: [COE]
spec_lineage:
  - CO § Layer 1 Intent — Student-facing agent specializations (Domain Expert + Methodology Guide)
  - CO § Layer 2 Context — Knowledge hierarchy (what each agent knows, progressive disclosure)
  - CO § Layer 1 Intent — Routing rules (task-type to agent mapping)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Agent: Domain Expert\nSpecialty: Discipline-specific knowledge and reasoning\nKnowledge: Course materials, methodology, disciplinary conventions\nTools: Research, drafting, analysis\nModel Tier: Balanced (Sonnet-class)"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Agent: Methodology Guide\nSpecialty: Research methodology and argument structure\nKnowledge: Disciplinary research methods, citation standards\nTools: Structuring, citation, methodology validation\nModel Tier: Balanced (Sonnet-class)"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Content drafting | Domain Expert | Discipline-specific knowledge needed\nResearch methodology | Methodology Guide | Method expertise distinct from domain"
  - path: atelier/co-education/.claude/agents/learner/deep-analyst.md
    polarity: POSITIVE
    quote: "You are a deep analysis specialist focused on evaluating argument strength, identifying logical fallacies, assessing evidence quality, and uncovering gaps in academic work."
  - path: atelier/co-education/.claude/agents/learner/research-assistant.md
    polarity: POSITIVE
    quote: "You are a research assistant for undergraduate and graduate students. You help students find credible academic sources, evaluate their quality, organize literature into coherent themes, and build annotated bibliographies."
  - path: atelier/co-education/.claude/agents/instructor/assessment-designer.md
    polarity: POSITIVE
    quote: "Assessments resist trivial AI completion when they:\n- Require **context-specific application** (the student's own data, their institution, their clinical placement)\n- Involve **process documentation** (showing the reasoning journey, not just the destination)"
evidence_note: "Draft. Cites design sources only: the COE spec and agent definitions. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the two student-facing agents, their fields, the routing rules, and the knowledge hierarchy. This atom's own suggestions, untested: the four decisions per agent, the deliberate knowledge gaps, and the nursing configuration in the drill.

Configure the two student-facing agents defined by COE — Domain Expert and Methodology Guide — for a specific academic discipline. The instructor must make four decisions per agent:

1. **Specialization**: what the agent knows deeply and what it does not know (deliberate gaps that require student judgment).
2. **Knowledge**: the documents, frameworks, and conventions loaded into the agent's context, structured as a hierarchy (session-level, on-demand, deep reference).
3. **Tools**: the capabilities the agent has (research, drafting, analysis for Domain Expert; structuring, citation, methodology validation for Methodology Guide).
4. **Routing rules**: which student query types go to which agent, what happens when a query spans both agents, and what the student must do themselves (no agent handles it).

This is distinct from configuring assessment agents (SC-P-040), which are instructor-side and operate on deliberation logs. Student-facing agents interact directly with students during the assessment. The configuration is discipline-specific: a nursing Domain Expert and a finance Domain Expert have different knowledge, different tools, and different routing rules even though they share the same structural role.

The move is the translation from COE's generic agent template to a working discipline-specific configuration. The template says "Knowledge: Course materials, methodology, disciplinary conventions." The practitioner must decide which course materials, which methodology, and which conventions — and crucially, what to deliberately exclude from the agent's knowledge so the student must supply their own judgment.

## When it fires

When an instructor is setting up AI-assisted assessment for a course and needs to configure the agents students will interact with. The trigger is the moment the instructor moves from "students will use AI" (a policy decision) to "students will interact with these specific agents configured with this specific knowledge" (a design decision). It also fires when an instructor notices that students across different sections of the same course are getting inconsistent AI assistance — the diagnosis is usually that the agents were not configured with discipline-specific precision, leaving the AI to fall back on its training data's dominant conventions (generic academic style rather than discipline-specific conventions).

## What it serves

CO § Layer 1 (Intent) defines two student-facing agents, each configured by the instructor:

- **Domain Expert**: Specialty is "discipline-specific knowledge and reasoning." Knowledge includes "course materials, methodology, disciplinary conventions." Tools are "research, drafting, analysis." Model tier is "Balanced (Sonnet-class)." This agent handles content-related queries: when a student asks about the subject matter, applies a framework, or drafts discipline-specific content, the query routes to Domain Expert.

- **Methodology Guide**: Specialty is "research methodology and argument structure." Knowledge includes "disciplinary research methods, citation standards." Tools are "structuring, citation, methodology validation." Model tier is "Balanced (Sonnet-class)." This agent handles process-related queries: when a student asks how to structure an argument, which research method to use, how to cite a source, or whether their methodology is appropriate, the query routes to Methodology Guide.

The COE routing rules table specifies: "Content drafting → Domain Expert (discipline-specific knowledge needed)" and "Research methodology → Methodology Guide (method expertise distinct from domain)." The separation is deliberate: a single combined agent would merge domain knowledge with methodological guidance, making it harder for the student to distinguish between "what I know about the subject" and "how I am investigating the subject" — a distinction that is pedagogically critical because the assessment may grade these separately.

CO § Layer 2 (Context) defines the knowledge hierarchy: the assignment brief loaded at session start, the rubric, disciplinary conventions, and the methodology guide. This hierarchy applies to both agents but with different emphasis: the Domain Expert's primary knowledge is course materials and disciplinary conventions; the Methodology Guide's primary knowledge is research methods and citation standards. Both share the assignment brief and rubric.

## Evidence walkthrough

- **COE spec § Student-Facing Agents** (POSITIVE) — The spec defines both agents with structured fields: name, specialty, knowledge, tools, and model tier. The two-agent structure encodes a pedagogical design choice: domain knowledge and methodological knowledge are separated so the student experiences them as distinct capabilities. The routing rules table makes the separation operational: content drafting routes to Domain Expert, research methodology routes to Methodology Guide. The spec uses the same fields for both agents and names no discipline, so this atom keeps the structure fixed and varies the content of each field.

- **deep-analyst agent** (POSITIVE) — The COE learner deep-analyst agent shows what a student-facing agent definition contains: a specialty ("evaluating argument strength, identifying logical fallacies, assessing evidence quality, and uncovering gaps in academic work"), a process, a list of known pitfalls (sample size, time period selection bias, autocorrelation, hindsight bias), and a fixed output format. It is written for academic work in general, not for one discipline. To turn a definition like this into a Domain Expert, the instructor still has to add the discipline's own materials, methods, and conventions.

- **research-assistant agent** (POSITIVE) — The COE learner research-assistant agent is close to the Methodology Guide role. It helps students "find credible academic sources, evaluate their quality, organize literature into coherent themes, and build annotated bibliographies." It carries method knowledge: the CRAAP test for source evaluation, a ranking of source types, and the difference between peer-reviewed articles, working papers, institutional reports, and opinion pieces. It is also general: it notes that "flagship journals vary by discipline," which leaves the discipline's own journal list for the instructor to supply. The pair suggests a routing boundary: one agent helps the student find and evaluate sources, and the other helps test the argument built on them.

- **assessment-designer agent** (POSITIVE) — The instructor-side assessment-designer specifies that AI-resilient assessments require "context-specific application (the student's own data, their institution, their clinical placement)" and "process documentation (showing the reasoning journey, not just the destination)." This has direct implications for student-facing agent configuration: this atom suggests configuring the Domain Expert with context-specific knowledge (the specific case, the specific clinical placement, the specific dataset) rather than generic domain knowledge, so that the assessment tests the student's judgment within a specific context. The Methodology Guide must support process documentation by structuring the student's reasoning journey — not just producing a final output.

## How to drill it

An instructor teaching undergraduate nursing (clinical placement reflections) needs to configure 2 student-facing agents. The practitioner must:

1. **Define the Domain Expert.** Specialty: clinical nursing practice, patient safety protocols, evidence-based care standards. Knowledge to load: the clinical placement case (patient history, vital signs, medication chart, nursing notes), clinical reasoning frameworks (SBAR, clinical decision-making models), patient safety standards (falls prevention, medication safety, infection control). Knowledge deliberately excluded: the patient's cultural background (documented in admission notes but withheld from the agent — the student must integrate this from their own reading). Tools: case analysis, care plan drafting, evidence synthesis.

2. **Define the Methodology Guide.** Specialty: reflective writing methodology and clinical reasoning structure. Knowledge to load: reflective writing frameworks (Gibbs' Reflective Cycle, Johns' Model of Structured Reflection, Rolfe's Framework), citation standards for health sciences (APA 7th with clinical source conventions), clinical reasoning structures (hypothesis-driven reasoning, pattern recognition). Tools: structure validation, citation formatting, reflection depth analysis.

3. **Write the routing rules.** Define which student queries route to which agent, what happens when a query spans both, and what queries neither agent handles (the student must resolve independently). Test the routing with 3 sample student queries.

4. **Define the knowledge hierarchy.** For each agent, specify what is loaded at session start (assignment brief, case document, rubric), what is loaded on demand (full clinical guidelines, complete framework descriptions), and what is deep reference (research literature on the clinical condition, extended case history).

5. **Test the configuration with 3 sample queries.** For each query, state which agent it routes to, what the agent's likely response draws on, and what the student must supply from their own judgment.

Score: 2 points per agent correctly configured with specialization + knowledge + tools + deliberate gap (4 total), 2 points for routing rules that correctly separate domain from methodology, 2 points for knowledge hierarchy with at least 2 tiers per agent, 2 points for sample queries that demonstrate routing correctness and student judgment requirements.

## Common failure mode

The practitioner configures a single combined agent instead of two — a "Nursing AI Assistant" that handles both clinical content and reflective methodology. This collapses the Domain Expert / Methodology Guide distinction and produces an agent that cannot be assessed on two dimensions independently. When the instructor grades "quality of clinical reasoning" and "quality of reflective writing," a single agent makes it impossible to tell whether the student is struggling with the clinical content or the reflective process. The two-agent separation makes the student's interaction pattern a diagnostic signal: a student who spends most time with the Domain Expert and little with the Methodology Guide may understand the clinical case but struggle to structure their reflection.

A second failure mode: configuring the Domain Expert with generic clinical knowledge instead of case-specific knowledge. A Domain Expert loaded with "general nursing practice" will answer any clinical question from its training data, making the assessment trivially AI-completable — the student can ask the agent to generate the clinical analysis without reading the case. A Domain Expert loaded with the specific clinical placement case, with a deliberate knowledge gap (the patient's cultural background), forces the student to read the case materials themselves and supply the missing context from their own understanding.

## Related atoms

- SC-P-040 (assessment agents) — the instructor-side complement. Assessment agents operate on deliberation logs; student-facing agents interact with students. This atom covers the student-facing side.
- SC-P-035 (Level 1 assessment design) — where student-facing agents operate within full constraints. The instructor defines the agents (this atom) and the student interacts within those constraints (SC-P-035).
- SC-P-036 (Level 2 assessment design) — where students DESIGN their own agent configurations. This atom teaches the instructor to configure agents; at Level 2, the students learn the same skill.
- SC-A-013 (agent specialization routing) — the general principle of routing by task type to specialized agents. This atom is the COE-specific instantiation for student-facing agents.
- SC-A-012 (CLAUDE.md as Layer 2 context) — the knowledge loading pattern. The assignment brief functions as the CLAUDE.md for student-facing agents: the single document that sets the context for the student's session.
