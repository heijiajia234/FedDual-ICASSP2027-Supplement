# FedDual — Supporting Results for ICASSP 2027 Paper #12053

The response distinguishes three kinds of evidence:

- **Submitted results:** values transcribed from the submitted paper, with the original table or section identified.
- **New response experiments:** random, reservoir, and class-balanced replay controls; each was run once and reports final Local ACC and Global ACC.
- **Protocol clarifications:** three seeds for Table 1, local training epochs, shared comparison conditions, and the buffer-admission order.

## Response map

| Concern | Supporting evidence |
|:---|:---|
| C1 — FedMRL and Re-Fed | Mechanism-level differences and replay-controlled FedMRL+Dual comparisons in `results/C1-novelty.md`. |
| C2 — Simple replay controls | Random/reservoir/class-balanced results, single-view controls, limitations, and scoring cost in `results/C2-replay-controls.md`. |
| C3 — Buffer protocol | Transition ordering, score reset, overflow rule, and capacity constraint in `results/C3-buffer-protocol.md`. |
| C4 — Fairness and cost | Shared protocol conditions, R18-server controls, and the limited scope of Table 4 in `results/C4-fairness-and-cost.md`. |
| C5 — Runs, budget, and groups | Seed count, optimization settings, convergence-round clarification, and non-semantic feature groups in `results/C5-additional-analyses.md`. |

## Headline results

On Grayscale with Dirichlet alpha = 0.5, full SAAF, and a per-client buffer of 3,000:

| Method | Local ACC (%) | Global ACC (%) |
|:---|---:|---:|
| FedDual dual-view replay | 91.53 ± 0.29 | 89.93 ± 0.49 |
| Local-gradient only | 86.0 | 81.5 |
| Global-gradient only | 83.3 | 84.7 |
| Random replay | 87.3 | 86.2 |
| Reservoir replay | 87.7 | 86.5 |
| Class-balanced replay | 87.9 | 86.5 |

The difference to the best simple control (class-balanced replay, one run) is 91.53 − 87.9 = **3.63 percentage points**, the smallest of the three gaps. This is a descriptive comparison, not a significance result.

With replay retained, replacing SAAF by the FedMRL interface reduces Local ACC by **10.08**, **10.29**, and **5.74 points** on Grayscale (alpha = 0.5), CIFAR-10 (alpha = 1), and Office-31 (alpha = 0.5), respectively.

## Data files

| File | Contents |
|:---|:---|
| `data/replay_controls.csv` | Replay controls with run counts, uncertainty where available, and provenance. |
| `data/fusion_ablations.csv` | Submitted Table 3 fusion ablations. |
| `data/fedmrl_interface_controls.csv` | Absolute Local ACC values and replay-controlled FedMRL interface gaps. |
| `data/final_accuracy_table1.csv` | Final-stage transcription of submitted Table 1; not additional stage-wise results. |
| `data/cost_accounting.csv` | Submitted CIFAR-10 cost accounting and parameter counts. |

Only the three simple-replay controls are new response experiments. Earlier-draft sensitivity analyses are not used as evidence in this response.
