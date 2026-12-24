# Step A: flat blocks (%), POAST test patches and shortcut test, every seed, main results

| training | seed | POAST text with block | POAST text without block | POAST background | flips POAST | flips EFNAST |
|---|---|---|---|---|---|---|
| trained on EFNAST (source-only) | 0 | 91.3 | 90.7 | 97.3 | 0.3 | 0.1 |
| trained on EFNAST (source-only) | 1 | 90.4 | 90.0 | 97.0 | 0.2 | 0.3 |
| trained on EFNAST (source-only) | 2 | 86.5 | 87.4 | 97.9 | 0.2 | 0.1 |
| trained on EFNAST (source-only) | mean of 3 | 89.4 ± 2.6 | 89.4 ± 1.7 | 97.4 ± 0.4 | 0.2 ± 0.1 | 0.2 ± 0.1 |
| trained on POAST (source-only) | 0 | 99.8 | 97.0 | 97.6 | 26.2 | 30.5 |
| trained on POAST (source-only) | 1 | 99.6 | 96.9 | 97.8 | 12.0 | 18.5 |
| trained on POAST (source-only) | 2 | 99.5 | 96.3 | 98.2 | 29.7 | 35.7 |
| trained on POAST (source-only) | mean of 3 | 99.6 ± 0.2 | 96.7 ± 0.4 | 97.9 ± 0.3 | 22.6 ± 9.4 | 28.2 ± 8.8 |
| DANN EFNAST to POAST | 0 | 95.9 | 93.8 | 96.3 | 0.3 | 0.3 |
| DANN EFNAST to POAST | 1 | 95.3 | 93.3 | 97.1 | 0.7 | 1.2 |
| DANN EFNAST to POAST | 2 | 92.8 | 92.2 | 97.4 | 0.1 | 0.1 |
| DANN EFNAST to POAST | mean of 3 | 94.7 ± 1.6 | 93.1 ± 0.8 | 96.9 ± 0.6 | 0.4 ± 0.3 | 0.5 ± 0.6 |
| DANN POAST to EFNAST | 0 | 98.6 | 95.2 | 98.4 | 4.9 | 9.3 |
| DANN POAST to EFNAST | 1 | 99.3 | 96.9 | 97.4 | 16.4 | 16.8 |
| DANN POAST to EFNAST | 2 | 98.8 | 95.9 | 98.3 | 11.4 | 16.4 |
| DANN POAST to EFNAST | mean of 3 | 98.9 ± 0.4 | 96.0 ± 0.9 | 98.0 ± 0.6 | 10.9 ± 5.8 | 14.2 ± 4.3 |

Share (%) of text called text, background called background, and background flipped to text after pasting one block in the photo's average colour. One row per seed, then mean ± spread.
A text patch has a block if at least 1% of it is block (detector in 02, Section 4). Blocks under 100 pixels are missed, so 'without block' still contains some.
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
