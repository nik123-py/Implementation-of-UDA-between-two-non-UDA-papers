# Step B: target test F (%), main results

| direction | IoU | source-only | DANN | oracle | gap covered | A-distance source-only | A-distance DANN | source-only seeds | DANN seeds | oracle seeds |
|---|---|---|---|---|---|---|---|---|---|---|
| EFNAST to POAST | 0.5 | 23.6 ± 0.5 | 23.3 ± 1.0 | 35.4 ± 0.7 | -2.6% | 0.47 ± 0.29 | 0.56 ± 0.13 | 3 | 3 | 3 |
| EFNAST to POAST | 0.7 | 10.5 ± 0.6 | 10.0 ± 0.7 | 16.9 ± 0.8 | -7.5% | 0.47 ± 0.29 | 0.56 ± 0.13 | 3 | 3 | 3 |
| POAST to EFNAST | 0.5 | 16.1 ± 0.6 | 18.3 ± 1.5 | 40.6 ± 0.6 | 8.8% | 0.54 ± 0.09 | 0.37 ± 0.10 | 3 | 3 | 3 |
| POAST to EFNAST | 0.7 | 7.1 ± 0.3 | 8.0 ± 0.8 | 21.5 ± 1.1 | 6.1% | 0.54 ± 0.09 | 0.37 ± 0.10 | 3 | 3 | 3 |

F per text (%) on the target test photos, scored per text with the box_eval rules. Not comparable with the pixel scores of the repository or with the amodal paper's 75.1 (project rules, trap 4).
Mean ± spread (sample standard deviation) over seeds.
Gap covered = (DANN - source-only) / (oracle - source-only), from the means.
Steps: 21,300 for every run (100 epochs of EFNAST, as btp__1_.ipynb).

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
