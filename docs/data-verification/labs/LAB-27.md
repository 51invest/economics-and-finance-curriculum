# LAB-27 组合风险：期限结构、相关性与 VaR

- 对应图表 / Chart: CHART-001 美国期限结构
- 数据快照 / Snapshot: `data/snapshots/2026-12-29/treasury-yield-curve.json`
- 核验档案 / Verification: `docs/data-verification/CHART-001.md`
- 许可 / Licence: U.S. Government work (public domain)

## 目标 / Objective

中文：用 2026-12-29 美债收益率曲线快照构建一个简化的“利率因子”风险实验：计算 3M/2Y/10Y 收益率的日度变化、相关性矩阵与历史模拟 VaR/最大回撤，并说明久期近似、非交易 gap、缺失值与“教学测算”边界。

English: Use the 2026-12-29 Treasury yield curve snapshot to build a simplified interest-rate factor risk lab: compute daily changes of 3M/2Y/10Y yields, a correlation matrix and historical-simulation VaR / maximum drawdown, and explain duration approximation, holiday gaps, missing values and the “teaching estimate” boundary.

## 步骤 / Steps

1. 打开快照，记录快照日期、观察期、观测数、原始 CSV 的 SHA-256 与许可；说明这些数据只在交易日发布。 / Open the snapshot; record date, observation window, count, raw CSV SHA-256 and licence; note that observations exist only on business days.
2. 计算三个期限的日度变化（百分点），报告样本量、均值、标准差、最小值、最大值与至少两个分位数；检查是否存在超过合理范围的异常跳变。 / Compute daily changes in percentage points for the three maturities; report n, mean, standard deviation, min, max and at least two quantiles; check for implausible jumps.
3. 计算 3M–2Y、2Y–10Y、3M–10Y 的 Pearson 相关矩阵，并说明“相关不等于因果”“窗口变化会改变相关”。 / Compute the Pearson correlation matrix for the three pairs and state that correlation is not causation and changes with the window.
4. 用一个简化久期假设（例如 2Y 久期 1.9、10Y 久期 8）估算 30 日 95% 历史模拟 VaR 与窗口最大回撤；说明这不是组合的真实损失预测。 / With a simple duration assumption (e.g. 2Y duration 1.9, 10Y duration 8), estimate 30-day 95% historical-simulation VaR and maximum drawdown; state that this is not a real portfolio loss forecast.
5. 写出 150–250 字结论：风险来自哪里、模型忽略了什么（凸性、信用利差、流动性、汇率），并给出至少一条稳健性检查。 / Write a 120–180 word conclusion: where risk comes from, what the model omits (convexity, credit spreads, liquidity, FX), and at least one robustness check.

## 交付物 / Deliverable

- 日度变化统计表与相关矩阵
- 简化 VaR / 最大回撤计算表与公式
- 中英双语结论与局限说明

## 评分要点 / Rubric

- 数据来源、窗口与许可记录完整（2 分）
- 统计量、相关矩阵与 VaR 可复算（3 分）
- 明确区分教学测算与真实组合风险（3 分）
- 说明模型假设与遗漏风险（2 分）