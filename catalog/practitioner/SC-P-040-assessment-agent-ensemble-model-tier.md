---
atom_id: SC-P-040
name: Design an assessment agent ensemble with model tier selection
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, attend-how]
applications: [COE]
spec_lineage:
  - CO § Step 2 Layer 1 Intent — Assessment agent specializations (5 agents with distinct knowledge and tools)
  - CO § Step 2 Layer 1 Intent — Routing rules (7 task-type to agent mappings)
  - EATP § 02-trust-lineage-chain — Model tier as trust decision (reasoning-heavy tasks require higher-trust models)
journal_evidence:
  - path: atelier/co-education/.claude/agents/instructor/assessment-designer.md
    polarity: POSITIVE
    quote: "Assessments resist trivial AI completion when they:\n- Require **context-specific application** (the student's own data, their institution, their clinical placement)\n- Involve **process documentation** (showing the reasoning journey, not just the destination)"
  - path: atelier/co-education/.claude/agents/instructor/rubric-builder.md
    polarity: POSITIVE
    quote: "Build criterion-referenced rubrics with explicit criteria, performance levels, and descriptors... Ensure inter-rater reliability so two markers using the same rubric reach similar conclusions"
  - path: atelier/co-education/.claude/agents/instructor/pedagogical-reviewer.md
    polarity: POSITIVE
    quote: "Never say 'this is fine.' Every assessment has room for improvement. Find it... Classify issues as Critical (must fix), Major (should fix), or Minor (worth fixing)."
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Agent: Rubric Scorer\nSpecialty: Score deliberation log against rubric dimensions\nKnowledge: Calibration anchors, scoring rubric, grade boundaries\nTools: Log analysis, pattern matching\nModel Tier: Reasoning-heavy (Opus-class)"
evidence_note: "Draft. Cites design sources only: the COE spec and agent definitions. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the five agents, their knowledge, tools, and model tiers, and the seven routing rules. This atom's own suggestions, untested: the reasons given for each tier, the class-size trigger, the cost ratios, the parallel run order, and the reading of tier choice as a trust delegation.

Design a five-agent ensemble for instructor-side assessment grading where each agent has a distinct specialization, a model tier matched to the cognitive demand of its task, and routing rules that prevent expensive models from doing cheap work and cheap models from doing expensive work. The COE spec defines the five assessment agents:

| Agent             | Specialty                                                | Model Tier             |
| ----------------- | -------------------------------------------------------- | ---------------------- |
| Rubric Scorer     | Score deliberation logs against rubric dimensions        | Reasoning-heavy (Opus) |
| Pattern Detector  | Identify structural features in student interaction logs | Balanced (Sonnet)      |
| Anomaly Flagger   | Statistical outlier detection across a cohort            | Speed-critical (Haiku) |
| Quality Assessor  | Classify depth vs surface engagement                     | Balanced (Sonnet)      |
| Summary Generator | Produce structured scoring reports per student           | Speed-critical (Haiku) |

The practitioner must justify each tier assignment by answering: what is the cognitive demand of this task, and what happens if the tier is wrong in either direction? Assigning Opus to a speed-critical task wastes budget and slows throughput without improving quality. Assigning Haiku to a reasoning-heavy task produces unreliable scores that require more human review, cancelling the cost saving.

The ensemble design covers two parts of the COE spec: the assessment agents (five specializations with distinct knowledge bases) and the model tier given for each. Both concepts work together: the agent specialization determines the cognitive demand, and the cognitive demand determines the tier.

## When it fires

Three trigger conditions:

1. An instructor designs AI-assisted grading for a course with more than 50 students and needs to decide which model to assign to each assessment task. The default instinct is "use the best model for everything" — the practitioner intervenes by showing that model tier is a design decision, not a quality slider.
2. A course administrator reviews the cost projections for AI-assisted assessment and finds the budget unworkable. The practitioner diagnoses that the ensemble assigns high-tier models to tasks that do not require reasoning depth — anomaly flagging and report generation are running on Opus when Haiku would produce equivalent results at a fraction of the cost.
3. An assessment pipeline produces inconsistent rubric scores. The practitioner diagnoses that the Rubric Scorer is running on a speed-critical tier (Haiku) when the task requires deliberation over calibration anchors, contradictory evidence, and rubric-boundary judgment — reasoning-heavy work that a smaller model handles unreliably.

## What it serves

CO § Step 2 Layer 1 (Intent) defines the five assessment agents with explicit model tier assignments: reasoning-heavy (Opus-class), balanced (Sonnet-class), and speed-critical (Haiku-class). The spec gives the labels but not the reasoning behind them. This atom reads them as follows: reasoning-heavy for tasks requiring deliberation, calibration, and nuanced judgment; balanced for tasks requiring structural analysis without deep reasoning; and speed-critical for tasks requiring throughput over depth. On that reading, the Rubric Scorer is Opus because scoring a log against rubric dimensions requires holding calibration anchors, grade boundaries, and the specific rubric in working memory while reasoning about whether a student's logged decisions meet each criterion — this is the same cognitive shape as a complex reasoning problem. The Anomaly Flagger is Haiku because its work ("Statistical, not qualitative" in the routing table) is comparison against population baselines — fast and parallelizable, not deliberation-intensive.

CO § Step 2 Layer 1 (Intent) also defines seven routing rules that map task types to agents. The routing rules prevent misallocation: "rubric scoring" routes to Rubric Scorer (Opus), not to Summary Generator (Haiku). "Outlier identification" routes to Anomaly Flagger (Haiku), not to Quality Assessor (Sonnet). The routing rules encode the cognitive-demand classification: each task type carries an implicit demand level, and the routing ensures that demand level matches the agent's tier.

EATP § 02-trust-lineage-chain establishes that trust decisions must be traceable from a genesis authority through delegation records with explicit constraints, including dimension scope (which of the five constraint dimensions the delegation covers) and delegation depth (distance from the genesis authority). This atom treats model tier selection as a trust decision, which the EATP spec does not discuss: the instructor (genesis authority for this assessment) delegates scoring to an agent ensemble, and the tier assignment constrains how much reasoning autonomy each agent receives. A Rubric Scorer on Opus has high reasoning autonomy (deep deliberation, calibration-aware scoring) — it is a depth-0 delegate with broad scope over the scoring domain. An Anomaly Flagger on Haiku has low reasoning autonomy (statistical comparison against fixed baselines) — it is a depth-0 delegate with narrow scope over a single detection task. The tier assignment IS the delegation constraint: it bounds what each agent can do with the assessment data, and the routing rules are the delegation records that trace each task back to the instructor's authority.

The trust lineage framing also prevents a subtle error: treating model tier as a quality gradient rather than a constraint-scope decision. "Use a better model" is not a trust decision. "Grant this agent the reasoning autonomy to deliberate about boundary cases using calibration anchors" IS a trust decision — it defines the scope of what the agent is authorised to judge. The practitioner must design the ensemble as a set of delegation records with explicit constraints, not as a slider from "cheap" to "expensive."

## Evidence walkthrough

- **assessment-designer agent** (POSITIVE) — The agent specifies that AI-resilient assessments require "context-specific application" and "process documentation (showing the reasoning journey, not just the destination)." The assessment agent ensemble is the instructor-side mechanism that grades these properties. The Rubric Scorer must reason about context-specificity (did the student apply the framework to their specific case, or did they produce generic analysis?) — this requires holding calibration anchors that define what "context-specific" looks like in a particular discipline, making it reasoning-heavy. The Pattern Detector must identify process documentation quality (does the deliberation log show genuine decision points, or is it a flat sequence of prompts?) — this requires structural pattern recognition but not calibration-anchor deliberation, making it balanced. The agent also specifies "AI-resilience analysis" as a required output for every assessment design. The ensemble itself embodies AI resilience: by splitting assessment across five agents with different cognitive profiles, a model upgrade should be easier to absorb one agent at a time. If a future model makes summary generation trivially better, only the Summary Generator's tier needs revisiting.

- **rubric-builder agent** (POSITIVE) — The agent requires rubrics with "explicit criteria, performance levels, and descriptors" and demands "inter-rater reliability so two markers using the same rubric reach similar conclusions." The Rubric Scorer agent operationalizes this: it scores against the rubric's criteria and must maintain inter-rater consistency across 150 students. Inter-rater reliability demands that the scoring model holds the full rubric, all calibration anchors, and the current student's evidence in working memory simultaneously — a reasoning-heavy load that justifies the Opus tier. The expectation that a smaller model would score less consistently against a complex rubric is an assumption to test during calibration, not a finding.

- **pedagogical-reviewer agent** (POSITIVE) — The agent's rule "Never say 'this is fine.' Every assessment has room for improvement. Find it" and its classification of issues as "Critical (must fix), Major (should fix), or Minor (worth fixing)" directly parallels the Quality Assessor's task. The Quality Assessor must distinguish "depth vs surface engagement" — a judgment that requires evaluating whether a student's contributions are substantive or cosmetic. This is more nuanced than anomaly detection (which is statistical) but less deliberation-intensive than rubric scoring (which requires calibration). The balanced tier (Sonnet) matches: enough reasoning to classify engagement depth, without the overhead of full rubric deliberation.

- **COE spec § Assessment Agents** (POSITIVE) — The spec explicitly defines all five agents with their specialties, knowledge bases, tools, and model tiers. The Rubric Scorer carries "calibration anchors, scoring rubric, grade boundaries" as knowledge and uses "log analysis, pattern matching" as tools, assigned to "Reasoning-heavy (Opus-class)." The Pattern Detector carries "what genuine corrections, redirections, and decision points look like" and uses "temporal analysis, decision pattern analysis," assigned to "Balanced (Sonnet-class)." The Anomaly Flagger carries "population baselines, timing patterns, similarity thresholds" and uses "statistical analysis, cross-student comparison," assigned to "Speed-critical (Haiku-class)." The Quality Assessor carries "what substantive vs cosmetic contributions look like, calibration exemplars" and uses "depth analysis, contribution classification," assigned to "Balanced (Sonnet-class)." The Summary Generator carries "report format, evidence citation requirements" and uses "report generation, evidence extraction," assigned to "Speed-critical (Haiku-class)." The spec's routing table maps seven task types to the five agents with explicit rationales for each mapping — the ensemble design taught by this atom is the operationalization of this spec table into a practitioner's working vocabulary.

  The spec also places the ensemble within the instructor assessment workflow's four phases: Calibration (sample logs + rubric → calibration anchors), AI Scoring (all logs + calibration → preliminary scores), Review (flagged cases + sample → reviewed scores), and Moderation (all scores + distribution → final grades). The five agents map to Phase 2 (AI Scoring): the Rubric Scorer, Pattern Detector, Quality Assessor, and Anomaly Flagger score each log, and the Summary Generator assembles their outputs into the report the instructor reviews in Phase 3. The spec does not set a run order. Running the first four in parallel is this atom's suggestion.

## How to drill it

Give the practitioner a scenario: a 150-student undergraduate course with a deliberation-log-based assessment. The practitioner must:

1. **Define 5 agent specializations** — for each agent, specify the name, specialty, knowledge base (what it carries), tools it uses, and what it explicitly does NOT do (boundary with other agents).
2. **Assign model tiers with justification** — for each agent, name the tier (reasoning-heavy / balanced / speed-critical), state the cognitive demand that justifies it, and explain what goes wrong if the tier is one level too high or one level too low.
3. **Write routing rules** — for at least 5 assessment task types, specify which agent handles the task and why.
4. **Identify routing edge cases** — name at least 2 task types that could plausibly route to two different agents, and specify the tiebreaker rule.
5. **Calculate cost implications** — given illustrative per-token cost ratios (for example, Opus at 15x Haiku and Sonnet at 3x Haiku; check current prices), estimate the cost distribution across the ensemble for 150 students and show how the ensemble design controls costs relative to an "all Opus" baseline.

Score: 2 points for agent specializations with clear boundaries, 3 points for tier justifications that name the cognitive demand and the failure mode in both directions, 2 points for routing rules that prevent tier misallocation, 2 points for edge cases with tiebreaker rules, 2 points for cost calculation that demonstrates ensemble advantage over uniform tier. Minus 2 for any agent assigned to a tier without a cognitive-demand justification.

## Common failure mode

The practitioner assigns all five agents to Opus "because accuracy matters most." This misses the point of the ensemble: the value of model tier differentiation is that it matches cognitive resources to cognitive demand. Anomaly flagging does not become more accurate on Opus — statistical outlier detection against population baselines is a bounded computation that should not need a larger model. Summary generation does not become more valuable on Opus — the report format is fixed and the evidence has already been extracted by upstream agents. Assigning Opus to speed-critical tasks raises cost and may slow throughput, with little expected gain on tasks that do not require deep reasoning. The fix is to justify each tier from the task's cognitive demand, not from a blanket "higher is better" assumption.

A second failure mode: the practitioner designs the agents but writes no routing rules, assuming "the system will figure out which agent handles which task." Without explicit routing, ambiguous tasks (e.g., "is this student's engagement pattern unusual?") may route to the Quality Assessor (Sonnet, which evaluates depth) instead of the Anomaly Flagger (Haiku, which detects statistical outliers). The routing rule is the mechanism that enforces the tier design — without it, the tier assignments are aspirational.

## Related atoms

- SC-A-013 (agent specialization routing) — the artifact-layer skill for defining routing rules between specialized agents; this atom applies it to the COE assessment context
- SC-P-035 (Spectrum Level 1 — full-constraint assessment) — the constraints these assessment agents grade against; Level 1 assessments are the primary consumer of the 5-agent ensemble
- SC-P-041 (instructor assessment workflow) — the 4-phase workflow (calibration → AI scoring → review → moderation) within which these agents operate
- SC-A-010 (token budget baked vs external) — model tier selection is a form of token budget design; Opus costs more tokens per task but produces fewer tasks requiring human review
- SC-B-017 (verification gradient zone assignment) — each agent operates in a different verification zone; the Rubric Scorer requires human-review verification, while the Summary Generator operates in a low-verification zone
- SC-A-008 (rule classification critical vs advisory) — the ensemble's routing rules function as critical rules (hard enforcement: rubric scoring MUST go to Opus) vs advisory rules (soft enforcement: ambiguous tasks MAY route to either of two agents)
