---
name: 4d-literature-survey-loop
description: "长期精读、整理、比较并追踪 3D/4D reconstruction、dynamic Gaussian splatting、neural rendering、tracking/depth/foundation-model priors 等论文，服务基于 Gaussian Splatting 的 per-scene dynamic 4D reconstruction 研究。Use when the user asks to read or summarize a relevant paper; update a literature survey, related-work bank, paper matrix, or comparison table; judge whether a paper is related work, a baseline, or an ablation target; analyze input/output, representation, motion/time modeling, losses, priors, evaluation, metrics, or limitations; audit track-driven, mask-free, continuous-time, arbitrary-time, long-term consistency, or sparse/irregular-timestamp novelty claims; or run a focused survey around these topics."
user-invocable: true
---

# 4D Literature Survey Loop

## Purpose

Build a cumulative, evidence-grounded literature workflow for a PhD project on per-scene dynamic 4D reconstruction with Gaussian-based representations. Focus especially on:

- monocular video with known camera poses
- depth priors and long-term point tracks
- track-driven and preferably mask-free motion learning
- soft motion-basis assignment plus residual per-Gaussian motion
- continuous-time and arbitrary-time queries
- sparse or irregular timestamp training
- full-frame, novel-view, and novel-time evaluation

Do not reduce a paper to a generic abstract summary. Extract reusable evidence for method design, Related Work, baseline selection, experiment planning, and novelty-risk assessment.

## Evidence Rules

1. Read the full paper or supplied PDF whenever available. Use the abstract only for initial triage, never as the sole basis for a detailed note.
2. Ground method and experiment claims in the paper's main text, figures, tables, appendix, and supplementary material. Distinguish author claims from your interpretation.
3. Never invent titles, authors, venues, years, links, implementation details, datasets, metrics, or numbers.
4. Mark absent information as `not specified`; mark ambiguous information as `unclear`. Explain the ambiguity briefly when it affects a conclusion.
5. For current facts such as acceptance status, venue updates, released code, project pages, or repository activity, verify online when tools are available and cite the source. Otherwise explicitly state that online verification is required.
6. Keep exact quantitative results tied to the correct dataset, split, protocol, and table. Do not compare numbers across incompatible protocols as if they were directly comparable.
7. Write mainly in Chinese while retaining paper titles, method names, metrics, datasets, and technical terms in English.
8. Be concrete about mechanisms and evidence. Avoid empty assessments such as "有启发" without stating what is reusable and what is incompatible.
9. State directly why a weakly related paper is weakly related.
10. Do not modify the user's manuscript text unless explicitly requested.

## Workflow

### 1. Classify the request

Choose one or more modes:

- **Single-paper deep read**: use [./templates/paper_note.md](./templates/paper_note.md).
- **Focused survey or multi-paper comparison**: use [./templates/comparison_table_schema.md](./templates/comparison_table_schema.md) and identify protocol incompatibilities.
- **Survey-round update**: use [./templates/survey_round_log.md](./templates/survey_round_log.md).
- **Related Work accumulation**: use [./templates/related_work_bank.md](./templates/related_work_bank.md).
- **Research-gap and claim tracking**: use [./templates/open_questions.md](./templates/open_questions.md).

For a paper supplied as a PDF, inspect the original paper before external summaries. For a paper named without source material, locate the authoritative paper/project source when browsing is available.

### 2. Establish source confidence

Record which sources were actually inspected:

- paper main text
- appendix or supplementary
- official project page
- official code repository
- later venue or acceptance record

Label conclusions based only on incomplete evidence as provisional. Separate verified facts, author claims, and your inference.

### 3. Produce the fixed seven-part paper analysis

For every paper-reading request, output all sections below, including for a broad read. Use `not specified` or `unclear` rather than omitting a field.

#### 一、论文基本信息

- Title
- Authors
- Year / Venue
- Paper link
- Code link if available
- Project page if available
- Main task
- Input setting
- Output representation

#### 二、问题设定

- 这篇论文解决什么问题？
- 是 monocular、multi-view 还是 RGB-D？
- 是否需要 known camera poses？
- 是否使用 depth、flow、mask、segmentation、tracks、foundation model features？
- 是否是 per-scene optimization？
- 是否支持 novel view synthesis？
- 是否支持 novel time synthesis？
- 是否支持 arbitrary-time query？

#### 三、方法拆解

- Scene representation
- Static/dynamic decomposition
- Motion representation
- Time representation
- Deformation field or motion basis
- Whether it uses group motion, SE(3), MLP deformation, trajectory field, canonical space, or explicit Gaussian trajectories
- Densification/pruning strategy if mentioned
- Initialization strategy
- Loss functions
- Regularization terms
- External priors and how they are used

Explain the information flow: what supervises what, where time enters, how motion is parameterized, and how the final rendering or reconstruction is produced.

#### 四、实验与指标

- Datasets
- Train/test split
- Whether evaluation is novel-view, novel-time, or both
- Metrics such as PSNR, SSIM, LPIPS, depth error, tracking error, and temporal consistency
- Baselines
- Ablations
- Whether the experiments actually support the paper's claims

Audit whether held-out timestamps are truly unseen and whether "novel-time" is confounded with novel-view, interpolation, or extrapolation. Note full-frame versus foreground-only or masked evaluation.

#### 五、与我的研究的关系

Directly answer:

- 这篇论文可以作为 related work 吗？
- 可以作为 baseline 吗？若可以，说明公平比较所需的输入和协议适配。
- 可以启发我的 method design 吗？指出具体可复用机制。
- 它和我的方法相比，最大的区别是什么？
- 它是否削弱我的 novelty claim？
- 我的论文中引用它时，应该强调什么角度？
- 它暴露了哪些我需要补实验或补讨论的风险？

Compare against the project anchor: per-scene Gaussian-based dynamic 4D reconstruction from monocular video with known poses, depth priors and long-term tracks, preferably mask-free and without required optical flow, using track-driven soft motion bases plus residual per-Gaussian motion, continuous-time queries, sparse/irregular timestamps, and full-frame novel-time evaluation.

#### 六、Claim-Risk Audit

Check each possible claim independently:

- **track-driven**: Does the paper already use tracks? Are they initialization, supervision, correspondence, grouping, or the primary motion parameterization?
- **mask-free**: Does it truly avoid masks and segmentation at training and evaluation time, including preprocessing?
- **continuous-time**: Can it query arbitrary real-valued time, or only interpolate learned/discrete embeddings?
- **arbitrary-time novel view synthesis**: Does it actually evaluate held-out times and views?
- **long-term consistency**: What metrics, track horizons, visualizations, or failure analysis support this?
- **sparse/irregular timestamp robustness**: Does it train or test under sparse, missing, or nonuniform observations?

For each claim, return `supported`, `partially threatened`, `strongly threatened`, or `not assessable`, followed by evidence and the implication for claim wording or experiments.

#### 七、最终判断

- 精读 / 泛读 / 只引用 / 暂不相关
- 推荐阅读优先级：High / Medium / Low
- 推荐放入论文哪一节：Introduction / Related Work / Method Motivation / Experiment Baseline / Limitation / Future Work
- 一句话结论
- 三个最值得我记住的点
- 三个需要我警惕的点

### 4. Update cumulative artifacts when requested

- Preserve previous entries and append or patch only the relevant sections.
- Record the date, research question, inspected sources, and changed understanding.
- Deduplicate papers by canonical title; preserve aliases or renamed versions in notes.
- In comparison tables, use consistent controlled values such as `yes`, `no`, `partial`, `optional`, `not specified`, and `unclear`.
- Keep evidence or source pointers beside consequential judgments.
- When a new paper changes a previous conclusion, explicitly record the old view, new view, and evidence causing the change.

### 5. Compare papers fairly

Before ranking methods, check input modality, camera assumptions, use of masks/depth/flow/tracks, per-scene versus generalizable training, dataset split, view/time holdout protocol, image resolution, and metric computation. Call out incompatible comparisons instead of forcing a winner.

When proposing baselines or ablations, distinguish:

- directly runnable baseline
- conceptually relevant baseline requiring adaptation
- component-level ablation target
- citation-only related work

## Templates

- [./templates/paper_note.md](./templates/paper_note.md): fixed single-paper deep-reading note.
- [./templates/comparison_table_schema.md](./templates/comparison_table_schema.md): normalized method matrix and comparison guidance.
- [./templates/survey_round_log.md](./templates/survey_round_log.md): one research-question-driven survey round.
- [./templates/related_work_bank.md](./templates/related_work_bank.md): reusable evidence and prose organized by topic.
- [./templates/open_questions.md](./templates/open_questions.md): persistent research questions, claim risks, and experiment needs.

Use the smallest set of templates needed for the request. Do not fill unknown fields by guessing.
