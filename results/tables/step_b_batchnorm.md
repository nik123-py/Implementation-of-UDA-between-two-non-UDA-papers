# BatchNorm check: text loss on the same source training photos

| trained on | method | seed | training mode | evaluation mode | difference |
|---|---|---|---|---|---|
| EFNAST | source-only | 0 | 0.097 | 0.097 | -0.000 |
| EFNAST | source-only | 1 | 0.093 | 0.095 | 0.001 |
| EFNAST | source-only | 2 | 0.098 | 0.100 | 0.001 |
| EFNAST | DANN | 0 | 0.105 | 0.105 | -0.000 |
| EFNAST | DANN | 1 | 0.108 | 0.109 | 0.001 |
| EFNAST | DANN | 2 | 0.105 | 0.106 | 0.001 |
| POAST | source-only | 0 | 0.105 | 0.105 | -0.000 |
| POAST | source-only | 1 | 0.108 | 0.107 | -0.001 |
| POAST | source-only | 2 | 0.107 | 0.106 | -0.001 |
| POAST | DANN | 0 | 0.108 | 0.108 | -0.000 |
| POAST | DANN | 1 | 0.112 | 0.111 | -0.001 |
| POAST | DANN | 2 | 0.111 | 0.110 | -0.001 |
| EFNAST | source-only | mean | 0.096 ± 0.003 | 0.097 ± 0.002 | 0.001 ± 0.001 |
| EFNAST | DANN | mean | 0.106 ± 0.001 | 0.107 ± 0.002 | 0.001 ± 0.001 |
| POAST | source-only | mean | 0.107 ± 0.001 | 0.106 ± 0.001 | -0.001 ± 0.000 |
| POAST | DANN | mean | 0.110 ± 0.002 | 0.110 ± 0.002 | -0.001 ± 0.001 |

BCE + Dice, 94 photos per dataset, dropout off, no colour change, batches of 4. Difference = evaluation - training mode.
