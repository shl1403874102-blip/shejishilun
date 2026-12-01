# Checkpoint 01 — 阶段 1 完成

- 时间：2026-11-29 21:06
- 范围：文档/注册表一致性修复 + 全量派生投影重建；未新增知识。

## 变更

- `01-domain/index.md`：绝对路径改为 `.\.venv\Scripts\python.exe`；维度口径改为 24 个已支撑 + 5 个待写回。
- `01-domain/dimension-registry.md`：补 D24；新增“待写回维度”表；变更记录补第23章与待写回说明。
- `01-domain/workflow-overrides.md`：24 维 / 70 Theme / 78 Topic / 460 KU。
- `04-knowledge/structure/hierarchy/index.md`、`dimensions/README.md`、`themes/README.md`、`topics/README.md`：区分已支撑与机械计数。
- `d37-modern-asia-and-japanese-design.md`：修正 D34 非洲、D35 印度/缅甸、D36 中国/暹罗。
- `.gitignore`：补 `.pytest_cache/`。
- 按官方 refresh 顺序重建 relation-index、translation-index、知识图谱、discovery、skill registry、health/backlog、output gallery、projection manifest。

## 验证

| 检查 | 结果 |
|---|---|
| `audit_repo.py --json` | units=460；structural 120/130；dataflow 6/10；traceability 9/20 |
| `isolated_units` | 0（第23章关系已进入 relation-index） |
| `dataflow_issues` | 仅 ch34、ch35（预期） |
| `semantic_acceptance.total_packages` | 29 |
| `hierarchy_assignment.units_missing_any_assignment` | 0 |
| `frontmatter_missing / malformed` | 0 / 0 |
| `audit_content_quality.py` | 460 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken target 0；missing inverse 0；isolated 0 |
| `pytest tests` | 250 passed，16 subtests passed |
| relation-index | 1484 条；explicit 282；inferred 1202 |
| discovery candidates | 1546（含 6 个半成品包尚未写回的 360 个候选） |

## 环境说明

Git 未安装，`git init` 无法执行。已在改动前生成项目外备份：
`COPYS/_backup/workflow-pre-completion-20261129-210213.tar.gz`（229.7 MB）。
因此本轮不产生 Git 提交，`--check-generated` 改为“刷新后直接审计 + 测试”等价验证。
