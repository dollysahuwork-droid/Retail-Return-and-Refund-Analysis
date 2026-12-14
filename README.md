# Retail Returns & Refund Leakage Analysis

## 1. Project Overview

Product returns are more than an operational challenge. They can directly affect revenue, profitability, inventory management and customer experience.

This project explores retail and e-commerce return and refund data to understand where businesses are losing money, which products contribute to higher return rates, and how returns influence overall profitability.

Rather than focusing only on the number of returned orders, this analysis examines the financial impact behind returns and identifies opportunities for better business decisions.

## 2. Business Objectives

The primary objectives of this analysis are:

- Measure overall sales, return and refund performance.
- Identify products with unusually high return rates.
- Analyse the relationship between customer ratings and product returns.
- Evaluate profit leakage across product categories.
- Understand the major reasons behind customer returns.
- Identify high-sales products with relatively low profitability.
- Assess potential profit recovery through return-prevention scenarios.

## 3. Tools & Technologies

| Tool | Application |
|---|---|
| Python | Data cleaning and preprocessing |
| SQL | Data querying and analytical investigation |
| Power BI | Interactive dashboard development and visualization |

## 4. Data Preparation & Cleaning

The raw dataset was processed using Python to prepare the data for analysis.

The data preparation process included:

- Inspecting the original dataset.
- Identifying data-quality issues.
- Cleaning and preprocessing the data.
- Preparing the cleaned dataset for further analysis.
- Exporting the processed data for subsequent analysis.

Both the raw dataset and cleaned dataset are included in this repository to demonstrate the data preparation workflow.

## 5. Dashboard Analysis & Business Insights

### 5.1 Overall Performance – KPI Cards

**Business Question:** What is the overall financial and operational performance of the retail business?

**What the analysis examines:**

The KPI cards provide a consolidated view of important performance indicators, including sales, returns, refunds and profitability.

**Business Interpretation:**

These metrics establish an overall performance baseline and help identify areas requiring deeper investigation.

### 5.2 Customer Return Behaviour – Donut Chart

**Business Question:** How is return behaviour distributed across the customer or return categories represented in the dataset?

**What the chart reveals:**

The donut chart visualizes the distribution of the selected return-behaviour categories.

**Business Relevance:**

Understanding this distribution helps identify patterns that may require further investigation into customer experience and return management.

### 5.3 Product Rating vs Return Rate

**Business Question:** Are lower-rated products associated with higher return rates?

**Key Findings:**

| Product Rating | Return Rate |
|---|---:|
| 1 Star | 82.35% |
| 2 Stars | 71.12% |
| 3 Stars | 35.19% |
| 4 Stars | 8.64% |
| 5 Stars | 3.10% |
| Not Rated | 13.85% |

**What the data reveals:**

The return rate decreases substantially as product ratings increase. Products receiving one-star ratings have an 82.35% return rate, compared with 3.10% for five-star products.

**Business Interpretation:**

This pattern indicates a strong association between customer ratings and product returns. Lower ratings may signal potential issues involving product quality, inaccurate descriptions or unmet customer expectations.

**Recommended Action:**

Investigate low-rated products, examine recurring customer complaints and review product quality and descriptions to identify opportunities to reduce preventable returns.

### 5.4 Product-Level Performance – Scatter Plot

**Business Question:** Which products demonstrate concerning combinations of sales, profitability and return performance?

**What the chart examines:**

The scatter plot helps compare product-level performance and identify unusual observations.

**Business Interpretation:**

Products with strong sales but weaker profitability or concerning return performance may require closer investigation.

**Recommended Action:**

Review product pricing, costs, return patterns and profitability before making decisions about product performance.

### 5.5 Profit Leakage by Category

**Business Question:** Which product categories experience the greatest reduction in profit after accounting for returns?

**Key Findings:**

- Electronics showed the highest profit impact.
- Books showed the lowest profit impact.

**Calculation:**

Profit Leakage = Profit Before Returns - Profit After Returns

**What the analysis reveals:**

Comparing profitability before and after returns highlights the financial impact associated with returned products across different categories.

**Business Interpretation:**

Categories with greater profit leakage deserve closer attention because returns can reduce the financial contribution generated by their sales.

**Recommended Action:**

Prioritise categories with higher profit leakage and investigate product quality, return reasons and opportunities for return prevention.

### 5.6 High-Sales, Low-Profitability Products

**Business Question:** Do products generating higher sales necessarily contribute higher profits?

**What the analysis examines:**

This analysis identifies products where sales performance does not translate into proportionately strong profitability.

**Business Interpretation:**

Revenue alone does not provide a complete picture of product performance. Costs, discounts and return-related losses can influence the actual financial contribution of a product.

**Recommended Action:**

Review product-level costs, pricing strategies, discounts and profitability to identify products requiring commercial attention.

### 5.7 Return Reason Analysis

**Business Question:** What are the major reasons behind customer returns?

**What the analysis examines:**

The return reason analysis evaluates the recorded reasons for product returns to identify recurring issues and potential problem areas.

**Business Interpretation:**

Recurring return reasons can reveal gaps between customer expectations and actual product or service experiences.

**Recommended Action:**

Investigate frequently reported return reasons and improve product descriptions, quality checks and fulfilment processes where necessary.

### 5.8 Top 5 Products by Refund Impact

**Business Question:** Which five products account for the highest refund amounts?

**What the chart reveals:**

This visual highlights products with the greatest refund exposure and helps prioritise product-level investigation.

**Business Interpretation:**

Products generating high refund amounts deserve attention because they may represent significant financial exposure.

**Recommended Action:**

Investigate the return frequency, refund amounts and underlying return reasons associated with these products.

### 5.9 Return Prevention Savings Simulator

**Business Question:** How much potential profit could the business recover by reducing preventable returns?

**Scenarios Analysed:**

- 10% reduction in preventable returns.
- 20% reduction in preventable returns.
- 30% reduction in preventable returns.
- 50% reduction in preventable returns.

**What the simulator examines:**

The simulator evaluates different return-reduction scenarios to estimate their potential financial impact.

**Business Interpretation:**

It demonstrates how reducing preventable returns could contribute to improved profitability under different assumptions.

**Recommended Action:**

Businesses can use these scenarios to evaluate potential return-prevention strategies and prioritise initiatives based on their estimated financial benefits.

*Note: These scenarios represent hypothetical estimates based on the simulator's assumptions, not guaranteed savings.*

## 6. Key Business Recommendations

Based on the analysis, the following areas deserve management attention:

1. **Product Quality:** Investigate products with lower ratings and higher return rates.
2. **Category Profitability:** Prioritise categories experiencing significant profit leakage.
3. **Product Performance:** Review products generating high sales but relatively low profitability.
4. **Customer Experience:** Address recurring return reasons and improve product information.
5. **Refund Management:** Investigate products contributing the highest refund amounts.
6. **Return Prevention:** Evaluate different return-reduction scenarios to understand their potential financial benefits.

## 7. Project Files

| File | Description |
|---|---|
| Raw Dataset | Original retail returns and refunds dataset |
| Cleaned Dataset | Dataset processed using Python |
| Dashboard | Power BI dashboard and visual analysis |

## 8. Conclusion

The analysis highlights an important business reality: strong sales performance does not always translate into strong profitability when returns and refunds are not effectively managed.

By examining product ratings, return behaviour, category-wise profit leakage, refund exposure and product-level performance, this project explores how returns influence business outcomes.

The objective is to move beyond reporting return percentages and focus on understanding their financial implications, identifying potential problem areas and supporting more informed business decisions.

## Dashboard Preview

![Retail Returns & Refund Leakage Analysis](0fd9db02-4299-4656-a5be-b0749f096f3b.jpeg)
