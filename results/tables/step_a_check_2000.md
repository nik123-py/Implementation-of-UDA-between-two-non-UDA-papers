# Step A check: the same table with 2,000-step runs (not the main result)

| direction | source-only | DANN | oracle | gap covered | A-distance source-only | A-distance DANN | source-only seeds | DANN seeds | oracle seeds |
|---|---|---|---|---|---|---|---|---|---|
| EFNAST to POAST | 93.5 ± 0.1 | 94.9 ± 0.3 | 97.7 ± 0.1 | 33.0% | 0.75 ± 0.09 | 0.15 ± 0.12 | 3 | 3 | 3 |
| POAST to EFNAST | 89.6 ± 0.7 | 91.1 ± 0.3 | 96.6 ± 0.3 | 21.9% | 0.63 ± 0.10 | 0.30 ± 0.07 | 3 | 3 | 3 |

Check only. Every run here has 2,000 steps, the step search's choice. The main results use 3,000 steps and are in step_a.md. The two sets are never mixed.
Balanced accuracy (%) on the target test patches. Mean ± spread over seeds.
Limitation: target box positions were used to cut the target patches (plan Section 4.1), so Step A is a controlled test, not a fully unsupervised result. Only text at least 8 pixels high is scored.

Built by 04_results.ipynb version 5 from these runs:
- stepa_efnast2poast_dann_seed0 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_efnast2poast_dann_seed1 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_efnast2poast_dann_seed2 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed0 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed1 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_efnast2poast_sourceonly_seed2 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed0 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed1 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_dann_seed2 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed0 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed1 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
- stepa_poast2efnast_sourceonly_seed2 in runs_stepa_2000 (notebook 02_step_a_patches v1, 2000 steps, test patches scored: all)
