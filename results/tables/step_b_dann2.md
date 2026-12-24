# Step B: two-level DANN (dann2)

## 1. Target test F (%), mean ± spread over seeds

| direction | IoU | source-only | DANN | dann2 | oracle | seeds |
|---|---|---|---|---|---|---|
| EFNAST to POAST | 0.5 | 23.6 ± 0.5 | 23.3 ± 1.0 | 23.1 ± 0.4 | 35.4 ± 0.7 | 3 / 3 / 3 / 3 |
| EFNAST to POAST | 0.7 | 10.5 ± 0.6 | 10.0 ± 0.7 | 10.0 ± 0.6 | 16.9 ± 0.8 | 3 / 3 / 3 / 3 |
| POAST to EFNAST | 0.5 | 16.1 ± 0.6 | 18.3 ± 1.5 | 18.1 ± 0.9 | 40.6 ± 0.6 | 3 / 3 / 3 / 3 |
| POAST to EFNAST | 0.7 | 7.1 ± 0.3 | 8.0 ± 0.8 | 8.4 ± 0.5 | 21.5 ± 1.1 | 3 / 3 / 3 / 3 |

## 2. Per seed, IoU 0.5

| direction | IoU | seed | source-only | DANN | dann2 | dann2 - DANN | dann2 - source-only |
|---|---|---|---|---|---|---|---|
| EFNAST to POAST | 0.5 | 0 | 24.1 | 23.4 | 23.2 | -0.1 | -0.9 |
| EFNAST to POAST | 0.5 | 1 | 23.4 | 24.2 | 23.5 | -0.7 | +0.1 |
| EFNAST to POAST | 0.5 | 2 | 23.2 | 22.2 | 22.7 | +0.5 | -0.5 |
| EFNAST to POAST | 0.5 | mean |  |  |  | -0.1 ± 0.6 | -0.4 ± 0.5 |
| POAST to EFNAST | 0.5 | 0 | 15.6 | 17.8 | 17.1 | -0.7 | +1.5 |
| POAST to EFNAST | 0.5 | 1 | 16.7 | 19.9 | 18.4 | -1.5 | +1.7 |
| POAST to EFNAST | 0.5 | 2 | 16.1 | 17.1 | 18.8 | +1.7 | +2.8 |
| POAST to EFNAST | 0.5 | mean |  |  |  | -0.2 ± 1.7 | +2.0 ± 0.7 |

## 3. Verdict (rule of the project rules, Section 6, fixed 21 Dec 2026 before any dann2 run)

| direction | seeds where dann2 > DANN | verdict |
|---|---|---|
| EFNAST to POAST | 1 of 3 | not better: dann2 is higher than DANN in 1 of 3 seeds |
| POAST to EFNAST | 1 of 3 | not better: dann2 is higher than DANN in 1 of 3 seeds |

## 4. Domain classifiers (last 10% of steps) and A-distance

| direction | method | fused map domain loss | fused map domain accuracy | layer2 domain loss | layer2 domain accuracy | A-distance | seeds |
|---|---|---|---|---|---|---|---|
| EFNAST to POAST | source-only | 0.877 ± 0.020 | 0.788 ± 0.006 |  |  | 0.47 ± 0.29 | 3 |
| EFNAST to POAST | DANN | 1.383 ± 0.005 | 0.527 ± 0.037 |  |  | 0.56 ± 0.13 | 3 |
| EFNAST to POAST | dann2 | 1.388 ± 0.004 | 0.491 ± 0.028 | 1.309 ± 0.002 | 0.617 ± 0.000 | 0.53 ± 0.33 | 3 |
| POAST to EFNAST | source-only | 0.715 ± 0.050 | 0.832 ± 0.013 |  |  | 0.54 ± 0.09 | 3 |
| POAST to EFNAST | DANN | 1.387 ± 0.005 | 0.502 ± 0.026 |  |  | 0.37 ± 0.10 | 3 |
| POAST to EFNAST | dann2 | 1.383 ± 0.001 | 0.522 ± 0.010 | 1.310 ± 0.002 | 0.613 ± 0.002 | 0.44 ± 0.02 | 3 |

F per text (%) on the target test photos, scored per text with the box_eval rules. Not comparable with the pixel scores of the repository or with the amodal paper's 75.1 (project rules, trap 4).
Mean ± spread (sample standard deviation) over seeds. Oracle: the source-only training on the target dataset, as in step_b.md.
Rule: dann2 counts as better than DANN in a direction only if it is higher in all 3 seeds at IoU 0.5 (values as saved in results.json). All 6 dann2 runs are reported.
Domain loss and accuracy: mean over the last 10% of steps, then over seeds. Guessing = 1.386 and 0.5. Only dann2 has the layer2 classifier. A-distance: fused-map features for every method.
dann2 runs: notebook 03 version 4; the other runs: version 3; the same settings (checked in Section 13).

Built by 04_results.ipynb version 5 from these runs:
- stepb_efnast2poast_dann2_seed0 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T11:15:09)
- stepb_efnast2poast_dann2_seed1 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T13:47:51)
- stepb_efnast2poast_dann2_seed2 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T16:33:06)
- stepb_efnast2poast_dann_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T11:50:59)
- stepb_efnast2poast_dann_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T17:41:37)
- stepb_efnast2poast_dann_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T20:55:49)
- stepb_efnast2poast_sourceonly_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T08:57:26)
- stepb_efnast2poast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:11:25)
- stepb_efnast2poast_sourceonly_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T18:35:40)
- stepb_poast2efnast_dann2_seed0 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T11:02:28)
- stepb_poast2efnast_dann2_seed1 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T14:12:57)
- stepb_poast2efnast_dann2_seed2 in runs (notebook 03_step_b_detector v4, 21300 steps, finished 2026-12-21T17:10:27)
- stepb_poast2efnast_dann_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T11:35:39)
- stepb_poast2efnast_dann_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T17:50:42)
- stepb_poast2efnast_dann_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T21:24:58)
- stepb_poast2efnast_sourceonly_seed0 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T08:52:21)
- stepb_poast2efnast_sourceonly_seed1 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-18T15:06:50)
- stepb_poast2efnast_sourceonly_seed2 in runs (notebook 03_step_b_detector v3, 21300 steps, finished 2026-12-20T18:21:02)
