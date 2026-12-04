# C4 — Comparison Fairness and Cost Scope

## Shared experimental conditions

Unless stated otherwise, all methods use the same data partitions, task order, local epochs per round, optimizer, batch size, replay-buffer budget, and evaluation protocol. Global and personalized prediction paths are evaluated separately. Each baseline retains its own learning mechanism, so identical total algorithmic compute is not claimed.

## Shared-backbone capacity control

On RGB benchmarks, the original FedDCL uses a ViT-Base server. FedDCL-small replaces that server with ResNet-18, matching the shared-backbone capacity used by FedDual while retaining the FedDCL training and synthesis pipeline.

Representative submitted results are:

| Setting | Path | FedDCL-small | FedDual | FedDual advantage |
|:---|:---|---:|---:|---:|
| CIFAR-10, alpha = 1 | Global | 60.55 | 61.88 | 1.33 points |
| CIFAR-10, alpha = 1 | Local | 33.13 | 63.41 | 30.28 points |
| Office-31, alpha = 0.5 | Global | 40.15 | 78.34 | 38.19 points |
| Office-31, alpha = 0.5 | Local | 31.36 | 80.06 | 48.70 points |

Source: submitted Table 1 and Sec. 3.2. These controls address shared-server capacity; they do not imply that all methods have identical computational mechanisms.

## Submitted Table 4

| Method | Communication (GiB) | Storage (GiB) | Compute (PFLOPs) | Rounds |
|:---|---:|---:|---:|---:|
| FedDCL | 38.84 | 4.310 | 222.224 | 85 |
| FedDCL-small | 13.83 | 3.754 | 238.923 | 140 |
| FedDual | 47.870 | 0.908 | 55.367 | 115 |

The round values are the reported convergence/cost-accounting rounds, not a matched-round training protocol.

### Why no cross-method efficiency claim is made

- FedDCL compute combines analytical subtotals with prototype/diffusion GPU time converted at 20 TFLOP/s.
- FedDual counts convolution and matrix operators, including backward passes and repeated backbone forwards.
- FedDual excludes elementwise operations, optimization, aggregation, and evaluation.
- Communication sums five client–server links; storage denotes persistent state.

Because the estimation scopes differ, Table 4 will be labelled a **magnitude reference**. It will not be used to claim a cross-method efficiency advantage.

For FedDual specifically, the displayed per-round values are 240.648 TFLOPs for training and 240.807 TFLOPs for dual-view scoring. Submitted totals are reproduced as reported in Table 4; small differences from multiplying displayed per-round values reflect display precision.
