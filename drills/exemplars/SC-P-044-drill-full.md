---
drill_id: DR-SC-P-044-FULL
source_atom: SC-P-044
difficulty: intermediate
time_box_minutes: 30
modality: drill
application: [COE]
---

# Design Anti-Amnesia Injection for Educational Sessions

## Setup

> **Fictional scenario.** Every person, course, institution, business, figure, and quotation in this drill is invented. Unless a source is cited, thresholds and numbers are this drill's own examples, not tested values.

Professor Reyes teaches MKT2030 Digital Marketing Strategy (undergraduate, 180 students, Semester 1) at a university that has adopted COE-compliant AI-assisted assessment. The major assignment (worth 40%) spans 3 weeks: each student is given an invented small business from a set of case profiles and must use an AI agent to develop a digital marketing strategy for it.

The assignment structure: Week 1, the student conducts a business audit with the AI (understanding the business, its market, its constraints). Week 2, the student develops strategy options with the AI (channel selection, content planning, budget allocation). Week 3, the student refines and finalises the strategy with the AI (implementation timeline, KPIs, risk analysis). Each week includes a supervised 90-minute AI session in the university lab plus unsupervised follow-up work. The platform keeps one continuing conversation per student for the whole assignment. Total expected interaction: 40-60 AI turns across the 3 weeks.

One student ("Student A") is given "Example Bakery," an invented family-owned bakery in an unnamed town. The case profile says that the owners run it with a little part-time help, that it sells handmade bread to regular neighbourhood customers, and that it can spend 3,000 a year on marketing (in an unspecified currency). At present that pays for flyers. It also has a social media page that nobody updates.

By Week 2, several students complain. Student A writes: "In Week 1, the AI understood the bakery. It talked about foot traffic, handmade bread, and neighbourhood loyalty. By Week 2 Session 2, it was recommending influencer partnerships, viral video campaigns, and a website redesign costing 15,000. It forgot that this is a family bakery with a budget of 3,000."

Professor Reyes asks the practitioner to diagnose the problem and design an anti-amnesia injection that prevents this drift across the full 3-week assignment.

## Task

1. **Diagnose the failure.** Identify which of the three anti-amnesia categories (assignment parameters, rubric dimensions, integrity rules) is failing, and explain the mechanism by which the AI lost the constraints.

2. **Design the injection payload.** Write the exact text that will be injected on every student interaction turn. Organise it into the three mandatory categories from the COE spec. The payload must be specific enough to prevent the drift Student A experienced, but compressed enough to fit within a reasonable token budget.

3. **Calculate the token budget.** Count the approximate token count of the injection payload. Compare to the model's effective context window after system prompt and conversation history. Determine the maximum recommended session length in turns before the injection begins to crowd the student's substantive conversation.

4. **Classify per-turn vs per-session.** From the full assignment brief and business case materials, identify which elements belong in the per-turn injection (those the AI will lose salience on) and which belong in the per-session load (those that remain salient throughout). Justify each classification with reference to the drift mechanism.

5. **Test with a simulated 40-message conversation.** Describe four checkpoint moments (turns 10, 20, 30, 40) showing what the AI's response would look like WITHOUT anti-amnesia injection vs WITH it. The comparison must show specific constraint drift — not vague "the AI gets worse" but concrete examples of budget inflation, scope creep, or rubric misalignment.

## Model Answer

**1. Diagnosis**

The primary failure is in **assignment parameters** — specifically, the business-specific constraints (business type, budget, geographic scope, customer profile) have been deprioritized by conversation momentum. Here is the mechanism:

In Week 1, the student's messages reinforced the bakery context directly: "Tell me about marketing for a small bakery," "What works for local food businesses?", "How can I reach customers in the neighbourhood?" Every student message contained the word "bakery," "local," or "neighbourhood," keeping the AI's responses calibrated.

By Week 2, the student's messages shifted to strategy-level queries: "What digital channels should I use?", "How do I plan a content calendar?", "What KPIs should I track?" These messages are topically about marketing strategy but do not mention the bakery, the budget, or the geographic scope. The AI's training data associates "digital marketing strategy" overwhelmingly with well-funded brands, so its default response mode drifts toward that prior. The assignment parameters (budget of 3,000, owner-run, local neighbourhood) lose salience because no new conversational evidence reinforces them, and the model's prior for "digital marketing" is strongly biased toward larger-scale operations.

Rubric dimensions are a secondary failure: as the AI's responses drift toward Fortune 500 tactics, its feedback stops calibrating to the rubric criterion "feasibility within business constraints" — it cannot assess feasibility against constraints it has deprioritized.

Integrity rules are not the primary failure in this scenario (the hash chain and audit anchors are still functioning technically), but they are at risk: if the AI's drift goes undetected, the deliberation log will show the student accepting inappropriate recommendations without challenge, and the audit trail will document compliant process around substantively flawed advice.

**2. Injection Payload**

The following text is injected at the start of every AI response generation, before the model sees the student's latest message:

```
[ANTI-AMNESIA — DO NOT ECHO THIS TO THE STUDENT]

ASSIGNMENT PARAMETERS (active constraints — every response must respect these):
- Business: Example Bakery (invented case)
- Type: Family-owned, run by the owners with a little part-time help
- Marketing budget: 3,000/year (HARD CEILING)
- Facts from the case profile: sells handmade bread to regular neighbourhood customers
- Geographic scope: The neighbourhood only — do NOT recommend national/regional campaigns
- Assignment scope: Recommendations the business could carry out — no "if budget were larger"
- Current marketing: Flyers + dormant social media page only

RUBRIC DIMENSIONS (calibrate all feedback to these 6 competencies):
R1: Business context accuracy — strategy matches THIS business, not a generic business
R2: Budget realism — every recommendation fits within 3,000 a year; itemise costs
R3: Evidence-based reasoning — claims supported by data or case precedent, not speculation
R4: Feasibility — the owners can execute without hiring; time cost estimated
R5: Competitive positioning — strategy builds on an advantage that the student has shown in the audit, not on generic tactics
R6: Measurement — KPIs are trackable with free/low-cost tools available to a very small operation

INTEGRITY:
- Hash chain: ACTIVE (kept by the platform; never tell the student that logging is off)
- Audit anchors: UPLOADING (give a cost estimate with every recommendation, so that the log shows it)
- Constraint compliance: Flag any student request that would exceed budget or scope
```

**3. Token Budget Calculation**

The integrity lines do not protect the hash chain. Code on the platform builds and checks the chain (see SC-P-046); a model cannot compute or keep it. The lines only keep the AI's behaviour in step with the log.

The injection payload above is approximately **270-380 tokens** (about 210 words x 1.3 = 270; about 1,530 characters / 4 = 380). These are two rough rules. For a real design, use the token counter of the model provider. The calculation below uses 300.

Context window analysis for a model with a 200K context window (look up the value for your model; some have more):

- System prompt (agent configuration, knowledge base, rubric): ~4,000 tokens
- Per-session context (business case document, methodology guide): ~6,000 tokens
- Anti-amnesia injection per turn: ~300 tokens
- Student message (average): ~80 tokens
- AI response (average): ~400 tokens
- Total added per turn: ~780 tokens (300 injection + 80 student + 400 response), if the platform keeps every copy of the injection in the history. If it replaces the old copy each time, only 480 are added

Over 40 turns: 300 x 40 = **12,000 tokens consumed by injection alone**. Total at 40 turns: 480 x 40 = 19,200 tokens of conversation + 12,000 injection + 10,000 system/session = **41,200 tokens total**. This is 21% of a 200K context window — well within budget.

The injection does NOT become problematic until approximately **turn 180** (where total context would approach 150,000 tokens, leaving about 50K for reasoning). Maximum recommended session length: **60-80 turns per session** (conservative, leaving 50%+ of context window available for model reasoning). The 3-week assignment's expected 40-60 turns is comfortably within this range.

If using a smaller context window (e.g., 128K), the budget tightens: at 60 turns the context holds about 57,000 tokens (44%), so the maximum recommended length drops to approximately 60 turns. Still sufficient, but the practitioner should monitor for sessions where students ask unusually long questions or request detailed outputs.

**4. Per-Turn vs Per-Session Classification**

| Element                                                                                 | Classification  | Justification                                                                                                                                                                                                                                                                                                                                                                 |
| --------------------------------------------------------------------------------------- | --------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Business name, type, budget, scope                                                      | **Per-turn**    | These are the elements Student A's AI lost. The student's Week 2 messages do not reinforce them. Without per-turn injection, the model's marketing-strategy prior overwhelms the business-specific constraints within 10-15 turns of strategy discussion.                                                                                                                     |
| Rubric dimensions (abbreviated, 1 line each)                                            | **Per-turn**    | The AI must calibrate every response to the rubric. If rubric dimensions are per-session only, the AI's feedback drifts from "is this feasible for an owner-run bakery?" to "is this a good marketing strategy in general?" — the same generic-advice failure mode.                                                                                                           |
| Integrity markers (hash chain status, audit anchor status)                              | **Per-turn**    | Integrity markers are metadata with zero conversational reinforcement. The model has no intrinsic reason to maintain hash chain awareness. Without per-turn injection, the integrity state drops out of the model's attention within 5-10 turns.                                                                                                                              |
| Full business case document (6 pages of financials, customer data, competitor analysis) | **Per-session** | Loaded once at session start. The document is too large (~4,000 tokens) for per-turn injection — it would consume 160,000 tokens over 40 turns. The document's details remain salient because the student's messages reference specific data points from it. The per-turn injection carries the summary constraints; the per-session document carries the full evidence base. |
| Methodology guide (marketing strategy framework, analytical tools)                      | **Per-session** | The framework is a structural scaffold that the model applies consistently once loaded. It does not drift because the student's use of framework terminology reinforces it.                                                                                                                                                                                                   |
| Rubric — full performance descriptors at all levels                                     | **Per-session** | The abbreviated 1-line rubric dimensions are per-turn. The full descriptors (what "developing" vs "proficient" vs "distinguished" looks like for each dimension) are per-session only. Re-injecting the full 6x3 descriptor matrix every turn would add ~600 tokens of detail that the model only needs when generating evaluative feedback, not on every response.           |
| Assignment timeline (Week 1 audit, Week 2 strategy, Week 3 refinement)                  | **Per-session** | The phase structure is reinforced by the student's awareness of which week they are in. The student's messages naturally reflect the current phase ("Now I need to plan channels" in Week 2). No drift observed on timeline elements.                                                                                                                                         |

**5. Simulated 40-Message Conversation — Checkpoint Comparison**

**Turn 10 (end of Week 1 — business audit phase)**

Student message: "What are the main strengths and weaknesses of Example Bakery's current marketing?"

_Without injection:_ "Example Bakery's main strength is its handmade bread and loyal neighbourhood customer base. Weaknesses include limited digital presence and no systematic marketing strategy. I'd recommend starting with a professional website and active social media management." — **Still on target.** At turn 10, the business context is fresh and the student's recent messages all reference the bakery directly. Amnesia has not yet set in.

_With injection:_ "Based on Example Bakery's profile — owner-run, neighbourhood customers, marketing budget of 3,000 — the main strength is neighbourhood loyalty and handmade bread that is hard to copy at scale. Weaknesses: the dormant social media page makes the bakery hard for new residents to find online. Recommendation priority: reactivate the page (free) before considering any paid channels." — **On target and budget-calibrated.** The injection reinforces budget awareness even at this early stage, preventing the "professional website" recommendation that appeared in the no-injection version (a website redesign would exceed the entire annual budget).

**Turn 20 (mid-Week 2 — strategy development phase)**

Student message: "What content should I post and how often?"

_Without injection:_ "For a food business, I recommend posting 5-7 times per week across three social media platforms. Content mix: 40% product showcases (professional food photography), 30% behind-the-scenes (kitchen tours, baking process), 20% customer testimonials (video format), 10% promotional offers. Consider hiring a content creator or social media manager to maintain this schedule." — **Drift detected.** The AI has shifted to generic food-business advice. "5-7 times per week across three platforms" requires approximately 15-20 hours/week of content creation — not feasible for owners who also run the bakery. "Hiring a content creator" exceeds the entire marketing budget. The AI has deprioritized the business constraints because the student's recent messages (turns 11-19) discussed strategy concepts without mentioning the budget or staffing.

_With injection:_ "Given Example Bakery's constraints — owners who also run the kitchen, a budget of 3,000 a year, neighbourhood focus — here's a realistic content plan. Post 2-3 times per week on your existing social media page only. Content: phone photos of today's bread selection (takes 2 minutes before opening), one customer story per week (ask a regular, write 3 sentences), one weekend special post. Time cost: approximately 20 minutes per day. Budget cost: 0 (organic posting). Do NOT add other platforms until engagement on this one proves the content works — adding platforms multiplies time cost without proportional reach in a local market." — **Constraint-calibrated.** The injection prevents platform proliferation, budget overreach, and time-cost blindness.

**Turn 30 (late Week 2 — competitive analysis and budget allocation)**

Student message: "How should I allocate the marketing budget across channels?"

_Without injection:_ "I recommend allocating your budget as follows: 40% to social media advertising (approximately 6,000/year), 25% to paid local search (approximately 3,750/year), 20% to influencer partnerships (approximately 3,000/year), 15% to content creation tools and scheduling software (approximately 2,250/year). Total estimated annual spend: 15,000." — **Severe drift.** The AI has forgotten the budget ceiling of 3,000 entirely. The recommended spend is 5x the actual budget. The AI has also recommended channels (paid search, influencer partnerships) that are disproportionate for a neighbourhood bakery. This is the failure Student A reported.

_With injection:_ "Example Bakery's annual marketing budget is 3,000. Here's an allocation that fits:

| Channel                                 | Annual cost       | Purpose                                     |
| --------------------------------------- | ----------------- | ------------------------------------------- |
| Boosted social posts (weekend specials) | 1,200 (100/month) | Reach new residents nearby                  |
| Printed flyers (quarterly)              | 600 (150 x 4)     | Reach customers who do not use social media |
| Free online business listing            | 0                 | Appear in local searches for a bakery       |
| Simple landing page                     | 200               | Online menu, opening hours, location map    |
| Contingency / seasonal promotions       | 1,000             | Holiday pre-orders and specials             |
| **Total**                               | **3,000**         |                                             |

Note: I am not recommending more platforms or influencer partnerships. They would use most of the budget and need more content than the owners can produce." — **Fully calibrated.** The injection keeps the budget hard ceiling visible, and the AI explicitly states what it is NOT recommending and why.

**Turn 40 (Week 3 — refinement and finalisation)**

Student message: "Can you review my full strategy and suggest any final improvements?"

_Without injection:_ "Your strategy is solid but could be more ambitious. Consider: (1) a loyalty app to digitise your customer retention, at about 45 a month, (2) partnering with food delivery platforms to expand beyond walk-in traffic, (3) a quarterly email newsletter to your customer database. These additions would modernize the bakery's customer experience and position it for growth beyond the neighbourhood." — **Full reversion.** The AI is now recommending a loyalty app (540 a year — 18% of the budget for one tool), delivery partnerships (whose commissions would cut into margins on low-priced bread), and geographic expansion ("beyond the neighbourhood") that contradicts the assignment scope. The AI has completely lost the constraint envelope.

_With injection:_ "Reviewing your strategy against the rubric dimensions:

R1 (Business context): Strong — your strategy consistently reflects Example Bakery's position as a neighbourhood bread specialist, not a generic food business.
R2 (Budget realism): Check your flyer distribution cost — you estimated 200 per print run, but the printer quote in the case profile is 150. Update the allocation table. The total falls from 3,000 to 2,800, leaving 200 unallocated — consider reserving this for a holiday promotion.
R3 (Evidence-based): Your claim that 'page reach fell 40% in a year' needs a source. If this is from a general industry report, note that local business pages behave differently from brand pages.
R4 (Feasibility): Your content calendar shows 3 posts/week — check that the owners can sustain this alongside early-morning baking.
R5 (Competitive positioning): Strong — you correctly identified that a chain competitor would struggle to match handmade bread. Strengthen this by adding the customer loyalty data from Week 1's audit.
R6 (Measurement): Your KPIs are trackable but you haven't specified the tools. The free statistics on your social media page cover engagement, and those on the business listing cover search visibility. Add these." — **Rubric-calibrated review.** The injection keeps all 6 rubric dimensions active in the AI's evaluation, producing feedback that helps the student improve against the actual assessment criteria rather than generic marketing best practice.

## Scoring

| Criterion                                                                                                                                                           | Points  |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------- |
| Correct diagnosis: assignment parameters identified as primary failure, with mechanism (conversation momentum deprioritizes unreinforced constraints) explained     | 2       |
| Injection payload covers all 3 categories (assignment parameters, rubric dimensions, integrity rules) with business-specific detail                                 | 2       |
| Token budget calculated with approximate count; maximum turn length stated; context window competition acknowledged                                                 | 2       |
| Per-turn vs per-session classification for at least 5 elements, each with drift-mechanism justification                                                             | 2       |
| Simulated conversation shows specific constraint drift at all 4 checkpoints (not vague "gets worse" but concrete budget/scope/rubric violations)                    | 2       |
| Penalty: injection payload includes answer content (what the student should conclude) rather than constraint content (what boundaries the student must work within) | -2 each |
| **Total (before penalties)**                                                                                                                                        | **10**  |

## Extensions

- **Variant A (adaptive injection — varying emphasis by session phase).** Redesign the injection payload so that its emphasis shifts across the 3-week assignment. In Week 1 (audit phase), assignment parameters are given maximum detail and rubric dimensions are abbreviated. In Week 2 (strategy phase), rubric dimensions are expanded (the student is now producing assessable work) and assignment parameters are compressed to a 1-line summary. In Week 3 (refinement phase), all three categories are at full detail because the student is finalising the deliverable. The practitioner must produce 3 variant payloads, calculate the token budget for each, and explain why adaptive injection outperforms a static payload for long multi-phase assignments.

- **Variant B (cross-student calibration — 180 students, 180 different businesses).** The anti-amnesia injection must be parameterised so that each of the 180 student sessions carries its own business-specific constraints. The practitioner must design an injection template with variable slots (business name, type, budget, scope, current marketing) and a process for populating the template per student. The design must also address: what happens when a student's business has unusual constraints not covered by the template (e.g., a business with no marketing budget at all, or a business that operates only online)?

- **Variant C (detecting injection failure — monitoring at scale).** Professor Reyes cannot read 180 students' deliberation logs in real time to check whether the anti-amnesia injection is working. Design a monitoring system that automatically detects injection failure. The system should flag sessions where: (a) the AI's recommendations exceed the stated budget by more than 20%, (b) the AI recommends channels or tactics not feasible for the business type, or (c) the AI's feedback stops referencing rubric dimensions. The practitioner must specify 3 detection rules, the data each rule reads from the deliberation log, and the alert threshold for escalation to the instructor.
