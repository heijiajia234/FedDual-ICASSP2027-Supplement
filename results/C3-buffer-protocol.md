# C3 — Buffer Protocol at Task Transitions

This note clarifies the ordering in submitted Sec. 2.4. It does not introduce a new replay method or new experimental result.

## Protocol order

1. **Scores belong to the preceding stage.** Gradient-based scores accumulate over communication rounds within a stage using submitted Eq. 10.
2. **Existing entries are processed first.** At a task transition, existing buffer entries are ranked using their preceding-stage scores, and the lowest-scoring entries are evicted before new-stage admission.
3. **New examples arrive batch by batch.** Old and new examples are not jointly ranked to select a global top-Mk set.
4. **Residual overflow uses stage order.** If overflow remains during batch-wise admission, entries from earlier stages are removed first; ties are resolved by buffer order.
5. **Capacity and reset.** The buffer never holds more than Mk examples per client. Scores reset for the new stage, and no class-balance constraint is imposed.
6. **Eviction is final.** An example evicted at a transition is unavailable for later replay.

This ordering distinguishes the initial score-based processing of existing entries from the subsequent overflow rule applied while new batches arrive.

## Revision

The revised manuscript will present this sequence as pseudocode and make the capacity-allocation implementation explicit. The response does not claim class-balanced retention for FedDual; class balancing appears only as a separate new control in C2.
