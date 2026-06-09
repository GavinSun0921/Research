# Paper Note: Shape of Motion: 4D Reconstruction from a Single Video

> Status: 精读  
> Priority: High  
> Last updated: 2026-06-09  
> Evidence inspected: ICCV 2025 main paper / official supplementary PDF / arXiv v2 / official project page / official code and preprocessing README  
> Confidence notes: 论文设定、方法和主要实验结论为高置信度。没有运行代码或复现实验。主文称 initialization optimization 为 1000 iterations，supplementary 称 2k steps；当前公开代码默认 1000 iterations，因此该细节存在版本不一致。论文及 supplementary 描述了 `L_rigidity`，但在检查的公开代码 commit 中未发现对应的显式实现，复现时需核验。

## 一、论文基本信息

| Field | Content |
|---|---|
| Title | Shape of Motion: 4D Reconstruction from a Single Video |
| Authors | Qianqian Wang, Vickie Ye, Hang Gao, Weijia Zeng, Jake Austin, Zhengqi Li, Angjoo Kanazawa |
| Year / Venue | ICCV 2025, Highlight |
| Paper link | https://openaccess.thecvf.com/content/ICCV2025/html/Wang_Shape_of_Motion_4D_Reconstruction_from_a_Single_Video_ICCV_2025_paper.html |
| Code link | https://github.com/vye16/shape-of-motion |
| Project page | https://shape-of-motion.github.io/ |
| Main task | 从 casually captured monocular video 联合恢复可渲染的动态 4D scene 与 persistent long-range world-space 3D trajectories |
| Input setting | 单目 RGB 视频、camera intrinsics/extrinsics、moving-object masks、aligned monocular depth、TAPIR long-range 2D tracks；相机参数可由外部方法估计并在优化中微调 |
| Output representation | 静态 3D Gaussians + 由 shared per-frame SE(3) motion bases 和 per-Gaussian soft coefficients 驱动的动态 3D Gaussians |

## 二、问题设定

| Question | Answer | Evidence / location |
|---|---|---|
| 解决什么问题？ | 从一段单目动态视频恢复完整场景几何、显式全序列 3D 运动轨迹，并支持 novel-view rendering | Main Sec. 1, Sec. 3 |
| Monocular / multi-view / RGB-D | Monocular RGB；深度来自 monocular depth prior，不要求 RGB-D sensor | Main Sec. 3.3 |
| Known camera poses required? | yes；方法把每帧 intrinsics/extrinsics 当输入。in-the-wild 时由 COLMAP、UniDepth+DROID-SLAM 或 MegaSaM 估计，训练中进一步 refine extrinsics | Main Sec. 3, implementation details; Supp. Sec. 1 |
| Depth prior | yes | Depth Anything relative depth，经 SfM / DroidSLAM / MegaSaM metric cue 做 per-frame scale-and-shift alignment |
| Flow prior | no required optical flow | 使用 TAPIR point tracks，而不是 optical flow；没有 optical-flow loss |
| Mask / segmentation | yes, required | Track-Anything 交互式 moving-object masks；supplementary 还描述使用 per-frame SAM part masks 构造 rigidity loss |
| Track prior | yes, central | TAPIR long-range 2D tracks用于初始化、basis clustering/Procrustes、训练监督 |
| Foundation model features | no explicit feature supervision | 使用 Depth Anything、TAPIR、SAM/Track-Anything 等预训练模型输出，但不优化 foundation-model feature matching |
| Per-scene optimization | yes | 每个视频独立初始化并优化；300 帧约 2 小时/A100 |
| Novel-view synthesis | yes | iPhone synchronized validation views；NVIDIA held-out cameras |
| Novel-time synthesis | no demonstrated held-out-time synthesis | 所有定量 NVS 都在训练中出现过的同步时间点评估新视角 |
| Arbitrary-time query | no | motion bases 是形状为 basis × frame 的离散逐帧参数，公开代码用整数 `ts` 索引；未定义 real-valued time function |

严格来说，论文中 “for any point at any time” 指任意输入帧时间上的点，而不是任意连续实数时间。

## 三、方法拆解

### 3.1 Pipeline

1. 从 RGB video 获取或读取相机参数、moving-object masks、monocular depths 和 TAPIR long-range tracks。
2. 用 metric geometry cue 对 Depth Anything 的 affine-invariant disparity 做逐帧 scale-and-shift alignment。
3. 用 aligned depth 将前景 2D tracks lift 成 noisy 3D tracks；背景点由 aligned depth unproject，形成 static Gaussians。
4. 选择可见 tracks 最多的帧作为 canonical frame。对轨迹速度向量做 k-means，并对每个 cluster 在 canonical frame 与各帧之间做 weighted Procrustes，初始化全序列 SE(3) motion bases。
5. 每个 dynamic Gaussian 学习一组 softmax motion coefficients；它在每一帧的 SE(3) transform 是 10 个 shared bases 的加权组合。
6. 联合优化 canonical Gaussians、motion coefficients、per-frame motion bases 与相机 extrinsics。渲染 RGB、depth、mask 和跨帧 3D trajectories，再投影成 2D tracks 接受监督。
7. 渲染时将 static/dynamic Gaussians 一起 rasterize，可得到 novel view、depth 与显式 3D tracks。

### 3.2 Components

| Component | Mechanism | Evidence / location |
|---|---|---|
| Scene representation | Canonical 3D Gaussians；mean/orientation 随时间变化，scale/opacity/color 跨时间 persistent | Main Sec. 3.1-3.2 |
| Static/dynamic decomposition | 输入 moving-object masks；背景为 standard static 3DGS，前景为 motion-basis-driven dynamic Gaussians | Main Sec. 3.3 |
| Motion representation | 每个 Gaussian 用 soft coefficients 加权 shared SE(3) basis trajectories | Main Eq. 3-4 |
| Time representation | 每个 basis 在每个离散视频帧都有独立 rotation/translation 参数 | Main Eq. 4; public code `MotionBases` |
| Deformation field / motion basis | 10 个 global SE(3) bases；没有 MLP deformation field | Main implementation details |
| Group motion / SE(3) / explicit trajectories | soft group motion + explicit full-sequence trajectories；rotation 用 6D representation，translation 独立线性加权 | Main Sec. 3.2 |
| Residual per-Gaussian motion | no | 每个 Gaussian 只有 basis coefficients，没有 basis 之外的 residual trajectory |
| Densification / pruning | dynamic/static Gaussians 都采用 3D-GS-style adaptive Gaussian control；公开代码包含 split/duplicate/cull/reset-opacity | Main implementation details; public code |
| Initialization | canonical-frame selection；depth-lifted tracks；velocity k-means；weighted Procrustes；按 Gaussian 到 cluster center 距离初始化 coefficients | Main Sec. 3.3; Supp. Sec. 2.1 |
| External priors and usage | masks 分离静/动态并监督 mask；depth 初始化/监督 geometry；tracks 初始化 basis 并监督 motion；camera estimator 提供 posed input | Main Sec. 3.3; Supp. Sec. 1 |

### 3.3 Objectives

| Loss / regularizer | Concrete role | Supervises what? | Weight / schedule |
|---|---|---|---|
| RGB reconstruction | 匹配输入图像；公开代码为 `0.8 L1 + 0.2 (1-SSIM)`，主文公式简写为 L1 | appearance / geometry / motion | `w_rgb=1.0` in code |
| Depth reconstruction | 匹配 aligned monocular depth/disparity | geometry | `λ_depth=0.5` |
| Mask reconstruction | 匹配 moving-object mask | static/dynamic separation | `λ_mask=1.0` |
| `L_track-2d` | rendered cross-frame tracks 对齐 TAPIR tracks | motion bases / coefficients / geometry | `λ_track-2d=2.0` |
| `L_track-depth` | rendered target track depth 对齐 target depth | 3D track geometry | `λ_track-depth=0.1` |
| `L_rigidity` | 邻域跨时间距离保持 | local physical motion | `λ_rigidity=0.1` in supplementary；公开代码实现情况需核验 |
| Basis/track acceleration | finite-difference low-acceleration regularization | temporal smoothness | basis smoothness 0.1；代码另有 track smoothness |
| z-axis acceleration | 抑制 camera-ray 方向上的不可靠运动 | depth-direction motion | 公开代码 `w_z_accel=1.0` |
| Depth-gradient loss | 对齐 rendered/reference depth spatial gradients | geometry detail | 1.0 |
| Scale variance penalty | 鼓励 foreground Gaussians isotropic | Gaussian geometry | 公开代码 `w_scale_var=0.01` |
| Optional 2DGS normal losses | monocular normals 监督 splat normals 和 depth-derived normals | geometry | supplementary Eq. 1-2 |

### 3.4 Key design choices

- **Tracks 不只是监督信号，也是初始化机制。** 它们决定 canonical dynamic points、basis clusters、Procrustes initialization，并在训练中继续提供长程 correspondence supervision。
- **Soft motion bases 是主要归纳偏置。** 共享 bases 将大量 Gaussian trajectories 压缩为低维 group motion，同时允许边界点软混合多个刚体运动。
- **显式 trajectories 同时服务 rendering 与 tracking。** 通过 rasterizing Gaussian trajectories，可以从同一表示得到 image、depth、2D tracks 和 3D tracks。
- **弱点是时域离散。** 每个 basis 在每帧存一组参数；smoothness regularization 让离散轨迹更平滑，但不等价于 continuous-time function。
- **弱点是强 preprocessing dependency。** 深度、轨迹、相机和交互式 mask 任一失败都会传递到优化中。

## 四、实验与指标

### 4.1 Protocol

| Field | Content | Evidence / location |
|---|---|---|
| Datasets | iPhone/DyCheck, Kubric MOVi-F, NVIDIA Dynamic Scenes；另有 DAVIS/in-the-wild qualitative results | Main Sec. 4; Supp. |
| iPhone split | 数据集 14 个 200-500 帧 sequences；论文因 camera/lidar error 丢弃 `SPACE-OUT` 和 `WHEEL`。7 个原始 sequences 有同步 static validation cameras；exact per-task evaluated sequence count not specified | Main Sec. 4.3 |
| Kubric split | MOVi-F validation set 中 30 个 scenes；每段 24 帧；对 all non-background points / all times 做 3D tracking | Main Sec. 4.4 |
| NVIDIA split | 7 scenes；static camera 4 training，cameras 3/5/6 evaluation；half-resolution；按 DGM protocol | Supp. Sec. 6 |
| Novel-view evaluation | yes；held-out synchronized cameras at observed timestamps | Main Sec. 4.1, 4.3, 4.5 |
| Novel-time evaluation | no | 没有 held-out timestamp split 或 temporal interpolation/extrapolation test |
| Full-frame or masked/foreground-only | iPhone/NVIDIA NVS 使用 co-visibility masked metrics；不是严格 full-frame evaluation。3D tracking 对有效、可见、有 lidar depth 的点评估；Kubric 为 all non-background points | Main Sec. 4.1, 4.3-4.5 |
| Interpolation / extrapolation | not evaluated | no held-out-time protocol |
| Metrics | 3D: EPE, `δ^0.05_3D`, `δ^0.10_3D`; 2D: AJ, `<δ_avg`, OA; NVS: mPSNR, mSSIM, mLPIPS | Main Sec. 4.1 |
| Baselines | T-NeRF, HyperNeRF, DynIBaR, Deformable-3D-GS, DynMF, CoTracker+Depth Anything, TAPIR+Depth Anything, DELTA(world), SpatialTracker(world), DGM | Main Sec. 4.2-4.5 |
| Ablations | SE(3) vs translation bases；basis vs per-Gaussian motion；SE(3) initialization；2D track supervision | Main Sec. 4.6 |

### 4.2 Claim-to-evidence audit

| Author claim | Supporting experiment | Does evidence support it? | Caveat |
|---|---|---|---|
| 联合 long-range 2D/3D tracking 与 NVS | iPhone Table 1，三类指标均优于所列 baselines | yes | NVS 是 observed-time novel-view，且使用 co-visibility masks |
| persistent full-sequence 3D motion | iPhone long-range tracking + Kubric all-time dense tracking + trajectory visualization | yes | iPhone ground truth 排除了 occluded/invalid-depth points；Kubric 只有 24 帧 |
| low-dimensional SE(3) bases 有效 | Table 4 对比 translational bases、per-Gaussian motions | yes | 只报告 iPhone 3D tracking；没有 NVS、时间插值或不同 basis 数量 ablation |
| tracks 对结果关键 | `No 2D Tracks` EPE 从 0.082 变为 0.141 | yes | 没有区分 track initialization 与 track training supervision 的独立贡献 |
| SOTA novel-view synthesis on dynamic scenes | iPhone Table 1 | partial | NVIDIA mean 上 DGM 更好：DGM 23.46/0.77/0.093，Ours 23.37/0.75/0.102；不能泛化为所有协议的 SOTA |
| generic in-the-wild capability | qualitative results / project page demos | partial | 依赖用户 mask 和多个 off-the-shelf priors；缺少系统性 in-the-wild quantitative evaluation |

### 4.3 Important quantitative results

| Dataset / split / protocol | Metric | Method result | Relevant baseline | Source |
|---|---|---:|---:|---|
| iPhone, refined poses, observed-time novel-view + tracking | 3D EPE ↓ | Ours 0.082 | TAPIR+DA 0.114; SpatialTracker(world) 0.125 | Main Table 1 |
| iPhone, same protocol | `δ^0.10_3D` ↑ | Ours 73.3 | TAPIR+DA 63.2; SpatialTracker(world) 63.9 | Main Table 1 |
| iPhone, same protocol | 2D AJ ↑ | Ours 34.4; Ours+2DGS 35.8 | TAPIR+DA 27.8 | Main Table 1 |
| iPhone, co-visibility masked NVS | mPSNR / mSSIM / mLPIPS | Ours 16.72 / 0.63 / 0.45; Ours+2DGS 16.75 / 0.65 / 0.40 | DynMF 16.54 / 0.59 / 0.49 | Main Table 1 |
| Kubric MOVi-F val, 30 scenes, all non-background points/all times | EPE / `δ.05` / `δ.10` | 0.16 / 39.8 / 62.2 | CoTracker+DA 0.19 / 34.4 / 56.5 | Main Table 2 |
| NVIDIA, camera 4 train, cameras 3/5/6 eval, co-visibility mask | mean PSNR / SSIM / LPIPS | Ours 23.37 / 0.75 / 0.102 | DGM 23.46 / 0.77 / 0.093 | Main Table 3 |
| iPhone 3D tracking ablation | EPE full vs no tracks | 0.082 vs 0.141 | n/a | Main Table 4 |
| iPhone 3D tracking ablation | EPE full vs no SE(3) init | 0.082 vs 0.111 | n/a | Main Table 4 |

### 4.4 Protocol audit

- **不是 novel-time benchmark。** iPhone 和 NVIDIA 的 validation views 与训练视频同步，测试的是相同时间的 novel view。
- **不是 arbitrary-time benchmark。** 没有从未观测的实数时间查询，也没有 interpolation/extrapolation 指标。
- **不是 full-frame benchmark。** NVS 使用 co-visibility mask 排除训练视角不可观测区域；这使结果不能直接代表全画面 completion。
- **长程 consistency 有实证，但仍有限。** iPhone 有 200-500 帧视频和 long-range metrics；Kubric 提供 dense all-time tracks，但只有 24 帧。论文没有专门报告不同 track horizon 的误差曲线或长期漂移曲线。
- **公平性注意。** iPhone camera poses 被 COLMAP global bundle adjustment refine，且 refined poses 提供给所有方法；Kubric depth prior 被对齐到 ground-truth depth。复现实验必须保持这些条件。

## 五、与我的研究的关系

| Question | Direct judgment | Reason / implication |
|---|---|---|
| Can be Related Work? | yes, core related work | 与“monocular + known poses + depth/tracks + dynamic Gaussians + soft motion bases”高度重叠 |
| Can be a baseline? | direct for mask-allowed setting; adapted for mask-free setting | 官方代码已发布，输入协议接近；但原方法要求交互式 moving-object masks |
| Can inspire method design? | yes | 可复用 track lifting、velocity clustering、weighted Procrustes basis initialization、trajectory rasterization 和 soft basis assignment |
| Biggest difference from my method | SoM 是 mask-dependent、逐帧离散、basis-only motion；目标方法是 mask-free、continuous-time、soft bases + residual per-Gaussian motion，并强调 sparse/irregular timestamps 和 full-frame novel-time | 这些差异必须在方法和实验中被明确验证 |
| Weakens my novelty claim? | strong for broad track-driven soft-basis claim; limited for the full proposed combination | 不能声称首次用 long-term tracks 驱动 dynamic Gaussian soft motion bases；仍可主张 mask-free、continuous-time、residual、irregular-time 和 full-frame novel-time 的组合与验证 |
| Citation angle | closest prior for consolidating depth and long-range tracks into explicit persistent Gaussian trajectories using shared SE(3) bases | 强调 tracks 在 SoM 中承担 initialization + supervision，而时间仍是离散 per-frame parameter |
| Experiments/discussion I need to add | SoM baseline；basis-only vs basis+residual；with/without track init；with/without masks；held-out time；irregular timestamps；full-frame metrics；tracking horizon curves | 否则审稿人会认为只是 SoM 的连续时间或 mask-free 小改 |

### Fair baseline requirements

- **Required inputs or preprocessing:** 相同 RGB frames、相机、depth prior、track prior；对原版 SoM 提供其要求的 moving-object masks。
- **Protocol adaptation:** 同一 train-frame/time subset、同一 held-out view/time split、同一分辨率、同一 co-visibility/full-frame metric definition。
- **Mask-free comparison:** 至少同时报告原版 SoM（有 mask，上界/原协议）和不提供人工 mask 的 adapted SoM；不能把原版输入优势隐藏掉。
- **Continuous/irregular-time comparison:** SoM 原生只在离散训练帧定义。若用插值扩展 SoM，必须单独标记为 adapted baseline，并公开插值方式。
- **Expected fairness issue:** SoM 的 basis-only prior 可能在复杂局部非刚性上欠拟合，但强 mask 和 dense tracks 又给它额外监督；应拆分输入差异与表示差异。

### 具体可复用机制

- 用 long-range tracks 的 vectorized velocities 聚类，再通过 weighted Procrustes 初始化 group SE(3) trajectories。
- 用 softmax per-Gaussian coefficients 做软组运动分解；目标方法可在此基础上加入 residual，并对 residual 加稀疏度/幅度约束。
- rasterize explicit Gaussian trajectories，从统一表示直接产生 2D/3D track supervision，而不是另建 tracker head。
- 用 depth-aligned tracks 提供初始 3D motion，但通过全局 4D representation 和 structural regularization 去噪。

## 六、Claim-Risk Audit

这里的 `supported` 表示该差异化 claim 在 Shape of Motion 面前仍成立；`threatened` 表示论文已覆盖相同或非常接近的主张。

| Potential claim | Risk | Existing evidence in this paper | Action for my paper |
|---|---|---|---|
| Track-driven | strongly threatened | TAPIR long-range tracks用于 3D lifting、canonical initialization、velocity clustering、Procrustes basis initialization 和 `L_track-2d`；去掉 tracks 时 EPE 0.082→0.141 | 不要声称 first track-driven dynamic Gaussian reconstruction；把 novelty 限定为 track-driven continuous-time/residual/mask-free formulation，并做对 SoM 的直接实验 |
| Mask-free | supported | 训练明确要求 Track-Anything interactive moving-object masks；supplementary 还使用 SAM part masks；NVS 使用 co-visibility masked metrics | 保证 preprocessing、training、evaluation 都不依赖 object mask/segmentation，并报告 full-frame metrics 与失败案例 |
| Continuous-time | supported | motion bases 是逐帧可学习参数，公开代码通过整数 `ts` 索引，没有 real-valued temporal function | 明确定义连续函数、任意实数时间查询方式，并在 unseen interpolation/extrapolation times 上验证 |
| Arbitrary-time novel view synthesis | supported | NVS 只在同步 validation cameras、observed timestamps 上评估 | 构建 view 与 time 同时 held out 的协议，分开报告 novel-view-only、novel-time-only 和 joint novel-view-time |
| Long-term consistency | strongly threatened | 显式 persistent full-sequence 3D trajectories；iPhone long-range metrics；Kubric dense all-time tracking | 不能仅靠“long-term tracks”作为 novelty；需要 horizon-conditioned errors、occlusion recovery、漂移曲线及更长序列 |
| Sparse/irregular timestamp robustness | supported | 论文没有 sparse/missing/nonuniform timestamp training 或测试；discrete frame-index bases天然依赖训练帧集合 | 对规则稠密、规则稀疏、随机缺帧、非均匀时间戳分别报告，并与 adapted SoM 插值基线比较 |

## 七、最终判断

- 阅读决策：精读
- 推荐阅读优先级：High
- 推荐放入论文：Introduction / Related Work / Method Motivation / Experiment Baseline / Limitation
- 一句话结论：Shape of Motion 是目标研究最接近、必须正面对比的工作；它已经占据“long-range tracks + soft shared motion bases + dynamic Gaussians”这一宽泛 claim，但没有覆盖 mask-free、continuous-time、residual motion、irregular timestamps 与真正 full-frame novel-time evaluation。

### 三个最值得记住的点

1. tracks 的最大价值不仅是 loss，而是把 noisy monocular depth 和 correspondence 转换为可优化的 SE(3) basis initialization。
2. soft shared motion bases 能在显式 Gaussian trajectories 中同时提供低维正则、运动分组和遮挡期间的轨迹推断。
3. 同一显式 4D representation 可通过 rasterization 同时支持 RGB/depth rendering 与 2D/3D tracking supervision。

### 三个需要警惕的点

1. 不能再使用“首次 track-driven soft motion basis dynamic Gaussian”这类宽泛 novelty wording。
2. 它的 NVS 结果不是 novel-time、不是 arbitrary-time，也不是严格 full-frame；比较时不能混淆协议。
3. 原方法依赖人工 moving-object masks 和多个外部 priors；公开代码与论文部分训练细节存在版本差异，baseline 复现要记录精确 commit 和配置。

## Reusable Material

### Related Work 可复用素材

- **Verified fact:** Shape of Motion represents dynamic scene elements as persistent canonical 3D Gaussians whose per-frame SE(3) motions are soft combinations of globally shared motion bases, initialized and supervised with depth-lifted long-range TAPIR tracks.
- **Contrast sentence:** Unlike Shape of Motion's mask-dependent and frame-discrete basis trajectories, our formulation targets mask-free continuous-time motion, augments shared bases with per-Gaussian residuals, and explicitly evaluates held-out irregular timestamps.
- **Citation angle:** closest track-guided explicit Gaussian trajectory baseline; cite under monocular 4D reconstruction, long-range 3D tracking, and motion-basis representations.

### Experiment / ablation ideas

- Directly compare `SoM basis-only` vs `our basis-only` vs `our basis+residual` under identical masks/priors first, then remove masks.
- Split track contribution into initialization-only, supervision-only, and both.
- Plot 3D tracking error against temporal horizon and occlusion duration.
- Train on 100%, 50%, 25%, and irregular timestamp subsets; evaluate all timestamps and unseen joint view-time pairs.
- Report both co-visibility-masked and full-frame NVS metrics.

### Follow-up questions

- How should a continuous-time SE(3) basis be parameterized so that interpolation remains on-manifold and stable under irregular timestamps?
- Can residual motion be constrained strongly enough to improve non-rigid detail without destroying group-motion consistency?
- Can static/dynamic separation emerge from track/depth consistency without segmentation, including camera-motion-dominant scenes?
- Which SoM public-code configuration most faithfully reproduces ICCV Table 1, given the paper/code differences in initialization iterations and regularization?
