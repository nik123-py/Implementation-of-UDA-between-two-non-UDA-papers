# Step A: target test balanced accuracy (%), main results

| direction | source-only | DANN | oracle | gap covered | A-distance source-only | A-distance DANN | source-only seeds | DANN seeds | oracle seeds |
|---|---|---|---|---|---|---|---|---|---|
| EFNAST to POAST | 93.4 ± 0.8 | 95.3 ± 0.3 | 97.8 ± 0.0 | 42.6% | 0.60 ± 0.13 | 0.25 ± 0.12 | 3 | 3 | 3 |
| POAST to EFNAST | 89.2 ± 0.1 | 91.6 ± 0.6 | 96.7 ± 0.1 | 32.1% | 0.74 ± 0.07 | 0.11 ± 0.09 | 3 | 3 | 3 |

Balanced accuracy (%) on the target test patches. Mean ± spread over seeds (blank with one seed).
Gap covered = (DANN - source-only) / (oracle - source-only).
Steps: 3,000 for every run (the step search chose 2,000; a rule fixed before any result was seen raises a choice under 3,000 to 3,000, project rules, Section 6).
Limitation: target box positions were used to cut the target patches (plan Section 4.1), so Step A is a controlled test, not a fully unsupervised result. Only text at least 8 pixels high is scored.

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
