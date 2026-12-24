---
atom_id: SC-P-045
name: Design anti-gaming mitigations for AI-assisted assessment
craft_layer: practitioner
destination: forge
craft_areas: [intervene-how, attend-what]
applications: [COE]
spec_lineage:
  - CO § Step 2 Layer 2 Context — Anti-Gaming Configuration (seeds, timing thresholds) as part of the COE knowledge structure
  - CO § Step 2 Layer 1 Intent — Anomaly Flagger agent (population baselines, timing patterns, similarity thresholds; speed-critical Haiku-class)
  - CO § Step 6 Layer 5 Learning — New anti-gaming mitigation observation (confidence 0.6, 2 confirmed attempts, requires instructor approval)
  - EATP § 02-trust-lineage-chain Element 5 — Audit Anchors as immutable records that anchor a complete trust lineage to a tamper-evident log, enabling post-hoc verification
journal_evidence:
  - path: atelier/co-education/.claude/agents/instructor/ai-detection-strategist.md
    polarity: POSITIVE
    quote: "AI text detection is unreliable and produces both false positives and false negatives at unacceptable rates. Detection tools discriminate against non-native English speakers (Liang et al., 2023). Building assessment integrity on detection is building on sand."
  - path: atelier/co-education/.claude/agents/instructor/ai-detection-strategist.md
    polarity: POSITIVE
    quote: "The alternative: design assessments where AI use either does not help, or where AI becomes a tool that still requires the student's judgment."
  - path: atelier/co-education/.claude/rules/domain-integrity.md
    polarity: POSITIVE
    quote: "AI-Resilience by Design: Assessments must be designed so that AI use either does not help (oral exams, in-class demonstrations, process portfolios) or where AI becomes a tool that still requires the student's judgment. Never rely on AI detection as the primary integrity mechanism."
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Agent: Anomaly Flagger\nSpecialty: Identify statistical outliers for human review\nKnowledge: Population baselines, timing patterns, similarity thresholds\nTools: Statistical analysis, cross-student comparison\nModel Tier: Speed-critical (Haiku-class)"
  - path: terrene/foundation/docs/02-standards/co/applications/co-for-education.md
    polarity: POSITIVE
    quote: "Anti-Gaming Configuration (seeds, timing thresholds)"
evidence_note: "Draft. Cites design sources only: the COE spec, an agent definition, and a rule. No journal entry or other field evidence (no evidence in corpus as of 2026-12-22). POSITIVE here means the source supports the design, not that the practice has been shown to work."
practice_modality: drill
status: draft
---

## The move

> **Sourced and suggested.** From the sources: the anti-gaming configuration (seeds, timing thresholds), the Anomaly Flagger's knowledge and tools, the formalization threshold, and the position against AI text detection. This atom's own suggestions, untested: the grouping into four mechanisms, how each one works, every flag rate and time limit, and the review workflow.

Design a layered anti-gaming system for AI-assisted assessment that relies on structural mitigations — seed randomization, timing thresholds, cross-student anomaly detection, and deliberation log similarity analysis — rather than on AI text detection. The practitioner must calibrate each mitigation with explicit false-positive analysis, design the instructor review workflow for flagged cases, and articulate why AI text detectors are not anti-gaming mechanisms.

The COE spec names seeds and timing thresholds in its Layer 2 "Anti-Gaming Configuration," and gives the Layer 1 Anomaly Flagger timing patterns, similarity thresholds, and cross-student comparison to work with. This atom groups them into four mechanisms. The spec does not define how each one works, so the descriptions are this atom's:

| Mechanism           | What it does                                                                             | Where it lives in COE                       |
| ------------------- | ---------------------------------------------------------------------------------------- | ------------------------------------------- |
| Seeds               | Randomized starting points so students cannot share exact prompts                        | Layer 2 Context (Anti-Gaming Configuration) |
| Timing thresholds   | Detect implausibly fast or implausibly slow submissions relative to population baselines | Layer 1 Intent (Anomaly Flagger knowledge)  |
| Anomaly detection   | Cross-student comparison for copied interaction patterns                                 | Layer 1 Intent (Anomaly Flagger tools)      |
| Similarity analysis | Statistical cross-student comparison of deliberation logs                                | Layer 1 Intent (Anomaly Flagger tools)      |

The practitioner must treat these four mechanisms as a system, not as independent switches. Seeds reduce the surface area for prompt-sharing. Timing thresholds catch submissions that are too fast to have involved genuine deliberation. Anomaly detection catches structural isomorphism between student logs (same decision points in the same order). Similarity analysis catches lexical overlap that indicates copy-paste or shared templates. Each mechanism has a detection threshold, and each threshold has a false-positive rate. The practitioner's design task is to calibrate the system so that the combined false-positive rate is low enough for human review to be feasible.

The critical framing: this atom teaches what anti-gaming IS and what it IS NOT. Anti-gaming is structural — it makes gaming mechanically harder and detectable. AI text detection is none of these things. The COE position is explicit: "AI text detection is unreliable and produces both false positives and false negatives at unacceptable rates. Detection tools discriminate against non-native English speakers (Liang et al., 2023). Building assessment integrity on detection is building on sand" (ai-detection-strategist agent). The domain-integrity rule reinforces: "Never rely on AI detection as the primary integrity mechanism." A practitioner who defaults to "run it through a detector" has not understood the COE position.

The alternative — which this atom teaches — is COE's design-based approach: "design assessments where AI use either does not help, or where AI becomes a tool that still requires the student's judgment." Anti-gaming mitigations are the enforcement layer for this design principle. Seeds ensure each student faces a unique variant, so even if two students share their approach, the starting conditions differ. Timing thresholds ensure the deliberation log reflects genuine interaction time, not a rapid paste-and-submit. Anomaly detection and similarity analysis catch the cases that seeds and timing miss — students who work around them together.

The CARE Mirror Thesis connection is essential context: the thesis holds that AI taking on the executable part of a role makes the uniquely human part visible. Anti-gaming mitigations serve the Mirror Thesis by protecting the assessment surface that measures uniquely human contribution: the student's judgment, corrections, redirections, and deliberation. If gaming is undetected, the assessment surface is contaminated — it no longer measures the student's contribution but rather their ability to borrow someone else's. Anti-gaming protects the integrity of the signal the Mirror Thesis says we should be measuring.

## When it fires

Three trigger conditions:

1. An instructor reports that 15% of last semester's submissions showed suspiciously similar interaction patterns — same prompts, same sequence, same corrections — but the institution's AI text detector flagged 0% of them: it looks for AI-written prose, and the students had typed the copied prompts themselves (AI use was allowed by design). The practitioner must design mitigations that detect gaming of the AI interaction, not AI use itself.
2. An assessment designer configures timing thresholds and sets them too tight (rejecting any submission completed in less than 60 minutes for a 4-hour assessment). Fast but genuine students — those who think quickly, type fast, or have prior domain expertise — are flagged at a 12% rate, overwhelming the review queue and alienating students who did nothing wrong. The practitioner must recalibrate thresholds using population baselines with explicit false-positive analysis.
3. A university committee evaluates the assessment integrity framework and asks: "Why don't we just use an AI text detector?" The practitioner must articulate the COE position — detection is unreliable, discriminatory against non-native speakers, and structurally wrong for assessments where AI use is permitted — and present the structural mitigation approach as the alternative.

## What it serves

CO § Step 2 Layer 2 (Context) defines the COE knowledge structure that includes "Anti-Gaming Configuration (seeds, timing thresholds)" as part of the assignment-level institutional knowledge loaded at session start. The anti-gaming configuration is not metadata — it is an active part of the assessment's constraint envelope. Seeds are loaded at setup (COE student workflow Phase 1: "Assignment brief + seeds → Genesis Record created"), meaning the randomized starting point is established before the student begins interacting. Timing thresholds are part of the Anomaly Flagger's knowledge base: "population baselines, timing patterns, similarity thresholds."

CO § Step 2 Layer 1 (Intent) defines the Anomaly Flagger agent with the spec: "Specialty: Identify statistical outliers for human review. Knowledge: Population baselines, timing patterns, similarity thresholds. Tools: Statistical analysis, cross-student comparison. Model Tier: Speed-critical (Haiku-class)." The Anomaly Flagger is the agent that operationalizes three of the four anti-gaming mechanisms (timing thresholds, anomaly detection, similarity analysis). Seeds are a Layer 2 configuration, not a Layer 1 agent task — they are set before the student begins, not detected after submission. The Haiku tier fits because anomaly detection is statistical comparison against pre-set baselines — bounded computation where the threshold quality matters more than the model's reasoning depth.

CO § Step 6 Layer 5 (Learning) specifies that new anti-gaming mitigations require a confidence of 0.6, "2 confirmed attempts," and "Instructor approval" before formalization. This means the anti-gaming system is designed to evolve: when the Anomaly Flagger detects a new attack vector (e.g., students using a second device to pre-generate interaction patterns), the observation enters the learning pipeline but does not become a new mitigation until an instructor has reviewed at least 2 confirmed instances. The 0.6 threshold is lower than the 0.7 for rubric calibration updates. The spec does not say why; a likely reason is that a slow response to a new gaming method leaves it unchecked.

EATP § 02-trust-lineage-chain Element 5 defines the Audit Anchor as "An immutable record that anchors a complete trust lineage to a tamper-evident log, enabling post-hoc verification." The COE spec uses the same ideas for assessment integrity: the student workflow's Phase 1 output is a "Genesis Record created" with a "server-side timestamp," and the guardrails layer classifies "hash chain integrity" as Critical with Hard enforcement. Anti-gaming mitigations depend on the integrity of the underlying log. If the deliberation log can be tampered with (rewritten, reordered, selectively deleted), then timing thresholds are meaningless (the student can fake timestamps), anomaly detection is unreliable (structural patterns are altered), and similarity analysis is defeated (shared segments are removed). The hash chain — anchored by EATP Audit Anchors — is what makes the other three mitigations trustworthy. This is why SC-P-046 (hash chain integrity) is the companion atom: anti-gaming mitigations are the detection layer; the hash chain is the tamper-evidence layer.

## Evidence walkthrough

- **ai-detection-strategist agent** (POSITIVE) — The agent's core position states that "AI text detection is unreliable and produces both false positives and false negatives at unacceptable rates" and that "detection tools discriminate against non-native English speakers (Liang et al., 2023)." This is the negative framing: what anti-gaming is NOT. The agent then states the positive alternative: "design assessments where AI use either does not help, or where AI becomes a tool that still requires the student's judgment." The four mitigations taught by this atom are the enforcement mechanisms for this design principle. The agent also categorizes strategies into three tiers — AI-irrelevant assessments (oral exams, labs), AI-as-tool assessments (comparative evaluation, process portfolios), and AI-resistant design principles (context-specific application, integration of course-specific readings). Anti-gaming mitigations serve all three tiers differently: AI-irrelevant assessments need minimal anti-gaming (the format itself resists gaming); AI-as-tool assessments need seed randomization and timing thresholds (the student's judgment process must be genuine); AI-resistant assessments need all four mechanisms (the context-specificity must be real, not borrowed).

- **domain-integrity rule** (POSITIVE) — The rule "AI-Resilience by Design" states the same principle in mandatory form: "Assessments must be designed so that AI use either does not help... or where AI becomes a tool that still requires the student's judgment. Never rely on AI detection as the primary integrity mechanism." The word "Never" makes this a hard rule, not guidance. A practitioner who proposes AI text detection as the primary mitigation violates this rule directly. The four structural mitigations are the compliant alternative.

- **COE spec § Assessment Agents** (POSITIVE) — The spec defines the Anomaly Flagger with explicit knowledge ("population baselines, timing patterns, similarity thresholds") and tools ("statistical analysis, cross-student comparison"). The knowledge-tool pairing reveals the design intent: the Anomaly Flagger does not use AI reasoning to detect gaming — it uses statistical comparison against baselines. The routing table gives the reason as "Statistical, not qualitative." The advantage this atom sees is that human-set statistical thresholds can be inspected and audited. They can still flag students unfairly, which is why each one needs a false-positive check.

- **COE spec § Layer 2 Context** (POSITIVE) — The spec includes "Anti-Gaming Configuration (seeds, timing thresholds)" in the knowledge hierarchy, placing it at the same structural level as the rubric and disciplinary conventions. This signals that anti-gaming is not an afterthought bolted onto the assessment — it is a first-class element of the assessment's institutional knowledge, configured by the instructor and loaded at session start.

## How to drill it

Give the practitioner a scenario: a midterm assessment for 200 students using AI-assisted deliberation logs. Last semester, 15% of submissions showed suspiciously similar interaction patterns. The practitioner must:

1. **Design seed randomization** — create per-student case variants that make prompt-sharing ineffective. Specify what varies (scenario details, data values, constraint parameters) and what remains constant (rubric, assessment criteria, time limit). Explain how seeds interact with the Anomaly Flagger's similarity detection.
2. **Set timing thresholds with false-positive analysis** — using population baselines from last semester, define the threshold below which a submission is flagged as implausibly fast. Calculate the expected false-positive rate at the chosen threshold and explain why that rate is acceptable. Define what happens to flagged submissions (human review, not automatic rejection).
3. **Configure cross-student similarity detection** — specify what is compared (prompt sequences, decision-point patterns, correction timing, n-gram overlap in student contributions), what thresholds trigger a flag, and how sector-group comparisons differ from cross-cohort comparisons.
4. **Design the instructor review workflow for flagged cases** — specify what the instructor sees for each flag type (timing flag, similarity flag, anomaly flag), what evidence is presented, and what actions are available (dismiss, investigate, escalate to academic integrity).
5. **State what is NOT an anti-gaming mechanism** — articulate why AI text detectors are not used, citing the COE evidence on unreliability and discrimination. Explain what would happen if the institution relied on AI text detection as the primary integrity mechanism for an assessment where AI use is permitted by design.

Score: 2 points for seed randomization that specifies what varies and what remains constant, 2 points for timing thresholds with explicit false-positive rate and population baseline source, 2 points for similarity detection with threshold justification and sector-awareness, 2 points for instructor review workflow with per-flag-type evidence presentation, 2 points for the AI text detection exclusion with cited COE evidence. Minus 2 for proposing AI text detection as a mitigation.

## Common failure mode

The practitioner includes "AI text detection" or "plagiarism detection software" as one of the anti-gaming mitigations. This is the failure mode this atom exists to prevent. In an AI-assisted assessment, students are instructed to use AI. Detecting AI use is not an integrity mechanism — it is a contradiction. The COE evidence is explicit: detection is unreliable, discriminatory, and structurally wrong for this assessment type. The practitioner must articulate the alternative: structural mitigations that make gaming mechanically harder and statistically detectable, combined with human review for flagged cases.

A second failure mode: the practitioner sets timing thresholds without false-positive analysis. A threshold that flags 12% of genuine students (those who work fast, have prior domain expertise, or simply type quickly) generates so many false positives that the review queue becomes unmanageable, and instructors either stop reviewing flags (defeating the mitigation) or start auto-dismissing them (training the system to ignore real gaming). The fix is to derive thresholds from population baselines — last semester's timing distribution, segmented by demonstrated factors like prior coursework — and explicitly state the expected false-positive rate at the chosen threshold. A 2-3% false-positive rate for 200 students means 4-6 reviews — feasible. A 12% rate means 24 reviews — likely to cause review fatigue.

A third failure mode: the practitioner designs all four mitigations but omits the instructor review workflow. Mitigations without a review workflow produce flags that go nowhere. The flag says "this submission is suspicious" but does not tell the instructor what evidence to examine, what the threshold was, what a genuine explanation looks like (fast student vs gaming student), or what actions are available. The instructor either ignores the flag or acts on it without adequate evidence — both outcomes undermine the integrity system.

## Related atoms

- SC-P-046 (hash chain integrity) — the tamper-proof log that anti-gaming relies on; without hash chain integrity, timing thresholds are meaningless because timestamps can be faked
- SC-P-044 (anti-amnesia design) — the session-level integrity mechanism that ensures the AI does not forget assessment constraints mid-interaction; anti-gaming builds on anti-amnesia because a student cannot game an assessment whose constraints reset every interaction
- SC-P-040 (assessment agent ensemble with model tier selection) — the Anomaly Flagger is one of the 5 agents in the ensemble; this atom focuses on what the Anomaly Flagger detects, while SC-P-040 focuses on why it is Haiku-class
- SC-B-006 (multi-round red team to numeric convergence) — the testing discipline for verifying that anti-gaming thresholds actually catch gaming scenarios; the practitioner should red-team their own mitigations
- SC-P-048 (deliberation log assessment) — what anti-gaming protects; the deliberation log is the assessment artifact, and anti-gaming ensures the log reflects genuine student interaction
- SC-A-006 (negative tests deny-by-default) — the testing pattern for anti-gaming rules; each mitigation should have negative tests that verify gaming attempts are caught
- SC-P-035 (Spectrum Level 1 — full-constraint assessment) — anti-gaming mitigations are most critical at Level 1 where the instructor defines all constraints and the student's contribution is measured within those constraints
