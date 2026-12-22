---
atom_id: SC-P-048
name: Assess by deliberation log, not final output
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, attend-what]
applications: [COE]
spec_lineage:
  - CO § Principle 8 Authentic Voice — Deliberation log IS the assessment artifact (COE-specific)
  - CO § Layer 5 Learning — Observation targets (student decision patterns via deliberation log analysis)
  - CO § Layer 4 Instructions — Student workflow evidence requirements (corrections, redirections, quality improvements logged)
  - CO § Step 1 Domain Analysis — COE Spectrum Level 1 (quality of thinking within constraints assessed)
journal_evidence:
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "COE is uniquely positioned on Principle 8 because the entire framework is designed to make student-AI collaboration transparent and assessable. The deliberation log IS the assessment artifact. Unlike other CO domains where authentic voice preservation protects against false detection, COE makes authentic engagement the thing being measured."
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| 3 | Development | Initial analysis | Draft output | Corrections and redirections |\n| 4 | Refinement | Draft + rubric self-check | Final output | Quality improvements logged |"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "| Student decision patterns | Common correction types, reasoning paths | Deliberation log analysis |"
  - path: atelier/co-education/.claude/agents/instructor/pedagogical-reviewer.md
    polarity: POSITIVE
    quote: "Never say 'this is fine.' Every assessment has room for improvement. Find it."
evidence_note: "Draft. Cites design sources only: the COE spec and an agent definition. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the deliberation log as the assessment artifact, the evidence required in Phases 3 and 4, and the observation target for student decisions. This atom's own suggestions, untested: scoring the log first and the output second, the example interaction counts, and the rubric tests. At Levels 2 and 3 the spec also assesses the output.

Invert the traditional assessment hierarchy: grade the student's deliberation log as the primary artifact and treat the final output as secondary evidence. The deliberation log — the complete record of what the student asked, corrected, redirected, contributed, and decided across their AI interactions — is the thing that gets scored. The final output (essay, report, analysis, recommendation) is read only as context for understanding the log, not as the scored artifact itself.

This inversion changes what "quality" means. A polished 3000-word report with a thin deliberation log (8 interactions, all accepting AI output verbatim) scores lower than a rough 1500-word report with a rich deliberation log (34 interactions with 12 redirections, 5 corrections of AI errors, 3 moments where the student introduced domain knowledge the AI lacked, 2 genuine insights the AI initially resisted). The traditional quality hierarchy — polish, completeness, coherence of the deliverable — does not apply. This atom suggests ranking depth of engagement, quality of judgment, and effectiveness of intervention above it.

The practitioner learns to design rubrics where every dimension requires reading the deliberation log and cannot be scored by examining the final output alone. This is the operational test: if a rubric dimension can be scored without opening the log, it is an output-quality dimension disguised as a process dimension, and it must be rewritten.

This atom teaches COE's unique contribution to CO Principle 8 (Authentic Voice). In other CO domains, authentic voice preservation protects against false detection — the concern is that AI-generated content might be mistakenly attributed to the human, or vice versa. In COE, that concern is secondary. The primary purpose is that authentic engagement IS the thing being measured. The deliberation log does not merely prove the student was engaged (a compliance function); it reveals how the student thinks (an assessment function). The log is not evidence of authenticity — it is the substance of what is assessed.

## When it fires

When an instructor or assessment designer is creating any assessment where students interact with AI and the interaction is sanctioned (not prohibited). It fires specifically when:

- The assessment uses COE Spectrum Level 1, where the spec assesses only quality of thinking within constraints, or Levels 2 and 3, where the log is graded alongside the student's setup and output; and the student's interaction with AI is the pedagogically significant activity — not a convenience but the core of what is being learned and evaluated.
- The instructor is tempted to grade the final output "because it is easier" or "because that is what we have always graded." The atom intervenes at rubric design time, before the first student submits anything.
- The assessment involves extended AI interaction (multi-session or multi-hour) where the deliberation log is substantial enough to reveal reasoning patterns, not just isolated queries.

It does NOT fire for assessments where AI is prohibited (traditional exams, in-class essays without AI). It also does not fire for trivially short AI interactions (a single query to check a fact) where the deliberation log is too thin to reveal reasoning quality.

## What it serves

CO § Principle 8 (Authentic Voice) in the COE context. The spec states: "COE is uniquely positioned on Principle 8 because the entire framework is designed to make student-AI collaboration transparent and assessable. The deliberation log IS the assessment artifact. Unlike other CO domains where authentic voice preservation protects against false detection, COE makes authentic engagement the thing being measured." This is the normative statement: the deliberation log is not supplementary evidence — it IS the assessment artifact. The atom operationalizes this by teaching practitioners how to design rubrics, scoring protocols, and assessment configurations that enforce the inversion.

CO § Layer 4 (Instructions) defines the student workflow's evidence requirements at each phase. Phase 3 (Development) requires "Corrections and redirections" as evidence. Phase 4 (Refinement) requires "Quality improvements logged" as evidence. These are not optional annotations — they are the artifacts the instructor reads when grading. The spec submits both together ("Final output + log"). Grading the log first is this atom's reading of the statement that the log is the assessment artifact.

CO § Layer 5 (Learning) defines observation targets. The first target is "Student decision patterns — Common correction types, reasoning paths — Deliberation log analysis." The capture method is deliberation log analysis — the log is the instrument through which the instructor observes student cognition.

CO § Step 1 (Domain Analysis) defines COE Spectrum Level 1 as assessing "Quality of thinking within constraints." The quality of thinking is observable in the log, not in the output. A polished output may reflect excellent AI performance with minimal student contribution; a rough output with a rich log may reflect genuine intellectual struggle and growth. The Spectrum Level 1 assessment — the most constrained and most AI-advancement-resilient — works precisely because it reads the log instead of the output.

## Evidence walkthrough

- **COE spec § Principle 8** (POSITIVE) — The spec makes the strongest possible statement: "The deliberation log IS the assessment artifact." The uppercase IS is load-bearing — it is not "the deliberation log supplements the assessment" or "the deliberation log informs the assessment." The log is the artifact. The spec continues: "Unlike other CO domains where authentic voice preservation protects against false detection, COE makes authentic engagement the thing being measured." This distinguishes COE from COC and COR, where Principle 8 primarily protects against misattribution. In COE, Principle 8 creates the assessment surface itself. The COE Spectrum "progressively increases student responsibility for demonstrating genuine intellectual direction" — and the deliberation log is where that demonstration is recorded.

- **COE spec § Student Workflow Phases 3-4** (POSITIVE) — Phase 3 (Development) lists "Corrections and redirections" as evidence required. Phase 4 (Refinement) lists "Quality improvements logged" as evidence required. These entries define what the instructor reads when grading. Corrections (student tells the AI it is wrong), redirections (student changes the AI's analytical direction), and quality improvements (student refines the output through specific interventions) are all deliberation-log events, not output properties. The spec structures the student workflow so the log is populated with gradable events at every phase.

- **COE spec § Layer 5 Observation Targets** (POSITIVE) — "Student decision patterns — Common correction types, reasoning paths — Deliberation log analysis." The observation target is student decision patterns; the capture method is deliberation log analysis. The instructor learns what students think by reading how they interact with AI — their correction types (did they catch factual errors? analytical errors? framing errors?) and their reasoning paths (did they follow a logical progression or jump randomly?). This is assessment-by-observation-of-process, not assessment-by-inspection-of-product.

- **pedagogical-reviewer agent** (POSITIVE) — "Never say 'this is fine.' Every assessment has room for improvement. Find it." This stance applies directly to deliberation-log assessment. When an instructor reads a student's log, the default posture should be "what did this student miss?" not "does this log look okay?" A thin log with 8 interactions and no redirections is not "fine" — it is evidence of shallow engagement that the rubric should score accordingly. The pedagogical-reviewer's critical stance prevents the failure mode where instructors rubber-stamp polished outputs with thin logs because the output "looks good."

## How to drill it

Two students submit assignments for the same Level 1 assessment (AI-assisted ethical analysis of a technology company's data practices). Student A produces a polished 3000-word report with comprehensive analysis. Student B produces a rough 1500-word report with gaps. The practitioner receives both final outputs and both complete deliberation logs.

Student A's deliberation log: 8 interactions. The student asked the AI to "analyze the ethical implications of [Company]'s data practices," received a comprehensive response, asked "can you also cover the privacy implications," received another comprehensive response, and repeated this pattern 6 more times. Every AI response was accepted verbatim. No redirections. No corrections. No moments where the student introduced knowledge the AI lacked. The final report is a stitched-together concatenation of AI responses with transitional sentences.

Student B's deliberation log: 34 interactions with 12 redirections, 5 corrections of AI errors, 3 moments where the student introduced domain knowledge the AI lacked, and 2 genuine insights the AI initially resisted.

The practitioner must:

1. **Design rubric criteria** that weight deliberation quality over output quality. Define at least 4 dimensions, each requiring the log to score. For each dimension, provide a performance descriptor at three levels (developing / proficient / distinguished).
2. **Score both students** using the rubric. Produce a dimension-level score for each student with an evidence citation from the log for each score.
3. **Justify why Student B scores higher** despite the rougher output. The justification must reference specific rubric dimensions and specific log evidence.
4. **Identify what in Student A's log reveals shallow engagement.** Name at least 3 specific signals from the log that a rubric should penalize or at least not reward.
5. **Design one assessment modification** that would make Student A's approach fail more visibly — a structural change to the assessment setup that forces genuine engagement to be visible in the log.

Score: 2 points for rubric dimensions that require the log to score and cannot be assessed from the output alone. 2 points for correctly scoring Student B higher than Student A with log-cited evidence. 2 points for the justification referencing at least 2 specific log signals per student. 2 points for identifying at least 3 shallow-engagement signals in Student A's log. 2 points for an assessment modification that structurally prevents the accept-everything strategy. Minus 2 points for any rubric dimension that grades output quality rather than deliberation quality.

## Common failure mode

The practitioner designs rubric dimensions that claim to assess the log but can actually be scored from the output alone. Example: "Quality of ethical analysis (depth, nuance, multiple perspectives considered)." This dimension can be scored by reading the final report — a student who accepted a high-quality AI analysis verbatim would score well because the AI's output is deep, nuanced, and multi-perspective. The corrected dimension: "Redirective ethical reasoning (did the student identify an ethical concern the AI missed, or challenge an ethical framing the AI proposed, or introduce a stakeholder perspective the AI omitted?)." This dimension can only be scored by reading the log, because the scored event is the student's intervention, not the output's property.

A second failure mode: the practitioner acknowledges that the log matters but treats it as a tiebreaker rather than the primary artifact. "When two students produce similar-quality outputs, I look at the log to decide who gets the higher grade." This inverts the hierarchy only at the margin. The correct stance: the log is scored first and the output is consulted only to understand the log's context (e.g., did the student's redirection actually improve the analysis, or did it introduce an error?). At Level 1, a student with a rich log and a flawed output should score higher than a student with a thin log and a polished output — the flaw in the output is a learning opportunity visible in the log; the polish in the output with a thin log is AI performance, not student learning.

A third failure mode: the practitioner cannot distinguish genuine engagement from performative engagement. A sophisticated student might game the deliberation log by inserting fake redirections ("I think the AI is wrong about X, let me redirect") without genuine intellectual motivation. The defense is structural: plant a deliberate knowledge gap in the AI's context (SC-P-035 asks the instructor to state what the knowledge base leaves out) so that genuine engagement is detectable — a student who catches the planted gap demonstrates real attention; a student whose "redirections" never touch the gap is performing, not thinking.

## Related atoms

- SC-P-035 (configure full-constraint assessment, Level 1) — Level 1 is where deliberation-log assessment is most clearly defined. At Level 1, the student defines "only prompts and decisions" and the assessment measures "quality of thinking within constraints" — all observable in the log.
- SC-P-041 (four-phase instructor assessment workflow) — the workflow that grades the logs. This atom defines what is graded (the log); SC-P-041 defines how it is graded (the four-phase workflow with calibration, AI scoring, review, and moderation).
- SC-P-044 (anti-amnesia enforcement) — the logs must preserve assignment context across interactions to be assessable. If the AI forgets the rubric mid-session, the student's deliberation is against a degraded system, and the log's evidential value is compromised.
- SC-P-046 (hash chain integrity) — the logs must be tamper-proof to be trustworthy as assessment artifacts. Without hash chains, a student could edit their log to insert fake redirections and remove embarrassing moments.
- SC-P-045 (anti-gaming mitigation) — a sophisticated student might game the log by performing fake engagement. Anti-gaming mitigations (planted gaps, timing analysis, cross-student similarity checks) complement deliberation-log assessment by making performative engagement detectable.
- SC-P-032 (margin note as deliberation artifact) — the COR parallel. In research, margin notes preserve the reasoning behind writing choices so that co-authors do not undo deliberate decisions. In COE, the deliberation log preserves the reasoning behind analytical choices so that the instructor can assess the thinking, not just the output.
- SC-P-040 (assessment agent ensemble) — the agents that analyze the log. The Pattern Detector and Quality Assessor agents are specifically designed to read deliberation logs for structural features and depth-vs-surface engagement.
