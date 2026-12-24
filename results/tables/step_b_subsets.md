# Step B: target test F (%) per subset, IoU 0.5

| direction | subset | source-only | DANN | oracle |
|---|---|---|---|---|
| EFNAST to POAST | set1_own | 24.2 ± 1.2 | 25.4 ± 1.7 | 34.9 ± 0.3 |
| EFNAST to POAST | set2_mlt | 25.0 ± 0.6 | 23.5 ± 0.6 | 30.5 ± 1.4 |
| EFNAST to POAST | set3_totaltext | 19.5 ± 1.2 | 17.4 ± 1.2 | 45.8 ± 1.9 |
| POAST to EFNAST | Extra | 30.2 ± 6.9 | 24.4 ± 7.4 | 30.6 ± 5.3 |
| POAST to EFNAST | Fog | 8.3 ± 2.9 | 6.9 ± 1.8 | 27.1 ± 1.2 |
| POAST to EFNAST | NAST1 | 45.3 ± 3.2 | 43.5 ± 3.1 | 54.6 ± 4.0 |
| POAST to EFNAST | NAST2 | 36.4 ± 2.0 | 38.7 ± 1.3 | 54.5 ± 1.5 |
| POAST to EFNAST | NAST3 | 31.7 ± 1.7 | 32.8 ± 0.8 | 47.4 ± 2.6 |
| POAST to EFNAST | Other | 83.1 ± 10.7 | 71.1 ± 10.2 | 86.9 ± 4.0 |
| POAST to EFNAST | Rain | 1.7 ± 0.2 | 1.7 ± 0.3 | 15.6 ± 0.3 |

F per text (%) on the target test photos, scored per text with the box_eval rules. Not comparable with the pixel scores of the repository or with the amodal paper's 75.1 (project rules, trap 4).
Mean ± spread over seeds.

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
