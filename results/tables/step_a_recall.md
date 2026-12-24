# Step A: text and background recall (%) on the target test patches, main results

| direction | text recall source-only | text recall DANN | background recall source-only | background recall DANN | seeds |
|---|---|---|---|---|---|
| EFNAST to POAST | 89.4 ± 2.0 | 93.6 ± 1.1 | 97.4 ± 0.4 | 96.9 ± 0.6 | 3 |
| POAST to EFNAST | 83.7 ± 0.6 | 87.7 ± 2.0 | 94.7 ± 0.7 | 95.5 ± 1.0 | 3 |

Text recall = text patches called text; background recall = background patches called background. Mean ± spread over seeds.
Steps: 3,000 for every run (the step search chose 2,000; a rule fixed before any result was seen raises a choice under 3,000 to 3,000, project rules, Section 6).

Built by 04_results.ipynb version 5 from these runs:
- stepa_efnast2poast_dann_seed0 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_efnast2poast_dann_seed1 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_efnast2poast_dann_seed2 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed0 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed1 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed2 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed0 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed1 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed2 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed0 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed1 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed2 in runs (notebook 02_step_a_patches v1, 3000 steps, test patches scored: all)
