# 4D Reconstruction Method Comparison Table

> Last updated: YYYY-MM-DD  
> Scope / research question:  
> Inclusion criteria:  
> Controlled values: use `yes`, `no`, `partial`, `optional`, `not specified`, or `unclear` where applicable.  
> Fairness rule: do not directly rank results across incompatible inputs, datasets, splits, or evaluation protocols.

## Core Matrix

| Method | Year | Venue | Task | Input | Camera pose | Depth prior | Track prior | Flow prior | Mask / segmentation | Static-dynamic decomposition | Scene representation | Motion representation | Time representation | Continuous-time | Arbitrary-time query | Novel-view eval | Novel-time eval | Datasets | Metrics | Code available | Main strength | Main limitation | Relation to my work |
|---|---:|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | | | | | | | | | | | |

## Recommended Extended Fields

Add these columns or a companion table when the research question requires them:

| Method | Per-scene / generalizable | Canonical space | Group / basis motion | Residual motion | Explicit trajectories | Foundation-model prior | Required preprocessing | Sparse timestamps tested | Irregular timestamps tested | Full-frame evaluation | Interpolation / extrapolation | License / reproducibility | Evidence links |
|---|---|---|---|---|---|---|---|---|---|---|---|---|---|
| | | | | | | | | | | | | | |

## Field Interpretation

- **Track prior**: state whether tracks are used for initialization, supervision, grouping, correspondence, evaluation, or the primary motion representation.
- **Continuous-time**: require an explicit query mechanism over real-valued time; discrete per-frame embeddings alone are `no` or `unclear`.
- **Arbitrary-time query**: distinguish representational capability from actual held-out-time evaluation.
- **Novel-time eval**: record whether timestamps are withheld during training and whether the evaluation is interpolation or extrapolation.
- **Mask / segmentation**: include masks used in preprocessing, loss computation, decomposition, and evaluation.
- **Relation to my work**: use `direct baseline`, `adapted baseline`, `component ablation`, `related work`, or `weakly related`, followed by a short reason.

## Protocol Compatibility Matrix

| Pair / comparison | Same input assumptions? | Same priors? | Same split? | Same view/time protocol? | Directly comparable? | Required caveat |
|---|---|---|---|---|---|---|
| | | | | | yes / no / partial | |

## Comparison Summary

### Strongest direct baselines

- 

### Closest novelty threats

- 

### Missing experiments revealed by the matrix

- 

### Claims that require narrower wording

- 
