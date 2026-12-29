# LAB-28 回测稳健性：样本外、成本与参数扰动

- 对应图表 / Chart: CHART-012 玉米与能源价格
- 数据快照 / Snapshot: `data/snapshots/2026-12-29/corn-wti.json`
- 核验档案 / Verification: `docs/data-verification/CHART-012.md`
- 许可 / Licence: World Bank Commodity Price Data (The Pink Sheet), CC BY 4.0

## 目标 / Objective

中文：用 CHART-012 的玉米与 WTI 月度价格（2024-01 至 2026-11，均归一为 2024-01=100）做一个“教学性”的回测稳健性实验：设计一个简单动量/均线规则，比较样本内与样本外表现，加入交易成本与参数扰动，说明为什么不能把一次回测当作可跟单策略。

English: Use the CHART-012 monthly corn and WTI prices (2024-01 to 2026-11, rebased to 100) for a teaching backtest-robustness lab: design a simple momentum/moving-average rule, compare in-sample and out-of-sample results, add trading costs and parameter perturbations, and explain why one backtest is not a strategy to copy.

## 步骤 / Steps

1. 打开快照，记录观察期、观测数、单位、指数化方法（2024-01 = 100）与许可；说明 35 个月度观测不足以支撑统计显著的成功策略。 / Open the snapshot; record window, count, units, rebasing method and licence; note that 35 monthly observations cannot establish a statistically significant winning strategy.
2. 冻结一个简单规则（例如“上月收益为正则持有下月，否则空仓”，或 3 个月均线），在 2024-01—2025-06 样本内选择参数，在 2025-07—2026-11 样本外只评估不调参。 / Freeze a simple rule (e.g. hold next month if last month return is positive, else cash; or 3-month moving average), choose parameters in-sample 2024-01—2025-06 and evaluate out-of-sample 2025-07—2026-11 without retuning.
3. 报告样本内/样本外的累计收益、年化收益、最大回撤与胜率；所有指标用同一公式与舍入规则。 / Report in-sample and out-of-sample cumulative return, annualised return, maximum drawdown and hit rate with identical formulas and rounding.
4. 加入交易成本（每次换仓 10/25 个基点）、延迟一 month 执行与参数小幅扰动，观察结果是否变为负收益或消失；至少报告一张稳健性网格表。 / Add trading costs (10/25 bp per switch), one-month delayed execution and small parameter perturbations; report whether results turn negative or vanish, with at least one robustness grid.
5. 写出 150–250 字结论：区分数据事实、教学规则与不确定性，明确“不构成投资建议”，并说明样本短、单一资产与过拟合风险。 / Write a 120–180 word conclusion separating facts, the teaching rule and uncertainty; state “not investment advice” and explain short sample, single asset and overfitting risks.

## 交付物 / Deliverable

- 冻结规则与样本内/样本外结果表
- 含成本、延迟与参数扰动的稳健性网格
- 中英双语结论与局限说明

## 评分要点 / Rubric

- 数据来源、窗口、指数化与许可记录完整（2 分）
- 规则在评估前冻结，样本外未调参（3 分）
- 成本/延迟/参数稳健性检验可复算（3 分）
- 明确教学边界、不提供投资建议（2 分）