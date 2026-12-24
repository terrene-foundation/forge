---
drill_id: DR-SC-P-030-FULL
source_atom: SC-P-030
difficulty: intermediate
time_box_minutes: 30
modality: case
application: [COR]
---

# Calibrate Academic Register with Detection-Bias Awareness

## Setup

Dr. Lena Okonkwo has co-authored a paper with an AI research assistant on the governance costs of autonomous decision-making in financial institutions. The paper formalizes a principal-agent model where the agent is an AI system rather than a human employee. She is targeting **The Review of Financial Studies (RFS)** for submission.

RFS register conventions:

- Formal but direct prose (not conversational, not hyperformalized)
- Domain-specific vocabulary from financial economics (agency costs, moral hazard, incomplete contracts, monitoring intensity)
- Empirical grounding expected even in theoretical papers (calibration exercises, stylized facts)
- First person plural ("we") is standard; singular first person is rare
- Paragraphs earn their position through argumentative sequence, not connective tissue

The following passage (about 320 words) is the opening of Part I. It was drafted in a generic academic register and has not been calibrated to RFS conventions or screened for detection-flag patterns.

---

**Draft passage (opening of Part I):**

Furthermore, the rapid advancement of artificial intelligence has created unprecedented challenges for corporate governance frameworks. It is important to note that traditional principal-agent models assume the agent is human, which introduces specific behavioral assumptions about effort aversion, career concerns, and bounded rationality. Moreover, when the agent is an AI system, these assumptions require fundamental reconsideration.

First, AI agents do not experience effort aversion in the conventional sense. Second, AI agents lack career concerns that traditionally discipline human agents. Third, AI agents operate under computational rather than cognitive constraints on rationality. These three differences suggest that the classical governance apparatus — monitoring, incentive alignment, and termination threats — may be poorly calibrated for AI agents.

The implications of this observation are far-reaching and significant. Organizations deploying AI agents face a novel governance dilemma: the tools designed to align human agents' interests with those of the principal are built on behavioral assumptions that do not hold for non-human agents. Consequently, the entire framework of agency theory must be re-examined in light of these technological developments.

In this paper, we develop a formal model that addresses this gap in the literature. Our model builds on the incomplete contracts tradition (Hart & Moore, 1990) and extends it to incorporate non-human agents with fundamentally different behavioral characteristics. We demonstrate that the optimal governance structure for AI agents differs systematically from that prescribed by standard agency theory. Additionally, we show that monitoring intensity — traditionally the primary governance lever — has diminishing returns when applied to AI agents due to the transparency of algorithmic decision-making.

It is worth mentioning that our approach differs from recent work on AI governance in several important ways. Unlike prior studies that focus on ethical guidelines or regulatory frameworks, we provide a formal economic analysis grounded in contract theory. Our contribution is thus both theoretically novel and practically relevant for organizations navigating the deployment of AI decision-making systems.

---

**Detection-flag patterns for this drill**

The list is a rule of thumb. What the research shows is narrower: detectors wrongly flagged many texts by non-native English writers (Liang et al. 2023), some style words became much more frequent in paper abstracts after 2022 (Kobak et al. 2024), and texts from language models differ from human texts in grammar and rhetorical style (Reinhart et al. 2025). No study shows that a text without these patterns is safe from a false flag.

| Pattern                 | Description                                                 | Example from draft                                                             |
| ----------------------- | ----------------------------------------------------------- | ------------------------------------------------------------------------------ |
| Smooth transition words | Connectives inserted as glue rather than earned by argument | "Furthermore", "Moreover", "Consequently", "Additionally"                      |
| Hedging fillers         | Throat-clearing phrases that add no information             | "It is important to note", "It is worth mentioning"                            |
| Parallel triads         | Exactly three sentences or list items in the same form      | "First... Second... Third..." paragraph                                        |
| Uniform sentence length | Neighboring sentences have nearly the same length           | Paragraph 5: 18, 21 and 19 words                                               |
| Generic academic filler | Broad claims without specific content                       | "far-reaching and significant", "theoretically novel and practically relevant" |

## Task

1. **Identify detection-flag patterns**: Find the instances of the five detection-flag patterns in the draft (there are at least 10). For each, quote the specific phrase and name the pattern category.

2. **Assess register mismatch**: Identify 3 specific ways the draft's register does not match RFS conventions. For each mismatch, explain what RFS expects instead.

3. **Rewrite the passage**: Produce a revised version of 250-350 words that (a) eliminates all detection-flag patterns without replacing them with equivalent flags, (b) matches the RFS register, and (c) preserves the full argument (principal-agent model, three behavioral differences, incomplete contracts extension, monitoring-intensity finding), and (d) adds no result, method, or data that the draft does not contain. If the venue expects something that is missing, tell the author; do not invent it.

4. **Verify your rewrite**: For each detection-flag pattern you identified in step 1, confirm it is absent from your rewrite AND that you did not substitute an equivalent flag (e.g., replacing "Furthermore" with "Building on this" is still a smooth transition).

5. **Write a margin note** explaining one non-obvious register choice you made in the rewrite — what you chose, what alternatives you considered, and why your choice serves both the argument and the venue.

## Model Answer

**1. Detection-flag inventory:**

| #   | Phrase                                                                                                                  | Pattern                                                                             |
| --- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| 1   | "Furthermore, the rapid advancement..."                                                                                 | Smooth transition word — opens the paper with a connective that connects to nothing |
| 2   | "It is important to note that..."                                                                                       | Hedging filler — adds no information                                                |
| 3   | "Moreover, when the agent is an AI system..."                                                                           | Smooth transition word                                                              |
| 4   | "First, AI agents do not... Second, AI agents lack... Third, AI agents operate..."                                      | Parallel triad — three items in identical syntactic structure                       |
| 5   | "The implications of this observation are far-reaching and significant."                                                | Generic academic filler — broad claim without content                               |
| 6   | "Consequently, the entire framework..."                                                                                 | Smooth transition word                                                              |
| 7   | "Additionally, we show that..."                                                                                         | Smooth transition word                                                              |
| 8   | "It is worth mentioning that..."                                                                                        | Hedging filler                                                                      |
| 9   | "Our contribution is thus both theoretically novel and practically relevant..."                                         | Generic academic filler — paired adjectives asserting importance                    |
| 10  | Paragraph 5: sentences of 18, 21 and 19 words; paragraph 2 starts with 12, 11 and 12 words                              | Uniform sentence length                                                             |
| 11  | "effort aversion, career concerns, and bounded rationality"; "monitoring, incentive alignment, and termination threats" | Parallel triads inside a sentence. Weak flags: here the three items are the content |

**2. Register mismatches:**

| #   | Mismatch                                                                                                                                                                                                                                                                              | RFS expectation                                                                                                                                         |
| --- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | Opening with a broad claim about "rapid advancement of AI" — conversational framing that reads like a policy brief, not a financial economics paper                                                                                                                                   | RFS papers open with the specific economic problem. The first sentence should name the economic question, not the technology trend.                     |
| 2   | Too little financial-economics vocabulary in the first three paragraphs — "governance frameworks", "behavioral assumptions", "technological developments" are generic; missing financial economics terms (agency costs, residual claimant, contractible vs. non-contractible actions) | RFS readers expect the vocabulary of financial economics from the first paragraph. Generic terms signal the paper may not be in the right conversation. |
| 3   | Excessive hedging and self-congratulation ("far-reaching and significant", "theoretically novel and practically relevant") — RFS lets the model speak for itself; asserting significance is considered a sign of weak results                                                         | RFS papers state the result and let the reader assess significance. The result should be specific enough that significance is obvious.                  |

**3. Rewrite (about 280 words):**

Agency theory assumes that the agent is human. That agent dislikes effort and worries about a future career, and it reasons with limited cognitive capacity. An AI system is different. When a firm appoints one as an autonomous decision-maker, this agent bears no private cost of effort, so the usual source of moral hazard is missing. It has no career to protect, which leaves reputation (Holmstrom 1999) without force. Its rationality is still bounded, but the bounds are computational.

Agency costs do not disappear in this setting. The instruments that control them, from monitoring to the threat of dismissal, simply lose the behavioral foundation on which they were designed.

What governance structure is optimal when the agent is not human? We study this question in the incomplete contracts tradition of Hart and Moore (1990), where residual control rights matter because no contract can specify every action. In place of the human agent we put an agent with the behavioral characteristics described above.

The optimal structure differs systematically from the one that standard agency theory prescribes. The sharpest difference concerns monitoring intensity, traditionally the main governance lever. Monitoring an AI agent has diminishing returns. The reason is transparency: the principal can already observe much of how an algorithm reaches its decisions, so additional monitoring reveals less and less.

Research on AI governance has so far concentrated on ethical guidelines and regulation. Those studies ask what firms ought to do. We take the firm's problem as given and use contract theory to ask which control rights the principal should keep and how much monitoring is worth its cost when the decision-maker is a machine.

**4. Flag-absence verification:**

| Original flag                                                                                   | Status in rewrite                                                                                                                                                                            |
| ----------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| "Furthermore", "Moreover", "Consequently", "Additionally" (smooth transitions)                  | Absent. The order of the sentences carries the argument: assumption, failure of the assumption, question, result.                                                                            |
| "It is important to note", "It is worth mentioning" (hedging fillers)                           | Absent.                                                                                                                                                                                      |
| "First... Second... Third..." (parallel triad)                                                  | The three differences are still there, but each sentence has a different form: "bears no private cost...", "has no career to protect, which...", "Its rationality is still bounded, but...". |
| "far-reaching and significant", "theoretically novel and practically relevant" (generic filler) | Absent. The passage states the result and does not praise it.                                                                                                                                |
| Uniform sentence length                                                                         | The sentences have between 5 and 34 words, and neighbors differ clearly.                                                                                                                     |

No equivalent flags introduced: no "Building on this", "In addition", or "Notably".

**Nothing invented:** every result in the rewrite is in the draft. RFS readers also expect empirical grounding (see the setup), but the draft names no data or calibration. The rewrite leaves this gap open, and the co-author tells Dr. Okonkwo about it. An AI assistant that fills such a gap with a plausible survey or model detail produces a false statement about the paper.

**5. Margin note:**

> **Choice**: "Agency theory assumes that the agent is human." as the opening sentence.
> **Alternative 1**: "What governance structure is optimal when the agent is not human?" — question opening, more engaging, but the reader does not yet know why the question is hard. It works better after the failure of the assumption, where the rewrite uses it.
> **Alternative 2**: "Since Jensen and Meckling (1976), agency theory has assumed human agents." — historical opening, signals the conversation clearly but buries the insight (the assumption, not the history, is the point).
> **Why this choice**: The flat declarative names the assumption directly. RFS readers in agency theory will recognize it as their assumption being challenged. The sentence is short (8 words) and contrasts with the formal exposition that follows. It opens with the economic problem and not with the technology trend, as RFS expects.

## Scoring

| Criterion                                                                                                                       | Points |
| ------------------------------------------------------------------------------------------------------------------------------- | ------ |
| At least 8 detection-flag instances identified with correct pattern classification, from at least 4 of the 5 patterns           | 2      |
| Three register mismatches identified with specific RFS expectations (not generic "make it more formal")                         | 2      |
| Rewrite eliminates all detection-flag patterns without substituting equivalent flags                                            | 2      |
| Rewrite matches RFS register (domain vocabulary, direct statement of results, no self-congratulation)                           | 2      |
| Rewrite preserves the full argument (three behavioral differences, incomplete contracts, monitoring result) and invents nothing | 1      |
| Margin note documents a genuine deliberation with real alternatives and argument-serving rationale                              | 1      |
| **Total**                                                                                                                       | **10** |

## Extensions

- **Variant A (parameter change):** The target venue is changed to **AI & Society** (interdisciplinary, accessible to social scientists, philosophers, and CS researchers; formal models are rare and must be motivated for a non-economics audience). Recalibrate the same draft for this venue. Which register choices reverse? Which detection-flag patterns are more or less problematic at this venue?
- **Variant B (cross-domain application):** A policy analyst is co-writing a regulatory impact assessment with an AI assistant. The document targets a parliamentary committee — lay audience, no jargon, but formal institutional register. Apply the same two-axis calibration (venue register + detection-bias awareness). Which detection-flag patterns matter more in policy writing, and which matter less?
