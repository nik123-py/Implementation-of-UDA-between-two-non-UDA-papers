# Step B: target test F (%) per seed

| direction | IoU | seed | source-only | DANN | oracle | DANN - source-only |
|---|---|---|---|---|---|---|
| EFNAST to POAST | 0.5 | 0 | 24.1 | 23.4 | 35.9 | -0.8 |
| EFNAST to POAST | 0.5 | 1 | 23.4 | 24.2 | 34.6 | +0.8 |
| EFNAST to POAST | 0.5 | 2 | 23.2 | 22.2 | 35.8 | -1.0 |
| EFNAST to POAST | 0.5 | mean |  |  |  | -0.3 ± 1.0 |
| EFNAST to POAST | 0.7 | 0 | 11.2 | 10.1 | 17.0 | -1.1 |
| EFNAST to POAST | 0.7 | 1 | 10.1 | 10.7 | 16.0 | +0.6 |
| EFNAST to POAST | 0.7 | 2 | 10.3 | 9.3 | 17.6 | -1.0 |
| EFNAST to POAST | 0.7 | mean |  |  |  | -0.5 ± 0.9 |
| POAST to EFNAST | 0.5 | 0 | 15.6 | 17.8 | 41.3 | +2.2 |
| POAST to EFNAST | 0.5 | 1 | 16.7 | 19.9 | 40.2 | +3.2 |
| POAST to EFNAST | 0.5 | 2 | 16.1 | 17.1 | 40.4 | +1.0 |
| POAST to EFNAST | 0.5 | mean |  |  |  | +2.1 ± 1.1 |
| POAST to EFNAST | 0.7 | 0 | 7.4 | 8.1 | 22.3 | +0.7 |
| POAST to EFNAST | 0.7 | 1 | 7.1 | 8.7 | 21.9 | +1.6 |
| POAST to EFNAST | 0.7 | 2 | 6.8 | 7.2 | 20.2 | +0.3 |
| POAST to EFNAST | 0.7 | mean |  |  |  | +0.9 ± 0.6 |

F per text (%) on the target test photos, scored per text with the box_eval rules. Not comparable with the pixel scores of the repository or with the amodal paper's 75.1 (project rules, trap 4).
DANN - source-only is taken within each seed, then averaged (mean ± spread).

Built by 04_results.ipynb version 5 from these runs:
- stepb_efnast2poast_dann_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T11:50:59)
- stepb_efnast2poast_dann_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T17:41:37)
- stepb_efnast2poast_dann_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T20:55:49)
- stepb_efnast2poast_sourceonly_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T08:57:26)
- stepb_efnast2poast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:11:25)
- stepb_efnast2poast_sourceonly_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T18:35:40)
- stepb_poast2efnast_dann_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T11:35:39)
- stepb_poast2efnast_dann_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T17:50:42)
- stepb_poast2efnast_dann_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T21:24:58)
- stepb_poast2efnast_sourceonly_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T08:52:21)
- stepb_poast2efnast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:06:50)
- stepb_poast2efnast_sourceonly_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T18:21:02)
