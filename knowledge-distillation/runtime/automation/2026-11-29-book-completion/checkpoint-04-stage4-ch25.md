# Checkpoint 04 — 阶段 4 部分完成（第25章）

- 时间：2026-11-29
- 范围：第25章（中欧和东欧，1900—1939）的 compact-v4 摄入、写回与 D26 层级。
- 阶段状态：阶段 4 仅完成第25章；第24、26–29章未做，D25、D27–D30 仍待建。

## 处理包

| 章节 | source lines | blocks | 候选 KU | 关系 | claim | 层级 | 新 KU |
|---|---:|---:|---:|---:|---:|---|---:|
| v2-ch25 | 1583 | 792 | 24 | 39 | 24（deferred） | D26 + 3 Theme + 3 Topic | 24 |

- 24 个候选全部新建；24 个 slug 逐一对既有 618 个 KU 扫描，无同名文件。
- 类型覆盖 11/15：civilization、political_entity、institution、term、person、work、publication、building、family、place、event；未建 culture、concept、procedure、archive。
- 处理包通过 `validate_processing_package.py`；source_assets 覆盖 full.md + 28 张图版。
- 参考文献 L1335–L1583 按上下文块处理，不建 KU。

## 验证

| 检查 | 结果 |
|---|---|
| KU 总数 | 642 |
| 处理包 | 32（新增 ch25） |
| Dimension / Theme / Topic | 33 / 97 / 105 |
| `validate_processing_package.py` | valid=true；792 blocks；L1–L1583 无缺口；unread=0 |
| `audit_content_quality.py` | 642 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken 0；invalid 0；missing inverse 0；weak 0；isolated 0 |
| `audit_rule_drift.py` | 0 漂移 |
| `audit_repo.py --summary` | structural_health 114/130；dataflow 0/20（ch24、26–29 五个缺口）；traceability 9/20（claim 仍 deferred） |
| `pytest tests` | 全部通过（exit=0） |
| relation-index | 2236 条；explicit 482；inferred 1754 |
| knowledge graph | 642 nodes；952 links |

## 状态边界

- 第25章 claim 全部 deferred；未做外部权威核验。
- OCR 问题：页码/书眉插入正文、章节错序（L971–L981、L1135–L1137）、专名转写错误；已按语义归位。
- 图版：28 张目视核读；page_34_image_0/page_34_image_9 为同一封面碎片，page_1_image_0 为近全黑开篇图。
- 第24、26–29章仍未处理；D25、D27–D30 待建。
