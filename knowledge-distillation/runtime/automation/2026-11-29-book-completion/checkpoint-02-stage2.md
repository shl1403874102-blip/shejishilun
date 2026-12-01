# Checkpoint 02 — 阶段 2 完成（第30–33、36、37章写回）

- 时间：2026-11-29
- 范围：6 个半成品处理包的类型化写回；未重新摄入、未修改受哈希保护的包内文件。

## 写回结果

| 章节 | 维度 | 新增 KU | 关系 | 备注 |
|---|---|---:|---:|---|
| v2-ch30 | D31 | 20 | 21 | — |
| v2-ch31 | D32 | 20 | 20 | — |
| v2-ch32 | D33 | 20 | 20 | — |
| v2-ch33 | D34 | 20 | 20 | 新建 D34 + 3 Theme + 3 Topic |
| v2-ch36 | D37 | 20 | 20 | — |
| v2-ch37 | D38 | 19 | 19 | Krupp 合并至既有卡，未重复建卡 |

- KU：460 → 579（新增 119，合并 1）。
- D34：`d34-colonial-africa-design-and-manufacture.md` + 3 Theme + 3 Topic。
- `families/krupp-family.md`：追加第37章来源（L95–L97），`source_count` 1→2，追加 `member_of` 关系与正文/验证/参考文献。

## 写回中处理的缺陷

1. 包内 `knowledge_match.notes` 统一写“全库 0 KU”，不可作为去重依据；写回前重新比对 title/name_en，确认仅 Krupp 为精确重复。
2. 第33章两处 `part_of`（开普敦、约翰内斯堡 → 殖民时期非洲）与 `contains` 的逆向词表不对称，导致 2 条 missing inverse；按既有 place→civilization 写法改为 `member_of`。
3. 第30章事件标题缺少英文，补为“智利海报设计师联盟成立（Founding of the Union Cartelistas de Chile）”。

## 验证

| 检查 | 结果 |
|---|---|
| KU 总数 | 579 |
| Dimension / Theme / Topic | 30 / 88 / 96 |
| `hierarchy_assignment.units_missing_any_assignment` | 0 |
| `frontmatter_missing / malformed` | 0 / 0 |
| `audit_content_quality.py` | 579 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken 0；invalid 0；missing inverse 0；weak 0；isolated 0 |
| relation-index | 1962 条；explicit 402；inferred 1560 |
| `audit_repo.py --summary` | structural 120/130；dataflow 6/10（仍缺 ch34/35）；traceability 9/20 |
| `pytest tests` | 250 passed，16 subtests passed |

## 状态边界

- 6 个处理包的 `source-map/semantic-units/candidate-ledger/manifest/summary` 未修改，机械校验仍通过。
- claim 候选仍为 deferred；未做外部权威核验。
- 本轮写回由已批准候选机械渲染，正文含类型字段、来源跨度与关系证据；样本已人工抽检。
