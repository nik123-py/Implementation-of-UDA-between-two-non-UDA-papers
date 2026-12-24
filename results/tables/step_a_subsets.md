# Step A: balanced accuracy (%) per target subset, main results

| direction | subset | source-only | DANN | oracle |
|---|---|---|---|---|
| EFNAST to POAST | set1_own | 93.4 ± 0.7 | 94.1 ± 0.4 | 96.6 ± 0.1 |
| EFNAST to POAST | set2_mlt | 95.0 ± 0.2 | 96.3 ± 0.1 | 98.6 ± 0.1 |
| EFNAST to POAST | set3_totaltext | 90.0 ± 2.4 | 95.9 ± 1.0 | 98.9 ± 0.1 |
| POAST to EFNAST | Extra | 93.3 ± 0.0 | 95.6 ± 1.9 | 92.2 ± 3.8 |
| POAST to EFNAST | Fog | 83.3 ± 1.2 | 87.5 ± 1.3 | 95.7 ± 0.2 |
| POAST to EFNAST | NAST1 | 98.7 ± 0.3 | 98.9 ± 0.0 | 98.5 ± 0.3 |
| POAST to EFNAST | NAST2 | 96.8 ± 0.1 | 97.1 ± 0.1 | 98.4 ± 0.3 |
| POAST to EFNAST | NAST3 | 98.3 ± 0.3 | 98.5 ± 0.2 | 98.1 ± 0.1 |
| POAST to EFNAST | Other | 91.7 ± 0.0 | 93.5 ± 1.6 | 91.7 ± 0.0 |
| POAST to EFNAST | Rain | 71.0 ± 1.1 | 77.7 ± 1.6 | 94.1 ± 0.1 |

Balanced accuracy (%) on the target test patches of each subset. Mean ± spread over seeds.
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
