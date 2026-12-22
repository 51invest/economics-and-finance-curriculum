# LAB-06 失业与通胀：可视化复算与稳健性检查

- 对应图表 / Chart: CHART-003 失业与通胀 / CHART-003
- 数据快照 / Snapshot: `data/snapshots/2026-11-04/unemployment-inflation.json`
- 核验档案 / Verification: `docs/data-verification/CHART-003.md`
- 许可 / Licence: BLS via FRED; attribution "Source: BLS via FRED" per https://fred.stlouisfed.org/legal (read 2026-11-04). The unemployment series is cleared for display and download; commercial redistribution is out of scope for this non-commercial publication.

## 目标 / Objective

中文：围绕 CHART-003（失业与通胀）完成可视化复算与稳健性检查，独立复算图表中的关键数值，说明单位、时间范围、缺失值与来源限制，不把估算或合成序列当作官方观测。

English: For CHART-003 (CHART-003), complete Visual replication and robustness checks, independently recompute key figures, and document units, time span, missing values and source limits without presenting estimates or synthetic series as official observations.

## 步骤 / Steps

1. 打开 data/snapshots/2026-11-04/unemployment-inflation.json，记录数据来源、抽取日期、频率、单位与许可。 / Open the snapshot or verification file, recording source, retrieval date, frequency, units and licence.
2. 计算样本量、起止日期、均值、最小值、最大值与关键分位数。 / Compute sample size, start/end dates, mean, minimum, maximum and key quantiles.
3. 复算 CHART-003 中至少两个标注数值或百分比变化，写出公式与舍入规则。 / Recompute at least two labelled values or percentage changes in CHART-003, showing formulas and rounding.
4. 检查异常值、断点、缺失值与季节/频率处理是否需要说明。 / Check outliers, breaks, missing values and seasonal/frequency handling.
5. 写出 150—250 字结论，区分数据事实、解释与不确定项。 / Write a 120–180 word conclusion separating data facts, interpretation and uncertainties.

## 交付物 / Deliverable

- 复算表（含公式与结果） / Replication table with formulas and results
- 一段中英双语结论 / A bilingual conclusion
- 至少一条稳健性或局限说明 / At least one robustness or limitation note

## 评分要点 / Rubric

- 数据来源、单位与许可记录完整（2 分 / 2 points）
- 数值复算正确且可追踪（2 分 / 2 points）
- 结论区分事实与解释并说明局限（2 分 / 2 points）
