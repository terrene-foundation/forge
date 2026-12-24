---
atom_id: SC-P-029
name: Run a post-publication gap check for recent literature
craft_layer: practitioner
destination: both
craft_areas: [attend-how]
applications: [COR]
spec_lineage:
  - CO §1 — Institutional Knowledge Thesis
  - COR § Layer 5 — GAP entry type (literature or argument gaps requiring attention)
  - COR § Layer 4 — /literature command (systematic field search)
journal_evidence:
  - path: terrene/foundation/workspaces/care-thesis/journal/0052-LITERATURE-part1-para1-post2020-gap-check.md
    polarity: POSITIVE
    quote: "Systematic search for post-2020 publications relevant to the 'What is the human for?' opening and the broader Part I argument."
practice_modality: drill
status: verified
---

## The move

After the initial literature search is complete and the argument is drafted, run a focused gap check for recent publications (about the last 3 years). The gap check is narrower than the initial search: it targets the specific claims in your draft and asks "has anyone published something that supports, contradicts, or supersedes this claim since I last looked?" The gap check produces four categories: MUST CITE (empirical evidence or framework precedent that a reviewer will expect), SHOULD CITE (strengthens the argument), MAY CITE (relevant but not essential), and DO NOT CITE (would reposition the paper in a way that dilutes the contribution). DO NOT CITE is never for evidence that contradicts a claim: that is always MUST CITE.

## When it fires

Two trigger conditions:

1. The initial literature search was conducted more than 3 months ago. Academic publishing produces new relevant papers continuously; a stale literature base is a reviewable gap.
2. A specific section makes a claim that depends on the absence of prior work (novelty claim, "first to formalize," "no existing paper addresses"). The gap check verifies that the absence is real as of the submission date.

## What it serves

CO §1 (Institutional Knowledge Thesis) requires that institutional knowledge be current. In research, the literature base is institutional knowledge that decays: new papers publish, preprints appear, working papers circulate. COR § Layer 5 defines a GAP journal entry type for "literature or argument gaps requiring attention." The post-publication gap check is the mechanism that produces GAP entries — it discovers gaps between the draft and the current state of the field.

## Evidence walkthrough

- **0052-LITERATURE-part1-para1-post2020-gap-check** (POSITIVE) — The entry documents a gap check for the CARE paper's opening section. 14 papers evaluated across 7 categories (AI-worker performance, organizational design, agency theory, algorithmic control, etc.). The check identified 3 critical gaps: Dell'Acqua et al. (2023) as must-cite empirical evidence (the entry records 758 BCG consultants using GPT-4 with +12.2% productivity and +40% quality inside the AI frontier, and -19pp performance outside it), Puranam (2021) as framework precedent (the entry notes that an AER reviewer will expect acknowledgment of the organization-design framing), and Humberd & Latham (2026) for differentiation. The entry also produced a DO NOT CITE recommendation: "Eloundou et al. 2023, Acemoglu 2024 should NOT be cited because they would position the paper as AI-and-labor rather than organizational economics." The DO NOT CITE category is as important as the MUST CITE category — it prevents positioning drift.

## How to drill it

The practitioner selects a section of their draft containing 3 specific claims. For each claim:

1. Define 3-4 search categories relevant to the claim (narrower than the initial search).
2. Search for papers published in the last 3 years that address the claim.
3. Classify each paper found as MUST CITE, SHOULD CITE, MAY CITE, or DO NOT CITE.
4. For DO NOT CITE papers, explain the positioning risk: what would citing this paper signal about your contribution?
5. Update the tier-ranked literature base from SC-P-025 with the new findings.

Scoring: number of genuine gaps found, quality of DO NOT CITE reasoning (is the positioning risk real?), and whether the gap check changed the practitioner's confidence in any claim.

## Common failure mode

The practitioner runs the gap check as "find more papers to cite" — a citation-padding exercise. The gap check is not about adding citations; it is about verifying that the field has not moved under your argument while you were writing. A gap check that finds nothing new is a valid result (the literature base is current). A gap check that adds 10 new citations is a warning sign — either the initial search was poor, or the field moved significantly and the argument may need revision, not just more citations.

## Related atoms

- SC-P-025 (tier-ranked literature search): the initial search; this atom maintains it.
- SC-P-026 (citation integrity audit): gap check finds papers; citation audit verifies they say what you think.
- SC-P-034 (overclaim prevention): the gap check is how you discover that your "first to formalize" claim is no longer true.
