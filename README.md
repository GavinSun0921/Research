# 4D Reconstruction 文献调研

**研究方向**: 4D Reconstruction & Spatial Intelligence — 基于 Gaussian 表示的 per-scene 动态 4D 重建，输入为单目视频。

## 已精读论文

| 论文 | 会议/期刊 | slug | 状态 | 飞书链接 |
|---|---|---|---|---|
| Shape of Motion (SoM) | ICCV 2025 Highlight | `shape-of-motion` | 精读 | [📄](https://my.feishu.cn/wiki/Y8fcwwXJCiy9fjkECDicQfPtn9b) |
| MoSca | CVPR 2025 | `mosca` | 精读 | [📄](https://my.feishu.cn/wiki/PLekwRTBoiXlPYkbEdwcrnIZn7c) |
| VGGT-Ω | CVPR 2026 Oral | `vggt-omega` | 精读 | [📄](https://my.feishu.cn/wiki/ScxvwZIXCib5kYkMoUocETXlnps) |

> 飞书知识库根节点：[4D Reconstruction](https://my.feishu.cn/wiki/B6WKwDpnXigVi1kDG4ycV6DAne8)

## 目录结构

```
literature/
  <paper-slug>/
    README.md           # 快速入口摘要
    paper/              # 下载的 PDF
    supplementary/      # 补充材料 PDF
    extracted/          # 机械提取的 .txt，用于本地搜索
    notes/
      paper-note.md     # 完整的七部分精读笔记
```

## 文献笔记约定

- 笔记以中文撰写，论文标题、方法名、metric、数据集、技术术语保留英文
- 每篇论文七部分结构化笔记：基本信息 → 问题设定 → 方法拆解 → 实验与指标 → 与我的研究的关系 → Claim-Risk Audit → 最终判断
