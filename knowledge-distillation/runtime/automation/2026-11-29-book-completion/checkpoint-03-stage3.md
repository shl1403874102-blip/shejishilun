# Checkpoint 03 — 阶段 3 完成（第34、35章）

- 时间：2026-11-29
- 范围：第34章（印度/缅甸/香港）、第35章（中国/暹罗）的 compact-v4 摄入、写回与 D35/D36 层级。

## 处理包

| 章节 | source lines | blocks | 候选 KU | 关系 | 层级 | 新 KU |
|---|---:|---:|---:|---:|---|---:|
| v2-ch34 | 689 | 345 | 20 | 20 | D35 + 3 Theme + 3 Topic | 18（2 合并） |
| v2-ch35 | 785 | 393 | 21 | 21 | D36 + 3 Theme + 3 Topic | 21 |

- `v2-ch34` 的 `British India` 与 `Tata Family` 与第16章既有卡重复，已 enrich 既有卡（追加第34章来源、关系、正文与参考文献），不新建。
- `v2-ch35` 21 个候选全部新建；包含暹罗（拉玛六世、暹罗艺术与手工艺学校）与鲁迅/书籍封面材料。
- 两个包均通过 `validate_processing_package.py`；source_assets 覆盖 full.md + 14/18 张图版。

## 验证

| 检查 | 结果 |
|---|---|
| KU 总数 | 618 |
| 处理包 | 31（新增 ch34、ch35） |
| Dimension / Theme / Topic | 32 / 94 / 102 |
| dataflow | 10/10（ch34/35 缺口清零） |
| structural_health | 124/130（traceability 9/20，claim 仍 deferred） |
| `hierarchy_assignment.units_missing_any_assignment` | 0 |
| `audit_content_quality.py` | 618 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken 0；invalid 0；missing inverse 0；weak 0；isolated 0 |
| relation-index | 2113 条；explicit 443；inferred 1670 |
| `pytest tests` | 250 passed，16 subtests passed |

## 状态边界

- 第34/35章的 claim 全部 deferred；未做外部权威核验。
- 第34章 bibliography（L479–L689）与第35章 bibliography（L595–L785）按上下文块处理，不建 KU。
- 第24–29章仍未登记来源；D25–D30 待建。
