# Baseline — 2026-11-29

## 实测计数

| 项目 | 值 |
|---|---:|
| `02-sources/` 目录 | 31 |
| `03-processing/` 目录 | 29 |
| KU Markdown 文件 | 460 |
| Dimension 文件 | 29（D1–D24 + D31–D33、D37–D38） |
| Theme 文件 | 85 |
| Topic 文件 | 93 |

## 审计

- `audit_repo.py --summary`：structural_health 120/130；dataflow 6/10；traceability 9/20。
- `dataflow_issues`：`v2-ch34`、`v2-ch35` 缺 processing 目录。
- `isolated_units`：20，全部为第23章新增 KU；原因为 relation-index 重建早于第23章写回。
- `validate_processing_package.py`：29/29 valid。
- `pytest tests`：250 passed，16 subtests passed，exit 0。

## 已知状态缺陷

1. `current-health.json` / `governance-backlog.md` / `candidate-index.jsonl` / `discovery-manifest.json` / 图谱 / 输出索引均停留在第23章写回前。
2. 第30–33、36、37章的 processing manifest 为 completed，summary 声称已写回 20 KU，但 `04-knowledge/units/` 无对应文件。
3. D31–D33、D37–D38 结构节点已建但未登记，且无 KU 支撑；D34 缺失；D35、D36 未建。
4. `d37` 边界说明中的 D34–D36 编号与实际冲突。
5. 6 个半成品包的 `knowledge_match.notes` 统一写“全库 0 KU”，与磁盘事实不符；写回前须重新筛查。
6. 已确认重复：第37章 `Krupp Family` 与 `families/krupp-family.md` 为同一对象，应 enrich 而非新建。
7. `01-domain/index.md` 含本机绝对路径 `C:\Users\001\...`。
8. `04-knowledge/structure/hierarchy/index.md`、`dimensions/README.md`、`01-domain/workflow-overrides.md` 仍写 23 维/67 Theme/75 Topic/440 KU。
9. `05-outputs/index/persons.md` 等仍写“尚无知识元”。

## 阶段 0 结论

基线可复现，机械校验与测试通过；知识层缺口集中在后 14 章的写回/摄入，派生层缺口来自上一轮中断后的未刷新。
