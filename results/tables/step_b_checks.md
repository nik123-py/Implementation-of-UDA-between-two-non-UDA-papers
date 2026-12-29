# Step B: training checks (source data only)

**Note (29 Dec 2026):** the "levelled off" column looks only at the middle of training (best F at 40-50% of the steps against best F at 10-30%) and is no longer used. In the last 40% of the steps (the five validation rounds from 60% to 100%), validation F moves by only 0.6 to 2.8 points in all 12 runs.

| run | steps | final val F | best val F | train F | text loss first 10% | text loss last 10% | learned | gain at 40-50% | levelled off | domain loss last 10% | domain accuracy last 10% |
|---|---|---|---|---|---|---|---|---|---|---|---|
| stepb_efnast2poast_dann_seed0 | 21300 | 43.7 | 44.0 | 57.7 | 0.666 | 0.109 | True | -1.9 | True | 1.383 | 0.532 |
| stepb_efnast2poast_dann_seed1 | 21300 | 44.6 | 44.6 | 58.8 | 0.706 | 0.114 | True | 2.0 | False | 1.379 | 0.561 |
| stepb_efnast2poast_dann_seed2 | 21300 | 43.0 | 43.0 | 58.9 | 0.772 | 0.109 | True | -5.0 | True | 1.389 | 0.487 |
| stepb_poast2efnast_dann_seed0 | 21300 | 47.0 | 49.5 | 60.6 | 0.582 | 0.113 | True | 4.4 | False | 1.382 | 0.525 |
| stepb_poast2efnast_dann_seed1 | 21300 | 45.2 | 46.2 | 58.1 | 0.617 | 0.116 | True | 3.0 | False | 1.392 | 0.473 |
| stepb_poast2efnast_dann_seed2 | 21300 | 46.8 | 49.5 | 59.1 | 0.664 | 0.114 | True | 8.9 | False | 1.385 | 0.507 |
| stepb_efnast2poast_sourceonly_seed0 | 21300 | 43.4 | 44.4 | 60.2 | 0.667 | 0.102 | True | -1.4 | True | 0.864 | 0.793 |
| stepb_efnast2poast_sourceonly_seed1 | 21300 | 43.6 | 44.2 | 62.8 | 0.706 | 0.100 | True | 5.7 | False | 0.868 | 0.791 |
| stepb_efnast2poast_sourceonly_seed2 | 21300 | 42.7 | 42.7 | 61.4 | 0.776 | 0.102 | True | 0.8 | True | 0.901 | 0.781 |
| stepb_poast2efnast_sourceonly_seed0 | 21300 | 48.0 | 49.2 | 61.5 | 0.581 | 0.109 | True | 0.5 | True | 0.666 | 0.845 |
| stepb_poast2efnast_sourceonly_seed1 | 21300 | 44.3 | 48.3 | 58.1 | 0.616 | 0.112 | True | 5.4 | False | 0.713 | 0.832 |
| stepb_poast2efnast_sourceonly_seed2 | 21300 | 46.8 | 51.6 | 60.0 | 0.663 | 0.110 | True | 13.1 | False | 0.766 | 0.819 |

val F = source validation F (%), IoU 0.5; train F = F on 94 source training photos.
learned and levelled off: the rule of the project rules, Section 6, recomputed from log.csv.
Domain loss and accuracy: mean over the last 10% of steps. Guessing = 1.386 and 0.5.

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
