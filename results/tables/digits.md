# Digits: target test accuracy (%)

| direction | source-only | DANN | oracle | gap covered | A-distance source-only | A-distance DANN | source-only seeds | DANN seeds | oracle seeds |
|---|---|---|---|---|---|---|---|---|---|
| MNIST to SVHN | 32.4 ± 0.9 | 44.3 ± 1.8 | 91.3 ± 0.1 | 20.3% | 1.85 ± 0.06 | 1.22 ± 0.06 | 3 | 3 | 3 |
| SVHN to MNIST | 73.5 ± 2.0 | 82.2 ± 0.8 | 99.0 ± 0.1 | 34.4% | 1.62 ± 0.15 | 0.63 ± 0.13 | 3 | 3 | 3 |

Mean ± spread over seeds (spread blank with one seed). Gap covered = (DANN - source-only) / (oracle - source-only).
Built by 04_results.ipynb version 5 from these runs:
- digits_mnist2svhn_dann_seed0 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_mnist2svhn_dann_seed1 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_mnist2svhn_dann_seed2 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_mnist2svhn_sourceonly_seed0 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_mnist2svhn_sourceonly_seed1 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_mnist2svhn_sourceonly_seed2 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_dann_seed0 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_dann_seed1 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_dann_seed2 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_sourceonly_seed0 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_sourceonly_seed1 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
- digits_svhn2mnist_sourceonly_seed2 (notebook 01_dann_digits v1, 10000 steps, test images scored: all)
