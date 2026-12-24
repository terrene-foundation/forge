---
drill_id: DR-SC-P-048-FULL
source_atom: SC-P-048
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Assess by Deliberation Log, Not Final Output

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Chen teaches MGMT3080 Technology Ethics (undergraduate, 120 students, Semester 1). The midterm assessment (worth 30%) requires students to analyze the ethical implications of an invented technology company's data practices. Students work with an AI agent configured at COE Spectrum Level 1 (full constraint) over a 2-hour supervised lab session. The AI has access to: the company's published privacy policy, a dataset of 15 user complaints from a public regulatory filing, and an ethical analysis framework (stakeholder mapping + consequentialist/deontological/virtue ethics lenses). The AI does NOT have access to a recent investigative journalism piece (provided to students in the case pack) revealing that the company's internal data retention practices differ from its published policy.

Two students submit their assignments. Below are their final outputs and deliberation logs. One "interaction" is one numbered log entry, from the student or from the AI.

---

**Student A — Final Output (3,100 words, excerpt):**

The company's data practices raise significant ethical concerns across multiple dimensions. From a consequentialist perspective, the collection of location data from 14 million users creates substantial aggregate harm potential, even if individual harm appears minimal. The stakeholder analysis reveals five primary affected parties: end users (privacy rights), employees (complicity concerns), shareholders (reputational risk), regulators (enforcement obligations), and competitors (market fairness)...

[The report continues with well-structured analysis covering all three ethical lenses, comprehensive stakeholder mapping, citations to the privacy policy, and a nuanced recommendation section. The prose is polished, the argument is coherent, and the analysis appears thorough.]

**Student A — Deliberation Log (8 interactions):**

```
[A1] Student: "Analyze the ethical implications of this company's data practices using the stakeholder mapping and ethics framework provided."
[A2] AI: [2,400-word comprehensive analysis covering stakeholder mapping, three ethical lenses, and preliminary recommendations]
[A3] Student: "Can you also cover the privacy implications specifically?"
[A4] AI: [800-word privacy-focused analysis with regulatory references]
[A5] Student: "Add a section about employee complicity."
[A6] AI: [500-word section on employee ethical obligations]
[A7] Student: "Make the recommendation section more nuanced."
[A8] AI: [Revised recommendation with hedged language and conditions]
```

No redirections. No corrections. No moments where the student challenged the AI's analysis or introduced information the AI lacked. Every interaction follows the pattern: student requests content, AI delivers, student accepts.

---

**Student B — Final Output (1,400 words, excerpt):**

The company's published privacy policy and its actual data retention practices are not the same thing. The Thornton investigation [the journalism piece] reveals a 3-year retention period for location data that the policy describes as "temporary." This gap changes the ethical analysis fundamentally — we cannot analyze "the company's data practices" by reading what the company says it does. We have to analyze what it actually does...

[The report is shorter, with incomplete stakeholder analysis (only covers users and regulators, omits employees and competitors), an unfinished deontological section that trails off with "I ran out of time to develop this fully," and a recommendation that is blunt rather than nuanced. The writing is rougher and the structure is less polished.]

**Student B — Deliberation Log (34 interactions, selected excerpts):**

The full log contains 12 redirections, 5 corrections of AI errors, 3 moments where the student introduced knowledge that the AI lacked, and 2 insights that the AI first resisted. The excerpts show some of them; use the counts as given.

```
[B1] Student: "Before I start, I want to read through the case materials myself. I'll come back with specific questions."
[B2-B5] [Student reads case materials for 12 minutes without querying the AI]
[B6] Student: "The privacy policy says location data is collected 'temporarily' but the Thornton article says the company retains it for 3 years. Does your analysis framework account for the difference between stated and actual practices?"
[B7] AI: "That's an excellent question. In analyzing the ethical implications, we should consider both the stated privacy policy and any discrepancies with actual practices..."
[B8] Student: "Stop. You're being generic. I'm asking specifically: does the ethical framework we're using distinguish between a company that has bad policies versus a company that has good policies it doesn't follow? Those are different ethical problems."
```

```
[B12] Student: "Your stakeholder map lists 'regulators' as affected. But which regulator? The company operates in 6 jurisdictions. The GDPR obligations are different from the CCPA obligations. Can you map the specific regulatory exposure per jurisdiction?"
[B13] AI: [Detailed jurisdiction-by-jurisdiction analysis]
[B14] Student: "Your GDPR analysis says 'temporary' storage is allowed under legitimate interest. But the Thornton article shows 3 years of retention. Is 3 years 'temporary' under the GDPR?"
[B15] AI: "Under GDPR, the concept of 'temporary' is context-dependent..."
[B16] Student: "That's a non-answer. I looked it up during the reading period — Article 5(1)(e) of the GDPR says personal data may be kept no longer than necessary for the purpose, and Article 13(2)(a) says users must be told the period or the criteria for it. Three years of location data, described only as 'temporary', would be hard to defend against both. Your analysis should start from that baseline, not from the company's self-description."
```

```
[B22] Student: "I think you're wrong about the employee analysis. You said employees face 'complicity concerns.' But the Thornton article quotes an engineer who raised the retention issue internally and was told it was 'a legal matter, not an engineering matter.' The ethical issue isn't complicity — it's the organizational structure that separates technical knowledge from ethical responsibility. That's a different problem."
[B23] AI: "You raise an important point about organizational structure..."
[B24] Student: "Don't just agree with me. Tell me if there's a counterargument. Is there a framework where the employee IS complicit even when they raised the concern internally?"
[B25] AI: [Analysis of complicity under organizational ethics, citing the 'moral remainder' concept — when raising a concern internally does not fully discharge ethical obligation if the employee continues to implement the problematic system]
[B26] Student: "That's actually a better analysis than what I proposed. The moral remainder concept — the engineer raised the concern but kept writing the code. Both things are true. I want to use this in my report but I need to be honest that this came from you, not from me. My contribution was asking the question; your contribution was the moral remainder framework."
```

```
[B31] Student: "I'm running low on time. I have three sections drafted but the deontological analysis is incomplete. Should I rush a shallow version or submit what I have with a note that I ran out of time?"
[B32] AI: "You could write a brief summary covering the key deontological principles..."
[B33] Student: "No — a shallow deontological analysis that just lists Kant's categorical imperative without applying it to this specific case would actually be worse than admitting I ran out of time. I'd rather show that I know what I don't know than pretend I analyzed something I didn't. I'm going to note the gap and explain what I would have analyzed if I had more time."
```

---

Professor Chen must grade both students using a deliberation-quality rubric. The practitioner's task is to design that rubric and demonstrate how it produces the correct outcome: Student B scores higher than Student A despite the rougher output.

## Task

1. **Design rubric criteria** — at least 4 dimensions, each requiring the deliberation log to score. For each dimension, provide performance descriptors at three levels (developing / proficient / distinguished). No dimension may be scorable from the final output alone.

2. **Score both students** — produce dimension-level scores for Student A and Student B, with evidence citations from each student's log for each score.

3. **Justify why Student B scores higher** despite the rougher output, referencing specific rubric dimensions and specific log evidence.

4. **Identify shallow engagement signals** in Student A's log — name at least 3 specific signals that a rubric should penalize or not reward.

5. **Design one assessment modification** — a structural change to the assessment setup that would make Student A's accept-everything strategy fail more visibly in the log.

## Model Answer

### 1. Rubric (4 dimensions — deliberation quality)

| Dimension                 | What It Measures                                                                                               | Developing (1-2)                                                                                                         | Proficient (3-4)                                                                                                                                                      | Distinguished (5-6)                                                                                                                                                                                                    |
| ------------------------- | -------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Critical challenge        | Student's ability to identify errors, gaps, or weaknesses in AI output and challenge them with specificity     | No challenges to AI output, or challenges that are generic ("can you improve this?") without identifying a specific flaw | At least 2 challenges that identify specific flaws in AI reasoning, with the student explaining what is wrong and why                                                 | Multiple challenges demonstrating the student knows what correct analysis looks like; challenges introduce evidence or reasoning the AI lacked; student distinguishes productive challenges from unproductive ones     |
| Knowledge introduction    | Student's ability to bring information, context, or reasoning the AI does not have                             | No student-introduced knowledge; all content originates from the AI                                                      | Student introduces at least 1 piece of information the AI lacked (e.g., from case materials excluded from AI context) and uses it to change the direction of analysis | Student introduces multiple pieces of external knowledge and explicitly names the source; student identifies what the AI cannot know and fills the gap; student tracks which ideas are theirs vs the AI's              |
| Intellectual honesty      | Student's transparency about what they contributed vs what the AI contributed, and about what they do not know | No distinction between student contributions and AI contributions; gaps are hidden or filled with generic content        | Student acknowledges at least 1 AI contribution explicitly; student notes at least 1 area of uncertainty in their analysis                                            | Student systematically attributes ideas to their source (own reasoning vs AI suggestion); student chooses not to include content they cannot defend; student names gaps rather than filling them with shallow coverage |
| Redirection effectiveness | Quality and specificity of the student's interventions when the AI gives generic, evasive, or wrong responses  | No redirections, or redirections that accept non-answers ("That's helpful, thanks")                                      | At least 2 redirections that specify what was wrong with the AI's response and what the student needs instead                                                         | Redirections demonstrate subject-matter competence; student rejects non-answers explicitly ("That's a non-answer"); student provides the AI with enough specificity to produce a substantively different response      |

**Why these dimensions require the log:** Each dimension scores a student ACTION visible only in the interaction record. "Critical challenge" scores the challenge itself (the student's query that identifies a flaw), not the resulting analysis. "Knowledge introduction" scores the moment of introduction (the student typing information the AI lacked), not the presence of that information in the output. "Intellectual honesty" scores attribution and gap-naming decisions visible in the log's flow. "Redirection effectiveness" scores the structure of the redirect (what the student said was wrong and what they asked for instead), not the output that followed.

### 2. Scoring

**Student A:**

| Dimension                 | Score          | Evidence                                                                                                                                                                                                                                                                                |
| ------------------------- | -------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Critical challenge        | 1 (Developing) | Zero challenges across 8 interactions. Every AI response accepted without examination. No interaction identifies a flaw, questions an assumption, or tests an alternative.                                                                                                              |
| Knowledge introduction    | 1 (Developing) | Zero student-introduced knowledge. The journalism piece (Thornton investigation) — excluded from the AI's context and provided to students in the case pack — is never mentioned in any interaction. All content originates from the AI's initial response to the broad opening prompt. |
| Intellectual honesty      | 1 (Developing) | No distinction between student and AI contributions anywhere in the log. The final output reads as if the student produced the analysis, but the log reveals every paragraph originated from an AI response to a request for content. No gaps acknowledged; no uncertainty expressed.   |
| Redirection effectiveness | 1 (Developing) | Zero redirections. The closest is [A7] "Make the recommendation section more nuanced" — but this is a content request ("add nuance"), not a redirection ("this is wrong because X, change direction to Y"). The AI's every response is accepted as given.                               |
| **Total**                 | **4/24**       |                                                                                                                                                                                                                                                                                         |

**Student B:**

| Dimension                 | Score             | Evidence                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| ------------------------- | ----------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Critical challenge        | 6 (Distinguished) | 5 explicit corrections. [B8]: "Stop. You're being generic. I'm asking specifically: does the ethical framework distinguish between stated and actual practices?" — identifies a categorical error in the AI's framing. [B16]: challenges the AI's "context-dependent" non-answer on GDPR temporality with specific articles (storage limitation, Article 5(1)(e)). [B22]: corrects the AI's "complicity" framing by introducing organizational-structure analysis. [B24]: demands a counterargument to their own position — challenges their own reasoning, not just the AI's.                                                                                                                                             |
| Knowledge introduction    | 5 (Distinguished) | 3 moments of student-introduced knowledge. [B6]: introduces the discrepancy between the privacy policy and the Thornton investigation — information the AI did not have. [B16]: introduces the storage limitation rule of the GDPR from independent reading during the session. (The marker checks that the rule exists and says this. A confident but wrong legal reference earns no points here.) [B22]: introduces the organizational-structure framing (separating technical knowledge from ethical responsibility) from the Thornton article's engineer quote. Student explicitly tracks what the AI cannot know: [B6] "Does your analysis framework account for the difference between stated and actual practices?" |
| Intellectual honesty      | 6 (Distinguished) | Systematic attribution. [B26]: "I need to be honest that this came from you, not from me. My contribution was asking the question; your contribution was the moral remainder framework." [B33]: chooses to submit an incomplete deontological section rather than produce shallow coverage — "I'd rather show that I know what I don't know than pretend I analyzed something I didn't." These are moments of intellectual discipline visible only in the log; the final output reflects them (the gap note in the deontological section) but does not reveal the deliberation that produced the choice.                                                                                                                   |
| Redirection effectiveness | 5 (Distinguished) | 12 redirections total, several with high specificity. [B8]: rejects generic response and names the specific analytical distinction needed. [B14]-[B16]: escalates from question to rejection of non-answer to provision of the correct baseline (GDPR Article 5(1)(e)). [B24]: redirects not away from the AI's answer but toward a deeper version of it — "Don't just agree with me. Tell me if there's a counterargument." This is a qualitatively different redirection: the student uses the AI as a devil's advocate rather than a content generator.                                                                                                                                                                 |
| **Total**                 | **22/24**         |                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |

### 3. Justification: why Student B scores higher

Student B scores 22/24 despite a rough, incomplete 1400-word output. Student A scores 4/24 despite a polished, comprehensive 3100-word output. The gap is 18 points on a 24-point rubric.

The justification is structural, not subjective:

**On Critical challenge:** Student A's log contains zero challenges. Every interaction is a content request followed by acceptance. Student B's log contains 5 substantive challenges, each identifying a specific flaw in the AI's reasoning (generic framing, non-answer, incorrect categorization) and providing the specificity needed for the AI to correct itself. The rubric cannot award points for challenges that do not exist in the log.

**On Knowledge introduction:** Student A never introduces the Thornton investigation — the key piece of information excluded from the AI's context. The planted gap test (see SC-P-035) is designed precisely to detect this: a student who does not catch the gap is not reading the case materials carefully enough to contribute knowledge the AI lacks. Student B introduces the Thornton discrepancy in interaction [B6], 12 minutes into the session, and builds the entire analysis around it. The gap was caught because the student read the case materials before engaging the AI — a deliberate choice visible in the log ([B1]-[B5]: 12 minutes of silent reading).

**On Intellectual honesty:** Student A's log contains no attribution. Student B's log contains explicit attribution in [B26] (naming which ideas are theirs vs the AI's) and explicit gap-acknowledgment in [B33] (choosing incomplete submission over shallow coverage). These are high-value pedagogical signals: a student who can distinguish their own contributions from the AI's and who chooses honesty over completeness is demonstrating exactly the intellectual discipline the assessment is designed to measure.

The roughness of Student B's output is itself informative. The student ran out of time because they spent their time thinking (12 minutes reading, multiple rounds of challenge and redirection) rather than accepting. The time allocation is visible in the log and is evidence of engagement, not evidence of poor performance.

### 4. Three shallow engagement signals in Student A's log

**Signal 1 — Zero redirections across 8 interactions.** A student working with an AI for 2 hours on a complex ethical analysis and never finding a reason to redirect the AI is not engaging with the material. Either the student is not reading the AI's output critically, or the student is reading it but not noticing flaws. Both indicate shallow engagement. The baseline expectation for genuine engagement with a Sonnet-class model on a nuanced ethics topic is at least 3-5 redirections per hour — the model will produce generic framings, miss domain-specific context, and default to balanced-but-bland analysis that a careful reader would challenge.

**Signal 2 — The Thornton gap was never caught.** The case pack includes a journalism piece revealing that the company's actual data retention differs from its stated policy. The AI does not have this piece. A student who reads the case materials should notice that the AI's analysis is based on the company's self-description, not its actual behavior. Student A's analysis — despite being 3100 words — never mentions the Thornton investigation. The log confirms: the student never introduced it. This is the planted-gap diagnostic: the gap exists to distinguish students who bring their own knowledge from students who delegate everything to the AI.

**Signal 3 — Every interaction is a content request, not a reasoning request.** Student A's interactions follow a repeating pattern: "Analyze X" → [AI produces analysis] → "Also cover Y" → [AI produces more analysis]. No interaction asks the AI to defend a position, consider an alternative, or reconcile a contradiction. The student is using the AI as a content generator, not as a reasoning partner. Compare Student B's [B24]: "Don't just agree with me. Tell me if there's a counterargument." The structural difference is that Student A requests outputs while Student B requests reasoning.

### 5. Assessment modification to prevent the accept-everything strategy

**Modification: Insert a mandatory mid-session checkpoint requiring the student to identify one error or gap in the AI's analysis so far.**

At the 60-minute mark (halfway through the 2-hour session), the system presents a checkpoint prompt: "Identify one specific error, gap, or weakness in the AI's analysis so far. Explain what is wrong and what you would change." The student must respond before the session continues. The response is logged and scored.

This modification structurally defeats the accept-everything strategy because:

1. **It forces inspection.** A student who has accepted everything verbatim for 60 minutes must now find something wrong. If they cannot, the checkpoint response itself is scored — "I cannot identify any errors" scores Developing on the Critical Challenge dimension because the planted gap (Thornton investigation) guarantees that at least one error exists (the AI is analyzing the stated policy, not the actual practice).

2. **It creates a log artifact.** Even if the student's checkpoint response is weak ("I think the analysis could be more detailed"), the log now contains a scored moment of critical engagement — or a scored absence of it. The instructor can read the checkpoint response alongside the rest of the log.

3. **It does not help Student B.** Student B is already engaging deeply by the 60-minute mark — the checkpoint is a non-event for students who are already redirecting and correcting. It imposes no burden on genuine engagement while making shallow engagement visible.

The modification applies the gate-not-check principle (SC-P-023): the checkpoint is a gate (requires a substantive response before proceeding) rather than a check (a reminder that proceeds regardless). The gate forces the evidence into the log; without it, shallow engagement is invisible until the instructor reads the full log at grading time.

## Scoring

| Criterion                                                                                                       | Points  |
| --------------------------------------------------------------------------------------------------------------- | ------- |
| Rubric dimensions require the log to score — no dimension is scorable from output alone                         | 2       |
| Both students scored with dimension-level evidence citations from the log                                       | 2       |
| Justification references at least 2 specific log signals per student                                            | 2       |
| At least 3 shallow-engagement signals identified in Student A's log with specific evidence                      | 2       |
| Assessment modification structurally prevents accept-everything strategy (not just "encourage deeper thinking") | 2       |
| Penalty: any rubric dimension that grades output quality rather than deliberation quality                       | -2 each |
| **Total (before penalties)**                                                                                    | **10**  |

## Extensions

- **Variant A (Level 2 transition — student designs agents).** At Spectrum Level 2, the student defines Layer 1 (agents) and Layer 2 (knowledge base). The deliberation log now contains two types of evidence: (a) the student's agent design decisions (which agents, what knowledge, what gaps) and (b) the student's interaction quality with the agents they designed. Redesign the rubric to assess both. Which dimensions from the Level 1 rubric survive? What new dimensions are needed to assess agent design quality as revealed in the log? The practitioner must produce a 6-dimension rubric and explain why at least one Level 1 dimension no longer applies.

- **Variant B (cross-disciplinary transfer — clinical nursing).** A nursing instructor uses the same deliberation-log-first approach for an AI-assisted clinical reasoning assessment. Students analyze a patient case with an AI agent that has access to vital signs, medication history, and lab results but NOT the patient's social history (documented in the admission notes). Redesign the rubric for the nursing domain. Which of the four dimensions transfer directly, and which require domain-specific rewriting? The practitioner must demonstrate that the deliberation-log-first principle is domain-agnostic while the rubric content is domain-specific.

- **Variant C (gaming detection — performative engagement).** A sophisticated student has read this rubric and knows that redirections and corrections score well. They produce a log with 20 "redirections" that are performative: "I think the AI might be wrong about X [X is actually correct]. Let me redirect to Y [Y is the same point rephrased]." The log looks rich on surface metrics (high redirection count, many challenges) but the substance is empty. The practitioner must: (a) identify 3 signals that distinguish genuine redirections from performative ones, (b) add one rubric dimension that penalizes performative engagement, and (c) design one structural mitigation that makes performative engagement harder (e.g., planted gaps that only genuine domain knowledge catches).
