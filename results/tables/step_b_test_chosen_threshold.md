# Step B: target test scores (%) with the threshold chosen on source validation

| direction | IoU | method | threshold | P | R | F | old F (threshold 0.5) |
|---|---|---|---|---|---|---|---|
| EFNAST to POAST | 0.5 | source-only | 0.9 | 26.0 ± 0.9 | 18.8 ± 0.4 | 21.9 ± 0.6 | 23.6 ± 0.5 |
| EFNAST to POAST | 0.5 | DANN | 0.9 | 27.2 ± 2.0 | 18.8 ± 0.7 | 22.2 ± 1.1 | 23.3 ± 1.0 |
| EFNAST to POAST | 0.5 | oracle | 0.9 | 47.5 ± 0.1 | 34.6 ± 0.5 | 40.0 ± 0.4 | 35.4 ± 0.7 |
| EFNAST to POAST | 0.7 | source-only | 0.9 | 11.9 ± 0.9 | 8.6 ± 0.5 | 10.0 ± 0.6 | 10.5 ± 0.6 |
| EFNAST to POAST | 0.7 | DANN | 0.9 | 12.2 ± 0.9 | 8.4 ± 0.3 | 10.0 ± 0.5 | 10.0 ± 0.7 |
| EFNAST to POAST | 0.7 | oracle | 0.9 | 27.2 ± 0.4 | 19.8 ± 0.1 | 22.9 ± 0.1 | 16.9 ± 0.8 |
| POAST to EFNAST | 0.5 | source-only | 0.9 | 13.0 ± 1.3 | 27.2 ± 0.5 | 17.6 ± 1.3 | 16.1 ± 0.6 |
| POAST to EFNAST | 0.5 | DANN | 0.9 | 15.0 ± 1.8 | 26.5 ± 0.7 | 19.1 ± 1.5 | 18.3 ± 1.5 |
| POAST to EFNAST | 0.5 | oracle | 0.9 | 46.7 ± 0.4 | 39.6 ± 0.9 | 42.9 ± 0.7 | 40.6 ± 0.6 |
| POAST to EFNAST | 0.7 | source-only | 0.9 | 7.3 ± 0.6 | 15.2 ± 0.9 | 9.8 ± 0.7 | 7.1 ± 0.3 |
| POAST to EFNAST | 0.7 | DANN | 0.9 | 8.3 ± 0.8 | 14.8 ± 0.2 | 10.6 ± 0.6 | 8.0 ± 0.8 |
| POAST to EFNAST | 0.7 | oracle | 0.9 | 30.0 ± 0.6 | 25.4 ± 0.9 | 27.5 ± 0.7 | 21.5 ± 1.1 |

## Gap covered

| direction | IoU | chosen thresholds | old (threshold 0.5) |
|---|---|---|---|
| EFNAST to POAST | 0.5 | 2.1% | -2.6% |
| EFNAST to POAST | 0.7 | -0.2% | -7.5% |
| POAST to EFNAST | 0.5 | 6.1% | 8.8% |
| POAST to EFNAST | 0.7 | 4.5% | 6.1% |

Means over the seeds [0, 1, 2]. Scored on: test photos. The oracle uses the threshold of its own training dataset.
