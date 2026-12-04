# C5 — Runs, Training Budget, and Feature Groups

## Number of runs

Submitted Table 1 reports mean ± standard deviation over **3 independent seeds**. The submitted caption states mean ± standard deviation but omits the seed count; this response supplies that protocol clarification.

For example, on Grayscale with alpha = 0.5, FedDual reports:

- Local ACC: **91.53 ± 0.29**
- Global ACC: **89.93 ± 0.49**

The random, reservoir, and class-balanced controls in C2 are **new single-run experiments**. They are not part of the three-seed Table 1 results and have no standard deviations.

## Training protocol

| Item | Value |
|:---|:---|
| Optimizer | SGD |
| Learning rate | 0.01 |
| Batch size | 512 |
| Local epochs per round | 50 / 500 / 100 for Grayscale / CIFAR-10 / Office-31 |
| Buffer per client | 3,000 / 4,000 / 500 for Grayscale / CIFAR-10 / Office-31 |
| Loss weights | lambda_b = lambda_g = 1 |
| Main experiments | 5 fully participating clients |
| SAAF dimensions | d = 500, H = 10 for Grayscale; d = 512, H = 8 for RGB |
| Scalability study | K in {5, 20, 50}; participation r in {1.0, 0.7, 0.5} |
| CIFAR-10 cost comparison | 85 / 140 / 115 convergence rounds for FedDCL / FedDCL-small / FedDual |

The 85/140/115 values clarify the cost comparison and are not represented as matched total training compute.

## Feature groups are not semantic units

SAAF first projects each feature vector and then partitions the projected vector into H groups. Group-wise gates control information transfer, and a separate feature-wise gate controls the fused update. The submitted experiments do not establish that individual groups correspond to interpretable semantic concepts.

Accordingly, the response narrows the claim:

- Remove semantic interpretations from the abstract, section headings, figures, and discussion.
- Keep the supported claim that grouping and gating improve predictive performance.
- Do not use the ablations as evidence of semantic interpretability.

| Ablation on Grayscale, alpha = 0.5 | Delta Local ACC | Delta Global ACC |
|:---|---:|---:|
| One group instead of H groups | −3.65 points | −3.22 points |
| Remove adaptive gate | −3.51 points | −0.39 points |

Source: submitted Table 3 and Sec. 3.4. These results support structural utility only.
