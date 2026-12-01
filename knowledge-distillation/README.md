# 世界设计史 · 知识蒸馏成果

本目录收录马格林（Victor Margolin）《世界设计史》已完成章节的知识蒸馏成果：章节原文（OCR）、知识元卡、层级结构、处理包与关系索引。

## 覆盖范围

- 第一卷：第1—19章
- 第二卷：第20、21、22、23、25、26、28、29、30、31、32、33、34、35、36、37章
- 合计 **35 章、720 个知识元**
- 第24、27章来源尚未登记，暂未收录。

## 目录

| 目录 | 内容 |
| --- | --- |
| [`../knowledge_distillation.md`](../knowledge_distillation.md) | 全部章节与知识元的完整 Markdown 汇编（推荐先读） |
| [`INDEX.md`](INDEX.md) | 章节索引表 |
| [`chapters/`](chapters/) | 每章 `full.md`、`PROVENANCE.md`、处理摘要、`units.md` 章节知识元索引 |
| [`units/`](units/) | 全部 720 张知识元卡，按 15 种类型分目录 |
| [`structure/`](structure/) | Domain / Dimension / Theme / Topic 层级节点 |
| [`processing/`](processing/) | compact-v4 处理包：source-map、semantic-units、candidate-ledger、manifest |
| [`quality/`](quality/) | 关系索引、翻译索引、验证日志 |
| [`outputs/`](outputs/) | 知识图谱数据 |
| [`runtime/`](runtime/) | 本轮工作包计划、checkpoint 与健康快照 |

## 阅读顺序

1. 先读根目录 [`knowledge_distillation.md`](../knowledge_distillation.md)，它按“书籍信息 → 文件说明 → 目录 → 第一卷 → 第二卷”组织全部 720 个知识元。
2. 查某一章：打开 [`INDEX.md`](INDEX.md)，进入对应章节目录。
3. 查某一类对象：进入 [`units/`](units/) 下的人物、机构、作品等类型目录。
4. 追溯来源：每张卡片的 `sources.evidence_ref` 指向 `02-sources/<doc_id>/full.md` 的章节行号；章节目录中的 `full.md` 是 OCR 原文。

## 数据说明与边界

- **知识元类型**：person、family、institution、political_entity、civilization、culture、place、building、work、publication、archive、term、concept、event、procedure，共 15 类。
- **内容分层**：卡片中的“来源陈述”是对 OCR 原文的改写转述，不是逐字引文；“描述”和类型化字段是 AI 归纳；层级、关系、验证状态属于研究性总结。
- **证据状态**：大部分卡片为 `source_backed`，少数为 `partially_verified`；`claim` 候选仍为 `deferred`，未做外部权威核验。
- **页码**：卡片未记录印刷页码，出处使用章节行号（如 `L65–L81`），部分卡片保留“原书 L…”行号。
- **OCR**：来源为 MinerU OCR 结果，存在页码/书眉插入、专名转写不稳定等问题；卡片正文已改写，但未逐字校勘。
- **图像**：本章节原文引用的图版文件未上传（体积约 322 MB），`full.md` 中的图片链接保留但不会渲染。需要图版时请回查原始 MinerU 解析目录。
- **外部核验冲突**：6 张卡片的 `conflicts` 字段保留了原书值与外部核验值的差异，状态为 `unresolved`，见 `quality/` 与各卡 frontmatter。

## 生成与维护

本目录由 `COPYS/_tools/stage_github_upload.py` 从 `knowledge-distillation-workflow` 机械复制生成，未改写知识元内容。更新知识库后重新运行脚本即可同步。
