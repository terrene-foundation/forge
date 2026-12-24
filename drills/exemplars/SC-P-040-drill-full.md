---
drill_id: DR-SC-P-040-FULL
source_atom: SC-P-040
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Design an Assessment Agent Ensemble with Model Tier Selection

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Lim teaches PHIL2060 Ethics in Technology (undergraduate, 150 students, Semester 1) at a university piloting AI-assisted assessment. The course's major assignment (worth 45%) is a deliberation-log-based assessment: each student is placed in an industry sector relevant to their minor (finance, healthcare, media, public policy) and interacts with an AI tutor over a 4-hour supervised session to work through an ethical dilemma specific to that sector. The AI tutor is configured per SC-P-035 (Spectrum Level 1 — full constraint). The deliverable is the deliberation log itself, plus a 1000-word reflective synthesis.

The dilemmas are invented examples of common problem types: a fintech company deploying credit scoring AI in underserved communities, a hospital using predictive algorithms for triage prioritisation, a media platform's content moderation AI trained on culturally biased data, and a government agency using facial recognition in public spaces. Each sector group has ~38 students.

Professor Lim's grading concern: "I have 150 deliberation logs to grade, each 3000-5000 words of student-AI interaction. I cannot read all of them end-to-end. I need AI-assisted grading, but I do not trust a single model to do everything — scoring a student's ethical reasoning against my rubric is a fundamentally different task from flagging whether two students in the same sector group had suspiciously similar interaction patterns. I want different tools for different jobs, and I want to control which jobs get the expensive model."

The practitioner must design the 5-agent assessment ensemble, assign model tiers, write routing rules, identify edge cases, and calculate costs.

## Task

1. **Define 5 agent specializations.** For each agent: name, specialty, knowledge base, tools, and what it explicitly does NOT do (boundary with adjacent agents).

2. **Assign model tiers with justification.** For each agent: tier (reasoning-heavy / balanced / speed-critical), the cognitive demand that justifies it, and the failure mode if the tier is wrong in each direction.

3. **Write routing rules.** For at least 5 assessment task types, specify which agent handles the task and why.

4. **Identify routing edge cases.** Name at least 2 ambiguous task types and write tiebreaker rules.

5. **Calculate cost implications.** Estimate cost distribution for 150 students; compare to an all-Opus baseline.

## Model Answer

**1. Agent Specializations**

| Agent             | Specialty                                                           | Knowledge Base                                                                                                           | Tools                                                         | Does NOT Do                                                                                     |
| ----------------- | ------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| Rubric Scorer     | Score each deliberation log against the 6 rubric dimensions         | Full rubric with calibration anchors (3 exemplar logs per dimension scored by Prof Lim), grade boundaries, sector keys   | Log analysis, rubric-dimension extraction                     | Does not detect anomalies, does not generate reports, does not classify engagement depth        |
| Pattern Detector  | Identify structural features: decision points, redirections, pivots | Taxonomy of interaction patterns (genuine correction, surface agreement, topic drift, ethical pivot, circular argument)  | Temporal sequence analysis, decision-point annotation         | Does not score against rubric, does not compare across students, does not produce final reports |
| Anomaly Flagger   | Flag statistical outliers for human review                          | Cohort baselines per sector (mean interaction length, redirection frequency, timing distribution), similarity thresholds | Cross-student comparison, timing analysis, similarity scoring | Does not evaluate quality or depth, does not score rubric dimensions, does not generate reports |
| Quality Assessor  | Classify depth vs surface engagement across the deliberation log    | Calibration exemplars of substantive vs cosmetic contributions, sector-specific depth indicators                         | Engagement depth classification, contribution tagging         | Does not score against rubric, does not detect anomalies, does not produce summary reports      |
| Summary Generator | Produce structured scoring report per student for Prof Lim's review | Report template, evidence citation format, grade scale                                                                   | Report assembly, evidence extraction, formatting              | Does not score, does not detect patterns, does not flag anomalies, does not assess depth        |

**Agent boundary rationale:** Each agent has a non-overlapping knowledge base. The Rubric Scorer carries calibration anchors (Prof Lim's pre-scored exemplars); the Pattern Detector carries the interaction taxonomy; the Anomaly Flagger carries population baselines; the Quality Assessor carries depth exemplars; the Summary Generator carries the report template. No two agents share the same calibration data, which prevents conflicting judgments about the same student from different knowledge bases.

**Sector-sensitivity note:** The four sector groups (finance, healthcare, media, public policy) produce different dilemma structures. The Rubric Scorer's calibration anchors include sector keys so that a finance student's utilitarian cost-benefit reasoning is scored against finance-sector anchors, not healthcare-sector anchors where the same reasoning pattern might indicate insufficient attention to patient autonomy. The Pattern Detector's taxonomy is sector-neutral (decision points, redirections, pivots are structural features regardless of sector). The Anomaly Flagger's baselines are sector-specific (healthcare logs tend to be longer because clinical ethics requires more case detail). This sector-awareness design prevents cross-sector scoring bias without requiring four separate ensembles.

**2. Model Tier Assignments**

| Agent             | Tier                   | Cognitive Demand Justification                                                                                                                                                                                                                                                                                                                                                                                                                                             | Failure if One Tier Too High                                                                                                                                                                                   | Failure if One Tier Too Low                                                                                                                                                                            |
| ----------------- | ---------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| Rubric Scorer     | Reasoning-heavy (Opus) | Must hold 6 rubric dimensions, 18 calibration anchors (3 per dimension), grade boundaries, and the student's 3000-5000 word log simultaneously while deliberating about boundary cases. Ethical reasoning is nuanced — a student who reaches the "wrong" conclusion through rigorous reasoning may score higher than one who reaches the "right" conclusion through superficial agreement.                                                                                 | Tier too high: N/A (already highest).                                                                                                                                                                          | Balanced (Sonnet) cannot reliably hold 18 calibration anchors while scoring boundary cases; produces higher scoring variance and more false-boundary classifications, requiring more human review.     |
| Pattern Detector  | Balanced (Sonnet)      | Must identify structural patterns (genuine pivot vs topic drift, real correction vs surface agreement) across a long interaction log. Requires reading comprehension and structural classification, but does not require the calibration-anchor deliberation that scoring demands.                                                                                                                                                                                         | Opus would process each log more slowly with no meaningful improvement in pattern identification; structural features are well-defined categories, not judgment calls.                                         | Haiku misclassifies subtle patterns: a student who genuinely redirected the AI's reasoning gets tagged as "topic drift" because Haiku cannot distinguish a deliberate pivot from an unfocused tangent. |
| Anomaly Flagger   | Speed-critical (Haiku) | Compares each student's interaction metrics (word count, redirection frequency, response latency, n-gram overlap with peers) against cohort baselines. This is numerical comparison — thresholds are pre-set, the computation is bounded, and the output is binary (flag / no flag).                                                                                                                                                                                       | Sonnet or Opus adds latency and cost with no accuracy gain; statistical outlier detection is ceiling-limited by the quality of the baselines, not the model's reasoning depth.                                 | N/A (already lowest). If Haiku cannot handle the comparison, the baselines or thresholds are misconfigured — that is a data problem, not a model-tier problem.                                         |
| Quality Assessor  | Balanced (Sonnet)      | Must distinguish substantive contributions (student introduces a new ethical framework, challenges the AI's unstated assumption, connects the dilemma to a specific workplace experience) from cosmetic contributions (student rephrases the AI's output, agrees without adding reasoning, asks generic follow-up questions). This requires reading comprehension and judgment about engagement depth, but against a smaller set of exemplars than the Rubric Scorer uses. | Opus would apply unnecessary deliberation to a classification task with a bounded number of categories; depth vs surface is a two-class problem, not a spectrum that requires calibration-anchor reasoning.    | Haiku conflates "long response" with "deep engagement" because it cannot reliably parse the semantic difference between substantive and cosmetic contributions in a philosophy context.                |
| Summary Generator | Speed-critical (Haiku) | Assembles a structured report from upstream agents' outputs: the Rubric Scorer's dimension scores, the Pattern Detector's structural annotations, the Anomaly Flagger's flags, and the Quality Assessor's depth classification. The report template is fixed. The task is assembly and formatting — no original judgment.                                                                                                                                                  | Sonnet or Opus would produce marginally better prose in the report narrative, but Prof Lim reads the scores and evidence citations, not the prose quality. Cost increase with no grading-relevant improvement. | N/A (already lowest). If the report is malformed, the template needs fixing, not the model tier.                                                                                                       |

**3. Routing Rules**

| Task Type                                          | Routes To         | Rationale                                                                                                  |
| -------------------------------------------------- | ----------------- | ---------------------------------------------------------------------------------------------------------- |
| Score a student's log against rubric dimension X   | Rubric Scorer     | Requires calibration anchors and boundary-case deliberation — reasoning-heavy                              |
| Identify decision points and redirections in log   | Pattern Detector  | Structural feature identification — balanced; does not require rubric knowledge                            |
| Compare student's interaction metrics to cohort    | Anomaly Flagger   | Statistical comparison against baselines — speed-critical; bounded computation                             |
| Classify a student's contributions as deep/surface | Quality Assessor  | Engagement depth judgment — balanced; requires exemplar comparison but not full rubric deliberation        |
| Produce final scoring report for instructor        | Summary Generator | Assembly and formatting from upstream outputs — speed-critical; no original judgment                       |
| Flag suspiciously similar logs within sector group | Anomaly Flagger   | Cross-student similarity is a statistical metric (n-gram overlap, structural isomorphism) — speed-critical |
| Evaluate whether student challenged AI assumptions | Pattern Detector  | Identifying "challenge" events in the interaction structure — balanced pattern recognition                 |

**4. Routing Edge Cases**

**Edge case 1: "Did the student engage deeply with the ethical dilemma?"**

This could route to either the Quality Assessor (depth vs surface classification) or the Rubric Scorer (if "ethical engagement" is a rubric dimension). **Tiebreaker:** if the question maps to a specific rubric dimension with calibration anchors, route to Rubric Scorer. If the question is a holistic engagement check without rubric-specific criteria, route to Quality Assessor. The discriminator is whether calibration anchors exist for the judgment. Rubric-anchored judgments always go to Opus; unanchored holistic judgments go to Sonnet.

**Edge case 2: "Is this student's unusually short log a sign of disengagement or efficient reasoning?"**

This could route to either the Anomaly Flagger (short log = statistical outlier) or the Quality Assessor (short log might still be deep). **Tiebreaker:** route to Anomaly Flagger first. If flagged as an outlier, then route to Quality Assessor for depth classification on the flagged log. Sequential routing: Haiku screens cheaply, Sonnet evaluates only the flagged cases. This prevents Sonnet from evaluating all 150 logs for length-related depth when only ~10 will be statistical outliers.

**Edge case 3 (bonus): "Does this student's log show signs of prompt-sharing with a classmate?"**

This could route to either the Anomaly Flagger (n-gram similarity detection across student pairs) or the Pattern Detector (identifying shared prompt structure). **Tiebreaker:** route to Anomaly Flagger for the initial similarity score (n-gram overlap is a statistical metric — Haiku). If the similarity score exceeds the threshold, route the flagged pair to the Pattern Detector (Sonnet) for structural analysis: are the shared patterns at the prompt level (same questions asked in similar order — evidence of prompt-sharing) or at the response level (similar AI outputs because the AI was configured identically for both students — expected and not an integrity issue)? The Pattern Detector's structural classification distinguishes the two cases; the Anomaly Flagger's similarity score cannot.

**General tiebreaker principle:** When a task could route to two agents at different tiers, route to the lower-tier agent first for screening, then escalate to the higher-tier agent only for flagged cases. This is the cost-efficient routing pattern: Haiku screens the full cohort, Sonnet evaluates the flagged subset, Opus scores the final set. The ensemble acts as a funnel, not a parallel broadcast.

**5. Cost Implications (150 Students)**

The method matters here, not the prices. Prices change often. Look up the current ones first ([Claude price page](https://platform.claude.com/docs/en/about-claude/pricing)) and put them into the same calculation.

**Step 1 — assumptions.** An average deliberation log has 4000 words, about 5,300 input tokens. (Newer models count more tokens for the same text, so measure one real log.) Each agent reads each log once. This example counts input only. Output tokens and retries come on top.

**Step 2 — example prices.** Checked on 24 December 2026, per million input tokens: Haiku 5.5 $0.10, Sonnet 5.6 $2.00, Opus 5.6 $4.00. With Haiku as 1x, Sonnet is 20x and Opus is 40x.

**Step 3 — cost per student.**

| Agent              | Tier   | Cost Multiplier | Runs per Student | Relative Cost per Student |
| ------------------ | ------ | --------------- | ---------------- | ------------------------- |
| Rubric Scorer      | Opus   | 40x             | 1                | 40                        |
| Pattern Detector   | Sonnet | 20x             | 1                | 20                        |
| Anomaly Flagger    | Haiku  | 1x              | 1                | 1                         |
| Quality Assessor   | Sonnet | 20x             | 1                | 20                        |
| Summary Generator  | Haiku  | 1x              | 1                | 1                         |
| **Ensemble total** |        |                 |                  | **82 Haiku-units**        |

One Haiku-unit is 5,300 tokens × $0.10 / 1,000,000 = $0.00053.

**Step 4 — compare for 150 students.**

| Design   | Units per student | Units for 150 students | Input cost |
| -------- | ----------------- | ---------------------- | ---------- |
| All-Opus | 5 × 40 = 200      | 30,000                 | $15.90     |
| Ensemble | 82                | 12,300                 | $6.52      |
| Saving   | 118 (59%)         | 17,700                 | $9.38      |

**Where the money goes:** the Rubric Scorer is 49% of the ensemble cost (40/82), and the two Sonnet agents are another 49%. Rubric scoring is the only task that genuinely requires Opus-class reasoning. If budget pressure increases, the Rubric Scorer is the last agent to downgrade.

**Compare with human time:** if you downgrade the Rubric Scorer to Sonnet, you save 20 units per student. That is about $1.59 for 150 students. Suppose that 20% of the scores then need a human re-score: 30 students × 15 minutes = 7.5 hours of instructor time. Even one extra re-score costs more than the whole saving.

**At a larger scale:** 20 courses of this size cost about $130 (ensemble) or $318 (all-Opus) per semester for input. These amounts are small. For this workload, instructor time is the larger cost, and the ensemble is useful mainly because each task gets a suitable model.

**Throughput considerations:** The four upstream agents (Rubric Scorer, Pattern Detector, Anomaly Flagger, Quality Assessor) run in parallel on each student's log. The Anomaly Flagger (Haiku) completes first — it processes 150 logs while the Rubric Scorer (Opus) is still on log ~40. The Summary Generator can begin assembling partial reports as soon as all four agents have completed for a given student, meaning the overall pipeline latency is dominated by the Rubric Scorer. If the Rubric Scorer were downgraded to Haiku for "speed," all five agents would complete at roughly the same time, but the scoring quality would degrade — the latency saving is illusory because the pipeline already parallelises around the bottleneck.

## Scoring

| Criterion                                                                                                  | Points  |
| ---------------------------------------------------------------------------------------------------------- | ------- |
| 5 agents with distinct, non-overlapping knowledge bases and explicit boundary statements                   | 2       |
| Tier justifications name cognitive demand AND failure mode in both directions for all 5 agents             | 2       |
| Routing rules for at least 5 task types; each rule explains why the task's demand matches the agent's tier | 2       |
| At least 2 edge cases with explicit tiebreaker rules                                                       | 2       |
| Cost calculation compares ensemble to all-Opus baseline with per-agent breakdown                           | 2       |
| Penalty: any agent assigned a tier without cognitive-demand justification                                  | -2 each |
| **Total (before penalties)**                                                                               | **10**  |

## Extensions

- **Variant A (calibration drift).** After three semesters, the Rubric Scorer's calibration anchors are stale — student interaction patterns have shifted as AI tutors improve. Redesign the ensemble's Layer 5 (Learning) to detect calibration drift. Which agent should monitor scoring consistency across semesters? What observation targets would signal that the anchors need updating? What is the confidence threshold before recalibration is triggered? The practitioner must specify the observation mechanism and the human approval gate.

- **Variant B (scale to 500 students across 4 sections).** Professor Lim's course expands. Each section has a different teaching assistant who provides 5 calibration anchors per rubric dimension (not Prof Lim's originals). The Rubric Scorer now operates with 20 calibration anchors per dimension instead of 3. Does the model tier assignment change? Does the routing change? The practitioner must evaluate whether Opus can still hold 120 calibration anchors (20 x 6 dimensions) reliably, or whether the calibration strategy must change (e.g., cluster anchors into archetypes, reduce to representative anchors per section).

- **Variant C (adding a sixth agent — Ethical Framework Detector).** A colleague suggests adding an agent that identifies which ethical framework each student applied (utilitarian, deontological, virtue ethics, care ethics) and flags students who did not engage with multiple frameworks. Should this agent exist as a separate specialization, or should its task be absorbed into an existing agent? If separate, what model tier? The practitioner must argue for or against the sixth agent using the ensemble design principles (distinct knowledge base, non-overlapping task, cognitive demand justifying tier, routing rules that integrate with the existing five).
