# LAB-25 10-K 与 XBRL：公司财报核对与归一化

- 对应数据 / Dataset: SEC EDGAR 30 家美国上市公司 10-K 年报（紧凑快照 2026-12-29）/ 30 US SEC filers
- 数据快照 / Snapshot: `data/lab-snapshots/2026-12-29/companies-30.json`
- 参考终端 / Terminal: `https://terminal.51invest.com/#/compare`（实验站，独立）
- 许可 / Licence: SEC EDGAR 公开申报数据（以 SEC 原文为准）

## 目标 / Objective

中文：从 30 家公司快照中任选两家，回到 SEC 10-K 原文与 XBRL companyfacts 核对至少 3 个财年的营业收入、净利润、经营现金流；把最早共同财年归一为 100，计算 CAGR，并说明标签口径、财年截止日与一次性项目的边界。

English: Pick two companies from the 30-firm snapshot, verify revenue, net income and operating cash flow for at least three fiscal years against the original 10-K and SEC XBRL companyfacts, rebase the earliest common fiscal year to 100, compute CAGR, and document tag definitions, fiscal year-ends and one-off items.

## 步骤 / Steps

1. 打开 `data/lab-snapshots/2026-12-29/companies-30.json`，记录每家公司 CIK、财年、营收、净利润、经营现金流与 `revenueTag`；在 SEC EDGAR 找到对应 10-K 原文并记录提交日期。 / Open the snapshot, record CIK, fiscal years, revenue, net income, operating cash flow and `revenueTag`; locate the 10-K on SEC EDGAR and note the filing date.
2. 核对至少 3 个财年的数字：检查 XBRL 标签是否在年度间切换（如 Revenues 与 RevenueFromContractWithCustomerExcludingAssessedTax），确认单位与币种（美元）以及财年结束日。 / Verify at least three fiscal years, checking whether XBRL tags switched across years, and confirm units, currency and fiscal year-end dates.
3. 将两家公司共同财年对齐，把最早共同财年归一为 100，列出原值表、指数表与 CAGR；写出公式和舍入规则。 / Align common fiscal years, rebase the earliest common year to 100, and produce raw values, index values and CAGR with formulas and rounding rules.
4. 检查异常值：一次性资产出售、并购、重组费用或金融类公司不适用的营业利润口径；至少写出一个不能直接外推的年份。 / Check outliers: one-off asset sales, acquisitions, restructuring or non-applicable operating income for financial firms; name at least one year that should not be extrapolated.
5. 写出 150–250 字结论，区分数据事实、解释与不确定项；不要给出投资建议或目标价。 / Write a 120–180 word conclusion separating facts, interpretation and uncertainty; no investment advice or price targets.

## 交付物 / Deliverable

- 双向核对表（快照值 vs 10-K 原文 vs XBRL 标签）
- 归一化指数表与 CAGR 计算
- 一段中英双语结论与至少两条局限说明

## 评分要点 / Rubric

- 来源、CIK、财年与标签记录完整（2 分）
- 数字核对与归一化/CAGR 可复算（3 分）
- 区分事实与解释，说明口径与局限（3 分）
- 不提供投资建议（2 分）