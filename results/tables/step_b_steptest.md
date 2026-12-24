# Step B step test: 21,300 vs 32,000 steps (check only)

| training (seed 1) | val F at 21,300 | val F at 32,000 | gain | needed | passes | train F at 21,300 | train F at 32,000 |
|---|---|---|---|---|---|---|---|
| stepb_efnast2poast_sourceonly_seed1 | 43.6 | 45.3 | +1.7 | +2.0 | False | 62.8 | 70.3 |
| stepb_poast2efnast_sourceonly_seed1 | 44.3 | 46.1 | +1.8 | +2.0 | False | 58.1 | 63.8 |

Decision by the rule of 19 Dec 2026: keep 21,300 steps.
val F = source validation F (%), IoU 0.5. Target scores are not used for this decision.

Built by 04_results.ipynb version 5 from these runs:
- stepb_efnast2poast_sourceonly_seed1 in runs_stepb_32000 (notebook 03_step_b_detector v3, 32000 steps, finished 2026-12-19T08:36:14)
- stepb_poast2efnast_sourceonly_seed1 in runs_stepb_32000 (notebook 03_step_b_detector v3, 32000 steps, finished 2026-12-19T08:40:57)
- stepb_efnast2poast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:11:25)
- stepb_poast2efnast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:06:50)
