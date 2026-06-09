# 4D Literature Survey Loop

用于长期精读、比较和追踪 `4D reconstruction`、`dynamic Gaussian splatting`、`neural rendering` 与 tracking/depth priors 论文，重点服务 track-driven、mask-free、continuous-time 的 per-scene dynamic 4D Gaussian reconstruction 研究。

## 目录

- `SKILL.md`：触发条件、证据规则、固定精读协议与长期维护流程。
- `templates/paper_note.md`：单篇论文精读笔记。
- `templates/comparison_table_schema.md`：方法矩阵与公平比较检查。
- `templates/survey_round_log.md`：每轮文献调研日志。
- `templates/related_work_bank.md`：按主题积累 Related Work 素材。
- `templates/open_questions.md`：维护研究问题、claim 风险和实验 backlog。

## 推荐使用方式

在聊天中输入 `/4d-literature-survey-loop` 调用此 skill，或直接描述论文阅读/比较需求让模型自动加载。详细精读应优先提供论文原文；需要确认最新 venue、代码或项目状态时应联网核验。

## 示例命令

- `/4d-literature-survey-loop 帮我精读 Shape of Motion`
- `/4d-literature-survey-loop 把这篇论文加入我的 4DGS 方法对比表`
- `/4d-literature-survey-loop 比较 SoM、MoSca、FreeTimeGS、4DGS 在 motion representation 上的区别`
- `/4d-literature-survey-loop 查一下哪些方法真正支持 arbitrary-time query`
- `/4d-literature-survey-loop 根据最近读的论文更新 related work bank`
- `/4d-literature-survey-loop 判断这篇论文是否会影响我的 track-driven claim`
