<div align="center">

# Financial Statements Preparation & Analysis

### Microsoft Excel | Financial Accounting & Reporting

**Journal Entries · Trial Balance · Profit & Loss · Balance Sheet**

[View Excel Workbook](./Financial_Statements_Project_Solved.xlsx) · [Financial Results](#financial-results) · [Solutions & Troubleshooting](#solutions--troubleshooting)

</div>

---

## Executive Summary

A transaction-driven financial reporting model that transforms 495 illustrative double-entry journal records into reconciled annual financial statements for 2018–2020.

The project demonstrates account mapping, formula-based financial statement preparation, reconciliation controls and financial performance analysis.

| 2020 Revenue | 2020 Net Profit | 2020 Total Assets | Reconciliation Difference |
|---:|---:|---:|---:|
| **$5.83M** | **$1.12M** | **$5.83M** | **$0.00** |

![Financial performance overview](./01-financial-performance-overview.png)

*Figure 1. Management overview of sales, profit, margins and reconciliation.*

## Table of Contents

- [Project Overview](#project-overview)
- [Financial Results](#financial-results)
- [Key Business Insights](#key-business-insights)
- [Accounting Workflow](#accounting-workflow)
- [Excel Methodology](#excel-methodology)
- [Workbook Structure](#workbook-structure)
- [Validation & Limitations](#validation--limitations)
- [Solutions & Troubleshooting](#solutions--troubleshooting)
- [How to Use](#how-to-use)
- [Skills Demonstrated](#skills-demonstrated)

---

## Project Overview

The objective is to demonstrate how source journal transactions flow into financial statements through account mapping, input validation, annual aggregation and cumulative balance sheet reconciliation.

| Project scope | Details |
|---|---|
| Reporting period | 2018–2020 |
| Currency | Illustrative USD |
| Journal entries | 495 |
| Account codes | 22 |
| Territory codes / regions | 8 / 4 (including Corporate) |
| Workbook sheets | 7 |
| Tools | Microsoft Excel, SUMIFS, VLOOKUP, IF, IFERROR, COUNTIF, YEAR, conditional formatting and charts |

## Financial Results

### Profit and Loss Statement

![Profit and loss statement](./02-profit-and-loss-statement.png)

*Figure 2. Annual income, operating costs, financing costs and taxes.*

All monetary values are in USD.

| Metric | 2018 | 2019 | 2020 |
|---|---:|---:|---:|
| Sales | 3,955,200 | 4,891,200 | 5,827,200 |
| Cost of sales | 1,661,184 | 2,142,348 | 2,657,203 |
| **Gross profit** | **2,294,016** | **2,748,852** | **3,169,997** |
| Gross margin | 58.00% | 56.20% | 54.40% |
| Administration | 479,160 | 560,760 | 642,360 |
| Marketing | 236,460 | 314,460 | 392,460 |
| Sales and distribution | 312,420 | 361,620 | 410,820 |
| Operating expenses | 1,028,040 | 1,236,840 | 1,445,640 |
| Operating EBITDA | 1,265,976 | 1,512,012 | 1,724,357 |
| Depreciation | 150,000 | 175,200 | 200,400 |
| Amortization | 28,800 | 28,800 | 28,800 |
| Operating profit (EBIT) | 1,087,176 | 1,308,012 | 1,495,157 |
| Dividend income | 14,800 | 19,400 | 24,000 |
| Interest income | 10,800 | 13,800 | 16,800 |
| Interest expense | 55,200 | 47,400 | 39,600 |
| Profit before tax | 1,057,576 | 1,293,812 | 1,496,357 |
| Income tax expense | 264,394 | 323,453 | 374,089 |
| **Net profit** | **793,182** | **970,359** | **1,122,268** |
| Net margin | 20.05% | 19.84% | 19.26% |
| Year-on-year sales growth | — | 23.67% | 19.14% |

### Balance Sheet

![Balance sheet reconciliation](./03-balance-sheet-reconciliation.png)

*Figure 3. Cumulative year-end assets, liabilities and equity as at 31 December.*

| Metric (USD) | 2018 | 2019 | 2020 |
|---|---:|---:|---:|
| Cash and bank | 1,987,132 | 2,496,599 | 3,069,752 |
| Accounts receivable | 264,998 | 592,708 | 983,130 |
| Inventory | 276,867 | 604,577 | 977,518 |
| Current assets | 2,528,997 | 3,693,884 | 5,030,400 |
| Net property and equipment | 750,000 | 749,800 | 769,400 |
| Net intangible assets | 91,200 | 62,400 | 33,600 |
| **Total assets** | **3,370,197** | **4,506,084** | **5,833,400** |
| Accounts payable | 174,424 | 396,730 | 669,442 |
| Income tax payable | 47,591 | 105,813 | 173,149 |
| Current liabilities | 222,015 | 502,543 | 842,591 |
| Long-term loan | 555,000 | 440,000 | 305,000 |
| Total liabilities | 777,015 | 942,543 | 1,147,591 |
| Contributed capital | 1,800,000 | 1,800,000 | 1,800,000 |
| Retained earnings | 793,182 | 1,763,541 | 2,885,809 |
| Total equity | 2,593,182 | 3,563,541 | 4,685,809 |
| **Total liabilities and equity** | **3,370,197** | **4,506,084** | **5,833,400** |
| **Reconciliation difference** | **0** | **0** | **0** |

### Financial Ratio Analysis

The following supplementary ratios are calculated from workbook balances for this README.

| Indicator | 2018 | 2019 | 2020 |
|---|---:|---:|---:|
| Cost of sales / revenue | 42.00% | 43.80% | 45.60% |
| Current ratio | 11.39x | 7.35x | 5.97x |
| Quick ratio | 10.14x | 6.15x | 4.81x |
| Long-term loan / equity | 21.40% | 12.35% | 6.51% |

- **Current ratio:** Current assets / Current liabilities
- **Quick ratio:** (Cash + Accounts receivable) / Current liabilities
- **Loan-to-equity:** Long-term loan / Total equity

## Key Business Insights

- **Revenue expansion:** Sales increased by 47.33% between 2018 and 2020, while net profit grew by 41.49%.

- **Margin pressure:** Gross margin fell from 58.00% to 54.40%, a 3.60 percentage-point decline, as cost of sales consumed a larger share of revenue.

- **Profitability:** Net margin declined from 20.05% to 19.26% despite higher absolute profit.

- **Working capital:** Receivables and inventory grew faster than sales. Collection efficiency and inventory turnover warrant further investigation.

- **Liquidity:** Current and quick ratios declined, despite remaining above 1.0 in the sample. These ratios do not guarantee future cash availability.

- **Financing:** Long-term loan balances fell from $555,000 to $305,000, and the loan-to-equity ratio also declined.

## Accounting Workflow

**Journal → Reference Mapping → Input Validation → Annual Trial Balance → Profit and Loss → Cumulative Balance Sheet → Overview**

### Trial Balance

![Annual trial balance](./04-trial-balance.png)

*Figure 4. Annual signed net postings by account code, rather than cumulative closing balances.*

The Trial Balance reports debit movements as positive and credit movements as negative; the Journal stores a single positive amount per entry.
