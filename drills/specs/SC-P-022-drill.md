---
drill_id: DR-SC-P-022
source_atom: SC-P-022
name: "Author rules for the weakest model in the deployment envelope, not the strongest — drill"
craft_area: behaviour, attend-how
practice_modality: case
difficulty: intermediate
time_box_minutes: 30
---

## How to drill it

Present the practitioner with a rule set of 15 rules and empirical ablation data for two models: Model A (strong, follows 8 of 15 natively) and Model B (weaker, follows 3 of 15 natively). Seven rules that Model A follows natively are violated, fully or in part, by Model B, including security-critical rules (SQL, password hashing, secrets). Two rules are the other way round. The practitioner must: (1) identify the 9 rules where the models diverge, (2) say for each which model needs the full text, (3) propose a variant architecture where Model A gets a compressed set and Model B gets the full set, and (4) explain why the security-critical rule must be kept at full verbosity for Model B even if it costs tokens, and name the check outside the model (hook, scanner, or CI job) that it needs for both models. Score on whether the practitioner defaults to the weakest model's needs rather than the strongest model's surplus.
