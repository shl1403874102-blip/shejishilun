# Checkpoint 08 — 阶段 4 升级（第33章重做）

- 时间：2026-11-30
- 范围：第33章（非洲，1900—1945）的 compact-v4 重新摄入、26 个 KU 写回与 D34 层级重挂。
- 动因：第33章原为 2026-11-29 的 20 个 pilot 候选机械写回，关系多为单一 `member_of`；本轮按第25/26/28/29章标准重读全文并升级。

## 处理包

| 项目 | 数值 |
|---|---:|
| source lines | 1095 |
| source blocks | 548 |
| 图版 | 12 |
| 候选 KU | 26（全部 approved） |
| 关系 | 38（全部 approved） |
| claim | 26（deferred） |
| 层级 | D34 + 3 Theme + 3 Topic |
| 新 KU | 6（20 张既有卡同名覆盖升级） |

- 原有 20 个 slug 全部保留并重写陈述/描述；新增：
  - `persons/louis-hubert-lyautey.md`（法属摩洛哥手工艺政策）
  - `events/tripoli-trade-fair.md`（意属利比亚殖民博览会）
  - `persons/h-v-meyerowitz.md`（阿奇莫塔艺术与手工艺）
  - `publications/bantu-world.md`（南非黑人报刊与摄影）
  - `political-entities/union-of-south-africa.md`（南非联邦）
  - `institutions/makerere-college.md`（乌干达工艺教育）
- 类型覆盖 15/15；slug 与既有 714 个 KU 无新增重复。
- 处理包通过 `validate_processing_package.py`：valid=true；L1–L1095 无缺口；unread=0。
- 关系写回时发现 `includes_unit → member_of → contains` 的逆向链不对称，已把“博览会包含罗马厅”改为 `contains`，避免 missing inverse。

## 备份

- 升级前处理包与 20 张 pilot 卡：`COPYS/_backup/ch33-upgrade-20261130/`。
- 本轮未删除任何知识元文件；6 个新 slug 为净新增。

## 验证

| 检查 | 结果 |
|---|---|
| KU 总数 | 720 |
| 处理包 | 35（ch33 为替换升级，不增包数） |
| Dimension / Theme / Topic | 36 / 108 / 116 |
| `validate_processing_package.py` | valid=true；548 blocks；L1–L1095 无缺口；unread=0 |
| `audit_content_quality.py` | 720 个 KU，总发现 0 |
| `audit_relation_consistency.py` | broken 0；invalid 0；missing inverse 0；weak 0；isolated 0；over-connected 1（殖民时期非洲文明作为层级枢纽，仅告警） |
| `audit_rule_drift.py` | 0 漂移 |
| `audit_repo.py --summary` | structural_health 120/130；dataflow 6/20（ch24、27 两个缺口）；traceability 9/20（claim 仍 deferred） |
| `pytest tests` | 全部通过（exit=0） |
| relation-index | 2614 条；explicit 608；inferred 2006 |
| knowledge graph | 720 nodes；1174 links |

## 状态边界

- 第33章 claim 全部 deferred；未做 Wikipedia/Wikidata 等外部权威核验。
- OCR 问题：页码与 running header 插入正文；专名转写不稳定（如“棕桐油/棕榈油”“法尔克/法尔克”）；正文改写，不逐字复用 OCR 原句。
- 图版：12 张目视核读；page_1_image_0 为近全黑开篇图。
- 全书仍未处理第24、27章；D25、D28 待建。
