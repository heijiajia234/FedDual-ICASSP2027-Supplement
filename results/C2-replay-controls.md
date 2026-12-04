# C2 — Simple Replay Controls

Reviewers 01BB and 3281 requested random, reservoir, and class-balanced controls under the same architecture and buffer budget.

## Protocol

| Item | Value |
|:---|:---|
| Benchmark | Grayscale: MNIST + FashionMNIST + EMNIST |
| Task stream | 3 class-incremental stages, 10 classes per stage |
| Partition | Dirichlet alpha = 0.5 |
| Clients | 5 fully participating clients |
| Buffer | 3,000 samples per client |
| Fusion | Full SAAF in every row |
| Comparison | Only the replay-selection rule changes; architecture and budget are matched |
| New-control metrics | Final Local ACC and Global ACC |
| New-control runs | 1 run per control; no standard deviation |

## Results

| Method | Local ACC (%) | Global ACC (%) | Evidence |
|:---|---:|---:|:---|
| FedDual dual-view replay | 91.53 ± 0.29 | 89.93 ± 0.49 | Submitted Tables 1 and 3; 3 seeds |
| Local-gradient only | 86.0 | 81.5 | Submitted Table 3; run count not reported |
| Global-gradient only | 83.3 | 84.7 | Submitted Table 3; run count not reported |
| Random replay | 87.3 | 86.2 | New response experiment; 1 run |
| Reservoir replay | 87.7 | 86.5 | New response experiment; 1 run |
| Class-balanced replay | 87.9 | 86.5 | New response experiment; 1 run |

The best new simple control is class-balanced replay at 87.9. Its observed difference from the three-seed dual-view mean is **3.63 Local ACC points**.

## Interpretation and limitations

- The controls provide preliminary evidence that the dual-view scoring gain is not reproduced by the three tested simple selection rules in this setting.
- The comparison does **not** establish statistical significance or cross-benchmark generalization.
- New controls do not report standard deviations or average forgetting.
- The 3.63-point comparison uses a three-seed mean for FedDual and a single run for the new control; it should not be interpreted as an uncertainty-adjusted estimate.

## Scoring cost: separate CIFAR-10 analysis

These costs belong to submitted Sec. 3.5 and Table 4, not to the Grayscale experiment above.

| Quantity | Value |
|:---|---:|
| Training, forward + backward | 240.648 TFLOPs/round |
| Dual-view replay scoring | 240.807 TFLOPs/round |
| Reported training total over 115 rounds | 27.674 PFLOPs |
| Reported scoring total over 115 rounds | 27.693 PFLOPs |
| Reported combined total | 55.367 PFLOPs |

Scoring adds approximately one additional training-equivalent workload under the stated analytical counting scope. No efficiency advantage is claimed.
