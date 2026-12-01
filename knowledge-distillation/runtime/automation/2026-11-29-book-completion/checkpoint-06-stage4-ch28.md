# Checkpoint 06 — 阶段 4 续作（第28章）

- 时间：2026-11-30
- 范围：第28章（美国，1917—1941）的 compact-v4 摄入、写回与 D29 层级。
- 阶段状态：阶段 4 已完成第25、26、28章；第24、27、29章未做，D25、D28、D30 仍待建。

## 处理包

| 章节 | source lines | blocks | 候选 KU | 关系 | claim | 层级 | 新 KU |
|---|---:|---:|---:|---:|---:|---|---:|
| v2-ch28 | 2305 | 1153 | 24 | 41 | 24（deferred） | D29 + 4 Theme + 4 Topic | 24 |

- 24 个候选全部新建；24 个 slug 与既有 666 个 KU 无重复。
- 类型覆盖 8/15：civilization、person、concept、institution、event、work、publication；未建 political_entity、family、place、building、culture、term、procedure、archive。
- 处理包通过 `validate_processing_package.py`；source_assets 覆盖 full.md + 34 张图版。
- 参考文献 L1861–L2305 按上下文块处理，不建 KU；广告、杂志、书籍、印刷与设计教育中的非代表对象以 no_candidate_reason 记录为语境。

## 验证

| 检查 | 结果 |
|---|---|
| KU 总数 | 690 |
| 处理包 | 34（新增 ch28） |
| Dimension / Theme / Topic | 35 / 104 / 112 |
| `validate_processing_package.py` | valid=true；1153 blocks；L1–L2305 无缺口；unread=0 |
| `audit_content_quality.py` | 690 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken 0；invalid 0；missing inverse 0；weak 0；isolated 0 |
| `audit_rule_drift.py` | 0 漂移 |
| `audit_repo.py --summary` | structural_health 118/130；dataflow 4/20（ch24、27、29 三个缺口）；traceability 9/20（claim 仍 deferred） |
| `pytest tests` | 全部通过（exit=0） |
| relation-index | 2466 条；explicit 559；inferred 1907 |
| knowledge graph | 690 nodes；1086 links |

## 状态边界

- 第28章 claim 全部 deferred；未做外部权威核验。
- OCR 问题：章节标题分置 L1–L5；页码与书眉插入正文；部分专名转写不稳定（如“提革/提格”“盖迪斯/格迪斯”）；已在 uncertainty 与正文中统一常用译名，未逐字校勘。
- 图版：34 张目视核读；page_1_image_0 为近全黑开篇图。
- 第24、27、29章仍未处理；D25、D28、D30 待建。
