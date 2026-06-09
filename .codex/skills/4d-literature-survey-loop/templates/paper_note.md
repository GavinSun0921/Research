# Paper Note: <Title>

> Status: 精读 / 泛读 / 只引用 / 暂不相关  
> Priority: High / Medium / Low  
> Last updated: YYYY-MM-DD  
> Evidence inspected: paper main text / appendix / supplementary / project page / code  
> Confidence notes: <verified facts, missing sources, unresolved ambiguity>

## 一、论文基本信息

| Field | Content |
|---|---|
| Title | |
| Authors | |
| Year / Venue | |
| Paper link | |
| Code link | not specified |
| Project page | not specified |
| Main task | |
| Input setting | |
| Output representation | |

## 二、问题设定

| Question | Answer | Evidence / location |
|---|---|---|
| 解决什么问题？ | | |
| Monocular / multi-view / RGB-D | | |
| Known camera poses required? | | |
| Depth prior | yes / no / optional / not specified / unclear | |
| Flow prior | yes / no / optional / not specified / unclear | |
| Mask / segmentation | yes / no / optional / not specified / unclear | |
| Track prior | yes / no / optional / not specified / unclear | |
| Foundation model features | yes / no / optional / not specified / unclear | |
| Per-scene optimization | yes / no / hybrid / unclear | |
| Novel-view synthesis | yes / no / unclear | |
| Novel-time synthesis | yes / no / unclear | |
| Arbitrary-time query | yes / no / limited / unclear | |

## 三、方法拆解

### 3.1 Pipeline

<按数据流解释：输入和 priors 如何进入系统，监督什么，如何得到最终 4D representation 与 rendering。>

### 3.2 Components

| Component | Mechanism | Evidence / location |
|---|---|---|
| Scene representation | | |
| Static/dynamic decomposition | | |
| Motion representation | | |
| Time representation | | |
| Deformation field / motion basis | | |
| Group motion / SE(3) / MLP / trajectory / canonical space / explicit trajectories | | |
| Densification / pruning | not specified | |
| Initialization | not specified | |
| External priors and usage | | |

### 3.3 Objectives

| Loss / regularizer | Formula or concrete role | Supervises what? | Weight / schedule |
|---|---|---|---|
| | | | not specified |

### 3.4 Key design choices

- Choice:
- Why it matters:
- Evidence:
- Potential weakness:

## 四、实验与指标

### 4.1 Protocol

| Field | Content | Evidence / location |
|---|---|---|
| Datasets | | |
| Train/test split | | |
| Novel-view evaluation | yes / no / unclear | |
| Novel-time evaluation | yes / no / unclear | |
| Full-frame or masked/foreground-only | | |
| Interpolation / extrapolation | | |
| Metrics | | |
| Baselines | | |
| Ablations | | |

### 4.2 Claim-to-evidence audit

| Author claim | Supporting experiment | Does evidence support it? | Caveat |
|---|---|---|---|
| | | yes / partial / no / unclear | |

### 4.3 Important quantitative results

> Only copy values with exact dataset, split, metric definition, and table/figure reference.

| Dataset / split / protocol | Metric | Method result | Relevant baseline | Source |
|---|---|---:|---:|---|
| | | | | |

## 五、与我的研究的关系

| Question | Direct judgment | Reason / implication |
|---|---|---|
| Can be Related Work? | yes / no / limited | |
| Can be a baseline? | direct / adapted / component-only / no | |
| Can inspire method design? | | |
| Biggest difference from my method | | |
| Weakens my novelty claim? | no / partial / strong / unclear | |
| Citation angle | | |
| Experiments/discussion I need to add | | |

### Fair baseline requirements

- Required inputs or preprocessing:
- Protocol adaptation:
- Expected fairness issue:

## 六、Claim-Risk Audit

| Potential claim | Risk | Existing evidence in this paper | Action for my paper |
|---|---|---|---|
| Track-driven | supported / partially threatened / strongly threatened / not assessable | | |
| Mask-free | supported / partially threatened / strongly threatened / not assessable | | |
| Continuous-time | supported / partially threatened / strongly threatened / not assessable | | |
| Arbitrary-time novel view synthesis | supported / partially threatened / strongly threatened / not assessable | | |
| Long-term consistency | supported / partially threatened / strongly threatened / not assessable | | |
| Sparse/irregular timestamp robustness | supported / partially threatened / strongly threatened / not assessable | | |

## 七、最终判断

- 阅读决策：精读 / 泛读 / 只引用 / 暂不相关
- 推荐阅读优先级：High / Medium / Low
- 推荐放入论文：Introduction / Related Work / Method Motivation / Experiment Baseline / Limitation / Future Work
- 一句话结论：

### 三个最值得记住的点

1.
2.
3.

### 三个需要警惕的点

1.
2.
3.

## Reusable Material

### Related Work 可复用素材

- Verified fact:
- Contrast sentence:
- Citation angle:

### Experiment / ablation ideas

- 

### Follow-up questions

- 
