# LAB-26 宏观数据 vintage：修订、缺失月份与口径

- 对应图表 / Chart: CHART-010 主要经济体通胀比较
- 数据快照 / Snapshot: `data/snapshots/2026-12-29/major-economies-cpi.json`
- 核验档案 / Verification: `docs/data-verification/CHART-010.md`
- 许可 / Licence: BIS / ECB / ONS 统计条条款，署名

## 目标 / Objective

中文：用 CHART-010 的 2026-12-29 快照与原始 BIS/ECB 文件，理解“宏观数据 vintage”（同一指标不同发布时间版本）以及缺失月份（例如美国 2026-10 单月缺失）为何不能被当成零值或插值；复算年度均值、变化与缺口，并写出对结论的影响。

English: Use the 2026-12-29 CHART-010 snapshot and raw BIS/ECB files to understand macro data vintages and why missing months (e.g. the missing US October 2026 observation) must not be treated as zero or interpolated; recompute averages, changes and gaps and discuss the impact on conclusions.

## 步骤 / Steps

1. 打开快照，记录来源、单位、频率、抽取时间与观察期；核对哪些月份缺失，列出缺口清单。 / Open the snapshot, record source, unit, frequency, retrieval time and observation window; list missing months explicitly.
2. 从原始 BIS 长表（`data/raw/bis/long-cpi.csv`）与 ECB HICP 文件（`data/raw/ecb/hicp-new.csv`）抽查至少 6 个观测值，确认快照与原始文件一致。 / Spot-check at least six observations against raw BIS and ECB files to confirm the snapshot matches.
3. 分别计算 2024-01 至最新月的均值、首末变化、年度均值；比较“剔除缺失月”与“按等间隔假设插值”的差异，说明为什么本仓库选择不插值。 / Compute mean, first-to-last change and annual averages from 2024-01 onward; compare dropping missing months with an interpolation assumption and explain why this project does not interpolate.
4. 找到至少一次口径变化（如 ECB ICP→HICP 流切换、美国 2026-10 缺失）并说明其对比较的影响；写出如果未来数据修订，哪些结论会改变。 / Identify at least one definition break (ECB ICP→HICP, US October 2026 gap) and its impact; state which conclusions would change after revisions.
5. 写出 150–250 字结论，区分可观察事实、口径选择与不确定性，不预测未来通胀。 / Write a 120–180 word conclusion separating facts, definitions and uncertainty; do not forecast inflation.

## 交付物 / Deliverable

- 缺失月份清单与抽查核对表
- 均值/变化复算表（含剔除 vs 插值对比）
- 中英双语结论与局限说明

## 评分要点 / Rubric

- 来源、单位、频率与观察期记录完整（2 分）
- 缺失值处理与复算可验证（3 分）
- 识别口径断点并说明对结论影响（3 分）
- 不做通胀预测（2 分）