---
drill_id: DR-SC-P-038-FULL
source_atom: SC-P-038
difficulty: advanced
time_box_minutes: 45
modality: drill
application: [COE]
---

# Design a Meta-Assessment for Knowledge Transfer (COE Spectrum Level 4)

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Dr. Anya Petrov teaches **EDUC 605: Designing AI-Enhanced Assessment**, a graduate course for students pursuing Master's degrees in Educational Technology. The course has 16 students. Each student has already passed Level 3 assessments: they designed complete CO applications for their own domains and demonstrated full-freedom constraint design.

Dr. Petrov wants the final assessment to be Level 4 (Meta): each student designs a complete COE Level 1 assessment setup for a colleague's course. The colleague is another instructor in the university who has agreed to participate. The student does not teach in the colleague's discipline.

**Course context:**

- **Duration**: 15-week semester, Level 4 assessment is weeks 11-15
- **Students**: 16 graduate students in educational technology, each paired with a colleague teaching an undergraduate course
- **Colleague pool**: 16 volunteer instructors from across the university (chemistry, political science, nursing, accounting, music theory, computer science, sociology, art history, economics, kinesiology, philosophy, environmental science, civil engineering, communications, psychology, linguistics)
- **Constraint**: The colleague will attempt to use the student's setup in a real class section (15-40 students) during weeks 13-14. The student may not be present, may not answer questions, and may not modify the setup after handoff at end of week 12.
- **Infrastructure**: University-provisioned Claude API access (Sonnet-class), shared rubric-building tools, course LMS for deployment

**The assessment challenge**: The student designs a COE Level 1 setup (full constraint — the colleague's undergraduates operate within the student's constraints) for a discipline the student is not an expert in. The student must learn enough about the colleague's discipline to design constraints that work, but the assessment is on whether the colleague can USE the design — not on how much the student learned about chemistry or nursing.

**Dr. Petrov's question**: "I grade the student on whether their colleague succeeds. But the colleague's success depends partly on the colleague's own teaching skill. How do I isolate the student's design quality from the colleague's execution quality?"

## Task

1. **Design the handoff protocol.** What exactly does the student deliver to the colleague at end of week 12? List every artifact, with a one-sentence description of what each artifact must contain. The set must be self-contained: the colleague should need nothing beyond these artifacts and the university infrastructure.

2. **Design the blind-trial protocol.** How does the colleague use the student's setup in weeks 13-14? Define: what the colleague does, what data is collected, how the student is prevented from intervening, and what "success" means. Address Dr. Petrov's isolation problem: how do you separate design quality from colleague execution quality?

3. **Construct the assessment criteria.** Create 5-6 criteria with weightings summing to 100%. At least 60% of the weight must depend on the blind trial outcome (not the artifact quality). Include at least one criterion that evaluates the student's rubric — not just whether the colleague used it, but whether it produced reliable scores.

4. **Address the Principle 8 (Authentic Voice) risk.** The student designs a Level 1 setup — full constraint — for the colleague's undergraduates. How might the student's constraints prevent the undergraduates from demonstrating authentic intellectual engagement? Design one specific feature of the setup that preserves undergraduate authentic voice within the Level 1 constraints.

5. **Design the post-trial debrief.** After weeks 13-14, the colleague provides structured feedback. Design the debrief instrument: 5-7 specific questions the colleague answers, each targeting a different aspect of the student's design quality. At least one question must distinguish "the design was unclear" from "I chose not to follow the design."

## Model Answer

**1. Handoff artifacts (delivered end of week 12):**

| #   | Artifact                             | What It Must Contain                                                                                                                                                                                                                                                                                                                                                        |
| --- | ------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | **Agent Configuration Document**     | For each AI agent the undergraduates will interact with: name, specialty description, what knowledge it carries, what tools it has access to, what model tier it uses, and what routing rules determine when this agent responds vs. another. Written for an instructor who has never configured AI agents before.                                                          |
| 2   | **Knowledge Base Package**           | All domain-specific knowledge the agents will use: course materials, rubric criteria, disciplinary conventions, methodology guides. Organized in the progressive disclosure hierarchy (what loads at session start vs. what loads on demand). Includes a "how to update" guide for the colleague to add their own materials.                                                |
| 3   | **Guardrails Specification**         | Every rule classified as critical (hard enforcement) or advisory (soft enforcement). For each rule: what it prevents, why it matters for this discipline, and what the student sees when the rule fires. Includes the anti-amnesia injection template (what constraints are re-injected every N interactions).                                                              |
| 4   | **Workflow Map**                     | The student workflow (phases, entry/exit criteria, evidence requirements) as a visual diagram with a one-page narrative. Each phase specifies what the undergraduate does, what the AI does, and what evidence is captured. Includes the submission pipeline.                                                                                                               |
| 5   | **Assessment Rubric**                | Criteria, performance levels (4 levels minimum), behavioral descriptors, and weightings. Includes 2-3 calibration anchors: exemplar student work at different performance levels with annotations explaining the score. Written so the colleague can grade using the rubric without asking the student for clarification.                                                   |
| 6   | **Instructor Guide**                 | Step-by-step deployment instructions (how to activate the setup on the LMS, how to onboard undergraduates, how to monitor the system during the assessment, what to do if something breaks). Includes a troubleshooting section with the 5 most likely problems and their solutions. Includes a "design rationale" appendix explaining why non-obvious decisions were made. |
| 7   | **Learning Mechanism Specification** | What the system observes (usage patterns, error rates, rubric dimension difficulty), confidence thresholds for pattern formalization, and the review cadence. Written so the colleague can evaluate whether the learning mechanism is producing useful signals after the trial period.                                                                                      |

**2. Blind-trial protocol:**

**What the colleague does (weeks 13-14):**

- Week 13 Day 1: Colleague reads the Instructor Guide and deploys the setup on their LMS section. No student contact permitted from this point forward.
- Week 13 Days 2-5: Colleague's undergraduates complete the AI-enhanced assessment using the student's setup. The colleague monitors using the Instructor Guide's monitoring instructions.
- Week 14 Days 1-3: Colleague grades 20 undergraduate submissions (all of them, if the section has fewer) using the student's rubric. A second grader (a TA or another colleague) independently grades the same submissions using the same rubric.
- The trial mark does not count toward the undergraduates' course grade: they must not pay for an untested design.
- Week 14 Days 4-5: Colleague completes the post-trial debrief instrument.

**Data collected:**

| Data Point                    | Source                                             | What It Measures                                                                                                                                                                                                                                                                                  |
| ----------------------------- | -------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Deployment success            | Colleague log                                      | Could the colleague deploy the setup without student help? (binary + time spent)                                                                                                                                                                                                                  |
| Undergraduate completion rate | LMS analytics                                      | Did undergraduates complete the assessment? Dropouts may signal confusing constraints.                                                                                                                                                                                                            |
| Undergraduate feedback        | Anonymous 4-question survey                        | "Were the instructions clear?" / "Did the AI help you think, or just give you answers?" / "Would you prefer this format again?" / the decision-point question in Section 4                                                                                                                        |
| Inter-rater reliability (IRR) | Two independent graders using the student's rubric | Weighted Cohen's kappa on 20 submissions (weighted, because the levels have an order). Rule of thumb: kappa >= 0.6 = good, kappa < 0.4 = poor. With 5-8 submissions the number would be almost random. Even with 20 the uncertainty is about +/- 0.3, so Dr. Petrov also reads the disagreements. |
| Colleague debrief             | Structured instrument (see Task 5)                 | Qualitative assessment of design quality from the colleague's perspective.                                                                                                                                                                                                                        |

**Preventing student intervention:**

The student's LMS access to the colleague's section is revoked at handoff. Email between student and colleague is routed through Dr. Petrov's inbox; any question the colleague sends is logged as evidence that the design was unclear on that point. Dr. Petrov does NOT forward the question to the student — the question itself is assessment data. If a critical system failure occurs (API outage, LMS crash), Dr. Petrov intervenes as a neutral party using the Instructor Guide's troubleshooting section, not the student.

**Isolating design quality from colleague execution quality:**

Three mechanisms:

1. **The Instructor Guide is the contract.** If the colleague follows the Instructor Guide and the system fails, that is a design failure. If the colleague deviates from the Instructor Guide and the system fails, that is an execution failure. The post-trial debrief includes a question that surfaces this distinction (see Task 5, Question 6).
2. **IRR shows rubric quality only after a check of the disagreements.** Agreement depends on the rubric, but also on the graders and on how different the submissions are. So Dr. Petrov reads the submissions with the largest disagreements. If both graders followed the descriptor and still reached different levels, the descriptor is ambiguous: a design failure. If one grader ignored the descriptor, it is an execution failure.
3. **Undergraduate completion rate and feedback are design signals.** If more than 20% of undergraduates drop out or report confusion, that points to poorly designed constraints — if the colleague deployed everything correctly.

**What "success" means:**

- Deployment completed without student intervention
- Undergraduate completion rate >= 80%
- Inter-rater reliability (weighted Cohen's kappa) >= 0.6
- Colleague rates the experience >= 3/5 on overall usability (debrief question 7)
- No critical Instructor Guide gaps (questions routed to Dr. Petrov <= 2)

**3. Assessment criteria:**

| Criterion                                       | Weight | Source                                     | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                    |
| ----------------------------------------------- | ------ | ------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| **Deployment Success**                          | 15%    | Blind trial                                | Colleague deployed the setup without student help, within 2 hours, following the Instructor Guide. Scored binary (deployed / not deployed) with partial credit for deployment with 1-2 minor issues resolved via troubleshooting section.                                                                                                                                                                                                                                      |
| **Undergraduate Experience**                    | 15%    | Blind trial                                | Completion rate >= 80%, AND undergraduate feedback survey shows >= 70% rated instructions "clear" or "very clear", AND >= 60% reported the AI "helped me think" rather than "gave me answers."                                                                                                                                                                                                                                                                                 |
| **Rubric Reliability**                          | 20%    | Blind trial                                | Weighted Cohen's kappa on the 20 double-graded submissions, read together with the disagreements. Excellent: kappa >= 0.6 and no descriptor causes repeated disagreement. Good: kappa >= 0.6, one ambiguous descriptor. Satisfactory: 0.4-0.59. Inadequate: < 0.4. If kappa lies within 0.1 of a limit, the reading of the disagreements decides. This criterion evaluates the student's rubric design — the rubric must produce consistent scores across independent markers. |
| **Colleague Assessment of Usability**           | 10%    | Post-trial debrief                         | Colleague's structured responses. Scored on: clarity of the Instructor Guide, appropriateness of guardrails for the discipline, quality of calibration anchors, and whether the colleague would use the setup again.                                                                                                                                                                                                                                                           |
| **Artifact Completeness and Coherence**         | 20%    | Dr. Petrov review                          | All 7 handoff artifacts are present, internally consistent, and cross-referenced. Agent configurations match guardrail specifications. Workflow references rubric criteria. Knowledge base covers what the rubric assesses. Evaluated by Dr. Petrov before the blind trial (but scored after, incorporating trial evidence of completeness gaps).                                                                                                                              |
| **Design Rationale and Principle 8 Compliance** | 20%    | Dr. Petrov review + undergraduate feedback | The design rationale appendix explains non-obvious decisions. Authentic voice is preserved: at least one undergraduate feedback response category targets whether students felt they could express genuine thinking within the constraints. Evaluated against the student's own stated design goals.                                                                                                                                                                           |

**Blind-trial weight: 60%** (Deployment 15% + Undergraduate Experience 15% + Rubric Reliability 20% + Colleague Usability 10%).
**Artifact/design weight: 40%** (Artifact Coherence 20% + Design Rationale 20%).

**4. Principle 8 (Authentic Voice) risk and mitigation:**

**The risk:** The student designs Level 1 constraints (full constraint) that are so prescriptive that undergraduate responses become formulaic. For example: the workflow specifies exactly which questions to ask the AI, in which order, with which framing. Every undergraduate follows the same path and produces structurally identical work. The rubric then rewards conformity to the template rather than quality of thinking. The undergraduates learn to follow the procedure, not to think.

This risk is amplified at Level 4 because the student designer is not a domain expert. A student with a chemistry background who designs a Level 1 assessment for political science may over-constrain because they do not know which parts of political science reasoning are "standard procedure" (appropriately constrained) and which are "intellectual judgment" (must remain free). The result: constraints that standardize the judgment part and leave the procedure part free — exactly backwards.

**Mitigation feature — the "decision point" requirement:**

The workflow must include at least 3 explicit "decision points" where the undergraduate makes a genuine choice that the AI cannot make for them. At each decision point:

- The AI presents 2-3 options with trade-offs (not a recommendation)
- The undergraduate chooses and writes a 2-3 sentence justification
- The justification is captured in the deliberation log and scored on the rubric

The decision points must target disciplinary judgment, not logistics. "Which of these 3 theoretical frameworks best explains the data?" is a decision point. "Would you like to continue to the next phase?" is not.

The undergraduate feedback survey includes: "At the decision points, did you feel the AI was guiding you toward a specific answer, or presenting genuine alternatives?" If >= 40% of undergraduates felt guided toward a specific answer, the design fails the Principle 8 criterion regardless of other scores — the constraints were too directive.

**5. Post-trial debrief instrument:**

The colleague answers these 7 questions after the trial period. Each question targets a different design quality dimension.

| #   | Question                                                                                                                                                                           | Design Quality Dimension       | What a "bad" answer reveals                                                                                                                                                                                                                 |
| --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | "How long did it take you to deploy the setup on your LMS, from first opening the Instructor Guide to students being able to access the assessment?"                               | **Deployment friction**        | > 2 hours = Instructor Guide has gaps. The student assumed technical knowledge the colleague does not have.                                                                                                                                 |
| 2   | "Were there any points where the Instructor Guide told you to do something you did not understand? If so, list them."                                                              | **Guide clarity**              | Specific unclear steps = design failure at those steps. The student used jargon or assumed context.                                                                                                                                         |
| 3   | "Did the guardrails (the rules constraining what students could do with the AI) seem appropriate for your discipline? Were any too strict? Too loose? Missing?"                    | **Domain fit**                 | "Too strict" = over-engineered constraints from a non-expert. "Too loose" = under-informed constraint design. "Missing" = domain risks the student did not anticipate.                                                                      |
| 4   | "When you used the rubric to grade student work, were there submissions where you could not decide between two adjacent performance levels? If so, which criteria were ambiguous?" | **Rubric discriminability**    | Ambiguous criteria = descriptors are not behavioral enough. The student wrote evaluative descriptors ("good analysis") instead of behavioral ones ("analyzes three or more perspectives with explicit comparison").                         |
| 5   | "Did the calibration anchors (the example student work with scores) help you calibrate your grading? Were they realistic for your student population?"                             | **Calibration quality**        | "Not realistic" = the student designed anchors based on their own discipline's standards, not the colleague's. A chemistry anchor used in a political science context will not calibrate.                                                   |
| 6   | "At any point, did you choose to deviate from the Instructor Guide (do something differently than instructed)? If so, what and why?"                                               | **Design-execution isolation** | Colleague deviation is not a design failure — it is execution data. But the REASON for deviation matters: "I deviated because the guide was unclear" = design failure. "I deviated because I preferred my usual method" = execution choice. |
| 7   | "How usable was the setup overall, from 1 (not usable) to 5 (easy to use)? Would you use it again in a future semester? If yes, what would you change? If no, why not?"            | **Transfer durability**        | "No" with specific reasons = design failure. "Yes, with changes" = the design transferred but needs iteration. "Yes, as-is" = complete transfer success.                                                                                    |

## Scoring

| Criterion                                                                                                                                                  | Points |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------- | ------ |
| Handoff artifacts are self-contained: a colleague could deploy from these alone without additional context                                                 | 1      |
| Blind-trial protocol has concrete success metrics (not "the colleague felt it went well")                                                                  | 2      |
| Design-execution isolation is addressed with at least 2 mechanisms (not just "we trust the colleague")                                                     | 2      |
| Assessment criteria have >= 60% weight on blind-trial outcomes                                                                                             | 1      |
| Principle 8 risk is specific to Level 4 (student designs Level 1 constraints for someone else's discipline) and mitigation is structural, not aspirational | 2      |
| Post-trial debrief distinguishes design failures from execution choices (at least one question explicitly surfaces this)                                   | 1      |
| Rubric reliability criterion uses a concrete metric (IRR, kappa, or equivalent) not a subjective quality judgment                                          | 1      |
| **Total**                                                                                                                                                  | **10** |

## Extensions

- **Variant A (parameter change — asynchronous colleague):** The colleague is at a different university in a different time zone. The handoff is entirely asynchronous (email + shared drive). The student cannot meet the colleague even before the trial. How does the Instructor Guide change? What additional artifacts are needed? Does the "no student intervention" constraint become easier or harder to enforce?
- **Variant B (cross-domain — professional certification):** A senior practitioner designs a CO setup for a junior colleague's certification exam preparation. The "blind trial" is the junior colleague's exam result. The ethical stakes are higher (a failed exam has career consequences). How does the assessment design change when the transfer outcome has real-world consequences beyond a course grade? Does the Principle 8 risk change when the "student" (junior colleague) is preparing for a high-stakes exam rather than a course assignment?
