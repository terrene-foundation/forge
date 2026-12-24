---
drill_id: DR-SC-P-031-FULL
source_atom: SC-P-031
difficulty: intermediate
time_box_minutes: 30
modality: case
application: [COR]
---

# Frame Venue Strategy as Constraint Envelope for Argument Scope

## Setup

Dr. Ravi Chandrasekaran has completed a research contribution on **institutional knowledge persistence in autonomous AI agent organizations** — specifically, how organizations that rely on AI agents for operational execution can prevent knowledge loss when agent configurations are updated, retrained, or replaced. The contribution is both theoretical (a formal model of knowledge depreciation under agent replacement) and empirical (survey data from 85 organizations using AI agents in production, collected over 18 months).

**Paper synopsis:**

The paper argues that traditional organizational learning theory (March 1991, Levitt & March 1988) assumes knowledge is stored in human memory and organizational routines. When agents are AI systems, knowledge storage shifts to model weights, configuration files, and institutional artifacts (rules, skills, context documents). Replacement of an AI agent — through retraining, version upgrade, or provider switch — risks knowledge loss analogous to employee turnover, but with different dynamics: the loss is sudden (not gradual), recoverable (if artifacts are preserved), and invisible (the new agent appears functional but has lost institutional context). The formal model derives an optimal "knowledge checkpoint" frequency as a function of agent replacement rate and artifact coverage. The empirical section validates the model's predictions against survey data.

**Candidate venues** (simplified for this drill from the author guidelines of 2026; before a real submission, read the current guidelines):

| Venue                                  | Discipline                       | Methodology expectations                                                                                                                            | Scope expectations                                                                           | Format constraints                                                                                                                          | Audience                                                                                |
| -------------------------------------- | -------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------- |
| **Management Science**                 | Operations research / management | Formal model or empirical study; a model with empirical validation fits well; proofs in appendix                                                    | Single focused contribution                                                                  | No page limit at first submission; an invited revision has at most 47 double-spaced pages; online appendix allowed                          | Quantitative management scholars; comfortable with formal models and econometrics       |
| **Organization Science**               | Organizational theory            | Theory-building papers welcome; formal models acceptable but not required; qualitative or mixed methods common                                      | Broader theoretical contribution expected; "so what" for organizational theory must be clear | Abstract ≤250 words; no fixed page limit, but the editors can reject a paper that is too long for its contribution                          | Organizational theorists; some quantitative, many qualitative; theory-forward           |
| **AAAI (Conference)**                  | Artificial intelligence          | Technical contribution (algorithm, architecture, formal system); evaluation on benchmarks preferred over survey data                                | Narrow technical contribution                                                                | 7 pages of content plus references; strict LaTeX template; supplementary material allowed; no parallel submission to another archival venue | CS/AI researchers; expect technical novelty; limited patience for management motivation |
| **Academy of Management Review (AMR)** | Management theory                | Theory only; NO empirical tests; formal theory is accepted if the aim is management theory, and its propositions must be stated in natural language | Must extend, reframe or challenge existing management theory                                 | No fixed page limit; length must fit the contribution; extensive engagement with prior theory                                               | Management theorists, most of them not modelers                                         |

## Task

1. **Map each venue's constraint envelope**: For each of the four venues, list the constraints across five dimensions — methodology, scope, format, audience register, and citation expectations. Use a structured table.

2. **Identify ADD/REMOVE for each venue**: For each venue, specify what the paper must ADD (content not currently in the paper) and what it must REMOVE or deemphasize (content currently in the paper that does not fit). Be specific — name sections, arguments, and evidence types.

3. **Assess argument survival**: For each venue, answer: does the core argument (knowledge depreciation model + checkpoint frequency result) survive the additions and removals? If a venue requires removing a load-bearing element, explain what breaks.

4. **Identify the argument-breaking venue**: At least one venue's constraint envelope should break the argument. Identify which venue and explain why this is a valuable finding (not a failure).

5. **Recommend a venue sequence**: Based on your analysis, recommend an ordering of 2-3 venues for sequential submission (not simultaneous). Explain what each venue in the sequence contributes to the research program.

## Model Answer

**1. Constraint envelopes:**

| Dimension                 | Management Science                                                                                            | Organization Science                                                                                                                                   | AAAI                                                                                                                        | AMR                                                                                                                  |
| ------------------------- | ------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| **Methodology**           | Formal model + empirical validation; proofs in appendix; econometric standards for survey analysis            | Theory-building primary; formal model acceptable as supporting device; mixed methods welcome                                                           | Technical system or formal contribution; benchmark evaluation preferred over survey data                                    | Theory only; no empirical tests; formal model allowed, propositions in natural language                              |
| **Scope**                 | Single, focused contribution with clear managerial implications; one model, one empirical test                | Broader theoretical reframing; must speak to an active debate in organizational theory (e.g., organizational learning, routines, knowledge management) | Narrow technical contribution; one algorithm or formal result; "so what" must be stated in CS terms                         | One theoretical contribution that extends, reframes or challenges management theory                                  |
| **Format**                | 47 double-spaced pages at revision; proofs and extra tests in appendix                                        | Abstract ≤250 words; long theory section; length must fit the contribution                                                                             | 7 pages plus references; LaTeX template; proofs in supplementary material                                                   | No empirical tables; long conceptual development; length must fit the contribution                                   |
| **Audience register**     | Formal, quantitative, direct; domain vocabulary from operations research and management economics             | Theory-forward; engage with organizational theory constructs (routines, sensemaking, absorptive capacity); accessible to qualitative researchers       | Technical CS vocabulary; AI/ML terminology; no management motivation in introduction; related work framed as technical gaps | Conceptual prose; extensive engagement with prior theoretical arguments; every formal result also explained in words |
| **Citation expectations** | Financial/management economics canon (March, Simon, Jensen & Meckling); recent empirical AI governance papers | Organizational theory canon (Levitt & March, Nelson & Winter, Argote, Nonaka); must demonstrate awareness of ongoing OT debates                        | AI/ML citation norms (recent conference papers, arXiv preprints); limited tolerance for management citations                | Deep engagement with AMR/ASQ prior theory-building papers; management philosophy; cite debates, not just findings    |

**2. ADD/REMOVE analysis:**

**Management Science:**

- ADD: Managerial implications section; robustness checks on survey analysis (alternative specifications, endogeneity concerns); proofs moved to appendix if currently inline
- REMOVE: Nothing load-bearing — both the formal model and empirical validation are expected; deemphasize broad organizational theory framing in favor of focused contribution statement
- Net: Paper fits naturally. Minor restructuring.

**Organization Science:**

- ADD: Extended theory section engaging with organizational learning debate (Argote 2013, March 1991 exploration-exploitation); reframe "knowledge checkpoint" in terms of organizational routines (Nelson & Winter 1982); discuss implications for knowledge management theory (Nonaka & Takeuchi 1995)
- REMOVE: Deemphasize formal proofs — model can remain but proofs should be in appendix and the main text should present results verbally; reduce econometric detail in empirical section
- Net: Paper survives but changes character — the formal model becomes a supporting device for a theory-building argument rather than the primary contribution. The checkpoint-frequency result survives but is presented as a theoretical proposition rather than a derived optimum.

**AAAI:**

- ADD: Technical evaluation against baselines (what alternative knowledge-preservation methods exist? how does the checkpoint approach compare to continual learning, retrieval-augmented generation, or experience replay?); algorithmic specification of the checkpoint mechanism; related work section framed as a technical gap in AI agent architectures
- REMOVE: All management motivation (the introduction must frame the problem as an AI systems problem, not an organizational problem); survey data must be replaced or supplemented with benchmark evaluation; organizational theory citations
- Net: **The argument breaks.** The knowledge depreciation model can be presented as a formal system, but the organizational survey data — which validates the model against real organizations — must be removed in favor of synthetic benchmarks. The 7-page limit forces cutting the formal model to its core result. The research QUESTION survives (how to preserve knowledge across agent replacements) but the research ANSWER changes (from "optimal checkpoint frequency derived from organizational parameters" to "a checkpoint algorithm evaluated on technical benchmarks"). A new answer with new evidence is a different paper.

**AMR:**

- ADD: Extended conceptual development of "AI agent as organizational member"; deep engagement with prior AMR/ASQ theory on organizational learning, knowledge, and routines; each model result as a proposition in natural language
- REMOVE: The entire empirical section (85-organization survey) and all econometric results; move most of the mathematics out of the main text
- Net: The argument survives in part. AMR accepts formal theory, so the depreciation model and the checkpoint-frequency result can stay, stated in words. But the paper can no longer say that data support its predictions. Eighteen months of survey work do not appear, and the claim shrinks from "derived and tested" to "derived".

**3. Argument survival summary:**

| Venue                | Survives?                                         | What changes                                                                                                                     |
| -------------------- | ------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| Management Science   | Yes — fully                                       | Minor restructuring; focused contribution framing                                                                                |
| Organization Science | Yes — reframed                                    | Model becomes supporting device; theory-building becomes primary                                                                 |
| AMR                  | Partially — the model survives, the test does not | Survey removed; propositions in natural language; the predictions stay untested                                                  |
| AAAI                 | No — breaks                                       | Survey and organizational parameters removed; the answer becomes an algorithm with benchmark results, which is a different paper |

**4. Argument-breaking venue:**

AAAI breaks the argument. The core result is a checkpoint frequency that depends on organizational quantities: how often agents are replaced, and how much of the knowledge is stored in artifacts. The evidence is a survey of organizations. AAAI's envelope pushes both out and asks for an algorithm and a benchmark that the paper does not have. This is valuable because it clarifies what the paper IS: a claim about organizations, not about AI systems. This finding should inform how the paper is pitched at OTHER venues: the introduction should lead with the organizational problem and the model's result, not with agent technology.

AMR is the tempting wrong answer. "Theory only" sounds as if the formal model must go, but AMR publishes formal theory. What must go is the survey. A learner who names AMR gets the points only if the reason is the lost test ("our claim is that the prediction holds in real organizations"), not "AMR forbids models".

**5. Recommended venue sequence:**

1. **Management Science (first)**: The paper's natural home. Both the formal model and empirical validation are expected. Publish the full contribution here. The checkpoint-frequency result gets its strongest presentation with proofs and survey validation together.

2. **Organization Science (second, after MS publication)**: Write a companion paper that uses the MS-published model as a foundation and builds out the organizational theory implications. The OrgSci paper would be theory-forward, engaging with the organizational learning debate and using the formal results as established findings to build from. This is not the same paper reformatted — it is a second paper, and it must cite the first one and say what is new. AMR is the alternative for this second step if the companion paper needs no data.

3. **AAAI (only later, and only as a new paper)**: If the checkpoint mechanism can be specified as a standalone algorithm with benchmark evaluation, a short AAAI paper can present it. It needs its own technical contribution. The same result must never be under review at two places at once: journals and AAAI both forbid this.

## Scoring

| Criterion                                                                                                                                                                     | Points |
| ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Constraint envelopes are specific and accurate across all five dimensions for all four venues (not generic "formal" vs "informal")                                            | 2      |
| ADD/REMOVE analysis names specific content (sections, evidence types, citation changes) rather than vague "restructure"                                                       | 2      |
| Identifies a venue that breaks the argument, with a reason that fits the venue's real constraints, AND explains WHY the breakage reveals something about the paper's identity | 2      |
| Argument survival assessment distinguishes full survival, reframed survival, and breakage (not binary yes/no)                                                                 | 1      |
| Venue sequence is justified by what each venue contributes to the research program (not by prestige ranking)                                                                  | 2      |
| Analysis treats venue-breaks-argument as a valuable finding, not a failure                                                                                                    | 1      |
| **Total**                                                                                                                                                                     | **10** |

## Extensions

- **Variant A (parameter change):** Replace AAAI with **Nature Human Behaviour** (interdisciplinary, high-impact, requires accessibility to non-specialist scientists, strong empirical expectations, a short main text with a separate methods section). How does the constraint envelope change? Does the argument survive the extreme compression?
- **Variant B (cross-domain application):** A software engineering team has built an open-source framework and wants to publish about its design principles. Apply venue-as-constraint-envelope to choose between ICSE (software engineering), OOPSLA (programming languages), and a practitioner venue like IEEE Software. The "argument" is the framework's design rationale. Which venue breaks it?
