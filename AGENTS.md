# AGENTS.md

> 本工作区的 AI agent 操作手册。  
> 最后更新：2026-06-10

## 研究方向

**4D Reconstruction & Spatial Intelligence** —— 基于 Gaussian 表示的 per-scene 动态 4D 重建博士课题，输入为单目视频。

## 飞书 / Lark 操作

- **身份**：飞书 wiki/docs 操作始终使用 `--as bot`。不要尝试 `--as user` 或 `auth login`。
- **4D Reconstruction wiki 空间**：`https://my.feishu.cn/wiki/B6WKwDpnXigVi1kDG4ycV6DAne8`
  - Space ID：`7649545826838006770`
  - 根节点 token：`B6WKwDpnXigVi1kDG4ycV6DAne8`
- 使用 `--as bot` 创建新 wiki 节点时，bot 创建的文档会跳过自动授权用户权限。需要提醒用户手动授权。

## 文献工作流

文献调研遵循 `4d-literature-survey-loop` skill，位于 `.github/skills/4d-literature-survey-loop/SKILL.md`。每篇论文精读产出**七部分结构化笔记**，模板位于 `.github/skills/4d-literature-survey-loop/templates/paper_note.md`。

### 文献目录结构

```
literature/
  <paper-slug>/
    README.md           # 快速入口摘要（链接、SHA-256、与项目的关系）
    paper/              # 下载的 PDF
    supplementary/      # 补充材料 PDF
    extracted/          # 机械提取的 .txt，用于本地搜索
    notes/
      paper-note.md     # 完整的七部分精读笔记
```

### 文献笔记约定

- 笔记以**中文**撰写，论文标题、方法名、metric、数据集、技术术语保留英文。
- **机制与证据要具体** —— 避免空洞评价。
- 区分**作者主张**与**你的解读**。缺失信息标注为 `not specified`，模糊信息标注为 `unclear`。
- 定量结果须绑定到确切的数据集、split、协议和表格。绝不跨不兼容协议比较数字。
- 每篇论文须执行 **Claim-Risk Audit**（第六节）：逐一检查 track-driven、mask-free、continuous-time、arbitrary-time NVS、long-term consistency、sparse/irregular timestamp 等 claim。

