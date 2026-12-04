# C1 — Distinction from FedMRL and Re-Fed

## FedMRL: feature interface

FedMRL [18] splices the generalized and personalized representations extracted by the shared and local models, maps the spliced representation through a lightweight personalized projector, and uses the fused representation for Matryoshka representation learning.

SAAF instead performs bidirectional grouped interactions between the two branches. Group-wise gates control group transfers, a feature-wise gate controls the fused update, and output maps preserve each receiving branch's native feature dimension (submitted Eqs. 1–5).

The submitted `FedMRL+Dual` control retains FedDual's dual-view replay and replaces only SAAF with the FedMRL interface. It therefore isolates the feature-interface contribution under a fixed replay mechanism.

| Setting | FedMRL+Dual Local ACC | FedDual Local ACC | Difference |
|:---|---:|---:|---:|
| Grayscale, alpha = 0.5 | 81.45 ± 0.56 | 91.53 ± 0.29 | 10.08 points |
| CIFAR-10, alpha = 1 | 53.12 ± 2.18 | 63.41 ± 0.74 | 10.29 points |
| Office-31, alpha = 0.5 | 74.32 ± 0.87 | 80.06 ± 0.41 | 5.74 points |

Source: submitted Table 1 and Secs. 3.1–3.2. The differences are percentage-point subtractions, not relative improvements.

Additional fusion controls in submitted Table 3 show that a parameter-matched MLP trails full FedDual by 4.59 Local ACC points, using one group trails by 3.65 points, and removing the adaptive gate trails by 3.51 points.

## Re-Fed: replay-importance computation

Re-Fed [9] introduces an auxiliary personalized informative model (PIM). The PIM is trained on previous local samples with regularization toward the distributed global model. Per-sample squared gradient norms are accumulated during PIM updates with early-training emphasis, and high-scoring samples are cached for replay.

FedDual does not train a PIM. It computes two branch-specific scores for the heterogeneous local and shared backbones:

1. Each score uses the corresponding branch's fused prediction loss (submitted Eqs. 7–8).
2. The opposite branch is detached through the stop-gradient operator.
3. Each view is normalized separately using mini-batch 5th and 95th percentiles (Eq. 9).
4. The equally weighted views accumulate with a 1/(r + 1) round weight, and scores reset at the next stage (Eq. 10).

The distinction is therefore not merely the use of gradients or early emphasis, both of which are present in Re-Fed. It is the use of two separately normalized, branch-specific fused-loss scores for model-heterogeneous dual branches without an auxiliary PIM.

## Revision

The introduction will state these interface and replay-scoring differences explicitly and avoid presenting known components alone as the novelty.
