# DANN between two non-UDA text detection datasets: EFNAST and POAST

Domain-Adversarial Training of Neural Networks (DANN) implemented between the datasets of two papers that do not use domain adaptation, in both directions. Research internship work by Nikhilesh Sharma under Dr. Tanima Dutta, IIT (BHU) Varanasi. Datasets and detector code by Dr. Aishwarya Soni.

- **EFNAST**: scene text that is faint because of fog, rain, blur or low light (SESANet paper).
- **POAST**: roadside text that is partly hidden (amodal text detection).

For each direction we train on labelled source photos and unlabelled target photos, and report **source-only** (no adaptation), **DANN**, and an **oracle** trained on the target's own labels.

## Results

Scores on the target test photos, mean ± standard deviation of 3 seeds.

| Experiment | Direction | Source-only | DANN | Oracle | Gap covered |
|---|---|---|---|---|---|
| Digits, accuracy (%) | MNIST → SVHN | 32.4 ± 0.9 | **44.3 ± 1.8** | 91.3 ± 0.1 | 20.3% |
| | SVHN → MNIST | 73.5 ± 2.0 | **82.2 ± 0.8** | 99.0 ± 0.1 | 34.4% |
| Text patches, balanced accuracy (%) | EFNAST → POAST | 93.4 ± 0.8 | **95.3 ± 0.3** | 97.8 ± 0.0 | 42.6% |
| | POAST → EFNAST | 89.2 ± 0.1 | **91.6 ± 0.6** | 96.7 ± 0.1 | 32.1% |
| Full detector, F at IoU 0.5 (%) | EFNAST → POAST | 23.6 ± 0.5 | 23.3 ± 1.0 | 35.4 ± 0.7 | -2.6% |
| | POAST → EFNAST | 16.1 ± 0.6 | **18.3 ± 1.5** | 40.6 ± 0.6 | 8.8% |

Gap covered = (DANN - source-only) / (oracle - source-only).

![Main results](results/figures/main_results.png)

- On text patches DANN improves both directions.
- In the full detector DANN improves POAST → EFNAST in all 3 seeds. The gain comes from fewer wrong boxes, not from more words found. EFNAST → POAST shows no clear effect.
- A variant with a second domain classifier on an earlier layer (two-level DANN) was not better (23.1 ± 0.4 and 18.1 ± 0.9).

![Boxes drawn](results/figures/box_counts.png)

### Check with another pixel threshold

A pixel counts as text if its probability is above a threshold. All results above use 0.5, and **0.5 stays the main result**. As a check, notebook 06 tried 0.5, 0.6, 0.7, 0.8 and 0.9 on source validation photos only. The rule, fixed before the run, chose 0.9 for both training datasets. The target test photos were then scored once with it. F at IoU 0.5 (%), mean ± standard deviation of 3 seeds:

| Direction | Threshold | Source-only | DANN | Oracle |
|---|---|---|---|---|
| EFNAST → POAST | 0.5 (main result) | 23.6 ± 0.5 | 23.3 ± 1.0 | 35.4 ± 0.7 |
| EFNAST → POAST | 0.9 | 21.9 ± 0.6 | 22.2 ± 1.1 | 40.0 ± 0.4 |
| POAST → EFNAST | 0.5 (main result) | 16.1 ± 0.6 | 18.3 ± 1.5 | 40.6 ± 0.6 |
| POAST → EFNAST | 0.9 | 17.6 ± 1.3 | 19.1 ± 1.5 | 42.9 ± 0.7 |

The picture stays the same: POAST → EFNAST is higher with DANN in all 3 seeds, EFNAST → POAST shows no clear effect. Precision, recall and IoU 0.7 are in [step_b_test_chosen_threshold.md](results/tables/step_b_test_chosen_threshold.md).

The stored BatchNorm averages are not a problem: on the same source training photos, the text loss in evaluation mode differs from the loss in training mode by at most 1.3% in all 12 runs ([step_b_batchnorm.md](results/tables/step_b_batchnorm.md)). The source validation scores for all five thresholds are in [step_b_thresholds.md](results/tables/step_b_thresholds.md).

### Training curves
Full detector: source validation F, domain loss and domain accuracy (blue: source-only, orange: DANN).
![Full detector curves](results/figures/step_b_curves.png)

Text patches: training curves and t-SNE of the features.
![Patch curves](results/figures/step_a_curves.png)
![Patch t-SNE](results/figures/step_a_tsne.png)

Digits and two-level DANN:
![Digits curves](results/figures/digits_curves.png)
![Two-level DANN curves](results/figures/step_b_dann2_curves.png)

## Method

A domain classifier tries to tell source features from target features. It is connected through a gradient reversal layer, which does nothing in the forward pass and multiplies the gradient by -λ in the backward pass.

- Total loss: `L = L_text + 0.1 * L_domain`, with `λ(p) = 2 / (1 + exp(-10 p)) - 1` over the training progress p.
- In the full detector the domain classifier reads the map after cross-attention (256 × 40 × 40).
- Source-only uses the same code with λ = 0.

We ran two different DANN experiments in the full detector. Photos, split, steps (21,300), seeds (0, 1, 2) and scoring are the same in both.

| | Normal DANN | Two-level DANN |
|---|---|---|
| Role | main experiment | second experiment |
| Name in the runs | `dann` | `dann2` |
| Domain classifiers | 1: fused map (256 × 40 × 40) | 2: fused map and ResNet `layer2` (128 × 80 × 80) |
| Loss | `L_text + 0.1 * L_domain` | `L_text + 0.1 * L_domain1 + 0.1 * L_domain2` |
| F at IoU 0.5, EFNAST → POAST | 23.3 ± 1.0 | 23.1 ± 0.4 |
| F at IoU 0.5, POAST → EFNAST | 18.3 ± 1.5 | 18.1 ± 0.9 |

In both, target photos stop before the FPN and the head, so they never touch the BatchNorm averages there. Target training photos are used as images only, and the target test labels only for the final score.

### Experiment 1: normal DANN

System architecture:

![System architecture of normal DANN](docs/architecture_dann.png)

Data flow:

![Data flow of normal DANN](docs/dataflow_dann.png)

### Experiment 2: two-level DANN

System architecture (the added branch is in the dashed frame):

![System architecture of two-level DANN](docs/architecture_dann2.png)

Data flow:

![Data flow of two-level DANN](docs/dataflow_dann2.png)

Two-level DANN was higher than normal DANN in only 1 of 3 seeds in each direction, so it does not count as better. Details: [step_b_dann2.md](results/tables/step_b_dann2.md).

## Notebooks

| Notebook | What it does | Where it ran |
|---|---|---|
| `01_dann_digits.ipynb` | DANN on MNIST and SVHN, a check on a known pair | Kaggle T4 |
| `02_step_a_patches.ipynb` | Step A: text patches of EFNAST and POAST | Kaggle T4 |
| `03_step_b_detector.ipynb` | Step B: DANN and two-level DANN inside the detector | Kaggle T4 x2 |
| `04_results.ipynb` | builds every table and figure from the saved runs; saved **with its output** | laptop |
| `06_check_detector.ipynb` | check of the 12 finished detectors, no training: BatchNorm, pixel threshold, missed words | Kaggle T4 |

`notebooks/executed/` holds the notebooks as they ran on Kaggle, with their logs, checks and scores. Pictures that show dataset photos are removed. The clean notebooks 01 to 03 and 06 have no output. The result files of every run are in `results/runs/<run name>/`: `config.yaml` (settings), `log.csv` (every training step), `results.json` (scores) and `curves.png`.

| Executed notebook | What it ran |
|---|---|
| `01_dann_digits_seed0.ipynb` | digits, seed 0 |
| `01_dann_digits_seeds1-2.ipynb` | digits, seeds 1 and 2 |
| `02_step_a_3000.ipynb` | all 12 Step A runs |
| `03_step_b_sourceonly_seed0.ipynb` | Step B, source-only, seed 0 |
| `03_step_b_dann_seed0.ipynb` | Step B, DANN, seed 0 |
| `03_step_b_seed1.ipynb` | Step B, source-only and DANN, seed 1 |
| `03_step_b_seed2.ipynb` | Step B, source-only and DANN, seed 2 |
| `03_step_b_dann2.ipynb` | Step B, two-level DANN, seeds 0 to 2 |

References to 'project rules' or 'plan' in the notebooks and tables point to internal notes (rules and settings fixed before the runs), which are not included.

## Limitations

- Three seeds show whether an effect repeats, but are too few for a strong statistical claim.
- For text patches, the target's word positions were used to cut the patches, so it is a controlled test and not a fully unsupervised result.
- Detector scores are per word after resizing to 640 × 640 and cannot be compared with pixel-level scores.

## Data and credits

The datasets are not included here; ask the authors for access. Detector: [AmodalTextDetection](https://github.com/STL1-coder/AmodalTextDetection) (commit 4bc2d27), not copied into this repository. Method: Y. Ganin et al., *Domain-Adversarial Training of Neural Networks*, JMLR 2016. Reference implementation: [reshalfahsi/domain-adaptation](https://github.com/reshalfahsi/domain-adaptation).
