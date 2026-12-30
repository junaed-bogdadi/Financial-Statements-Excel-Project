# Financial Statements Preparation & Analysis in Excel

**Journal Entries · Trial Balance · Profit & Loss · Balance Sheet · Financial Reconciliation**

An Excel-based financial accounting and reporting project that converts illustrative double-entry transactions into linked annual financial statements and evaluates profitability, liquidity and financial position across 2018–2020.

[View Excel Workbook](./Financial_Statements_Project_Solved.xlsx) | [Financial Results](#financial-results) | [Validation & Limitations](#validation--limitations) | [Solutions & Troubleshooting](#solutions--troubleshooting)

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

## Financial Performance Overview

![Financial performance overview](./01-financial-performance-overview.png)

*Figure 1. Annual sales, operating profit, net profit, margins and reconciliation indicators.*

| 2020 highlights | Result |
|---|---:|
| Sales | $5,827,200 |
| Net profit | $1,122,268 |
| Net profit margin | 19.26% |
| Total assets | $5,833,400 |
| Balance sheet difference | $0 |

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

Only journal rows marked OK are included in the annual aggregation.

| Independent journal check | 2018 | 2019 | 2020 |
|---|---:|---:|---:|
| Journal entries | 167 | 164 | 164 |
| Total debit postings (USD) | 17,036,888 | 17,100,879 | 20,576,866 |
| Total credit postings (USD) | 17,036,888 | 17,100,879 | 20,576,866 |
| Debit less credit | 0 | 0 | 0 |

Each journal row represents one debit and one credit of the same amount. Posting totals measure transaction volume, not sales or profit.

### From Journal to Balance Sheet

![Journal entry tracing and balance sheet reconciliation](./05-journal-to-balance-sheet.png)

*Figure 5. Transaction-level trace and reconciliation of year-end balances.*

Example: JE-0006, dated 28 January 2018.

| Posting | Account code | Account | USD |
|---|---|---|---:|
| Debit | 1100 | Accounts receivable | 196,143 |
| Credit | 4010 | Sales | 196,143 |

Territory: USA → United States → North America.

The debit increases accounts receivable, and the credit increases revenue. The P&L reverses the signed revenue balance for presentation. The balance sheet accumulates balance-sheet account movements through each year-end.

## Excel Methodology

| Calculation | Logic |
|---|---|
| Account and region mapping | Exact-match VLOOKUP with IFERROR |
| Reporting year | YEAR of posting date |
| Input status | IF, OR and COUNTIF checks |
| Annual account movement | SUMIFS of valid debit amounts minus valid credit amounts |
| Gross profit | Sales − Cost of sales |
| Operating EBITDA | Gross profit − Operating expenses |
| EBIT | Operating EBITDA − Depreciation − Amortization |
| Net profit | EBIT + Dividend income + Interest income − Interest expense − Income tax expense |
| Retained earnings | Cumulative net profit; no owner distributions in the sample |
| Balance sheet reconciliation | Total assets − (Total liabilities + Equity), rounded to cents |

The Trial Balance columns represent annual net movements. The Profit and Loss statement uses each year's activity, whereas the Balance Sheet accumulates movements from 2018 through the reporting year.

## Workbook Structure

| Worksheet | Purpose |
|---|---|
| Overview | Financial highlights, trend chart and control indicators |
| Profit and Loss | Annual profitability and margin calculations |
| Balance Sheet | Cumulative financial position and reconciliation |
| Trial Balance | Signed annual account-level postings |
| Journal | Source entries, calculated mappings and input status |
| Reference | Chart of accounts and territory mapping |
| Project Solution | Worked transaction trace and reconciliation guidance |

## Validation & Limitations

### Validation Results

- 495 populated journal entries with 495 unique IDs.
- All populated rows have OK status; no rows are marked Review.
- Independent aggregation of the journal matches all 22 account balances for all three years.
- Independently recomputed annual net profit matches the P&L.
- Balance sheet assets equal liabilities plus equity in each reporting year.

### Important Limitations

- This is an illustrative learning project using sample USD transactions, not audited company accounts or a claim of IFRS/GAAP compliance.
- Zero trial balance and balance sheet differences establish arithmetic consistency, not completeness, correct classification or the existence of underlying transactions.
- Rows marked Review are excluded from statements; always inspect the review count alongside reconciliation results.
- The workbook uses fixed journal rows 6–650 and reporting years 2018–2020. Additional rows or years require extending the workbook formulas and controls.
- A single debit and credit per row is a simplified model; compound entries and more detailed accounting requirements need an expanded design.
- Income tax is illustrative; no standalone cash flow statement is included. Changes in cash balances are not a substitute for cash flow reporting.
- The supplementary ratio analysis is documented in this README, not added to the workbook.

## Solutions & Troubleshooting

| Issue or Reporting Risk | Recommended Solution |
|---|---|
| Annual postings mistaken for closing balances | Use annual movement for the P&L; accumulate balance-sheet accounts through the reporting year. |
| Negative revenue in the signed Trial Balance | Reverse the net credit sign when presenting revenue in the P&L. |
| Invalid or duplicate journal entries omitted | Inspect the Review status, correct the source entry in a separate working copy, and recalculate. |
| Zero reconciliation mistaken for complete accuracy | Review account classification and source completeness separately; a zero balance is an arithmetic control only. |
| Growth interpreted without profitability context | Compare sales growth with gross margin, net margin and cost-of-sales ratios. |
| Cash balance mistaken for cash flow | Distinguish year-end cash balances from a formal cash flow statement. |
| Journal rows beyond the supported range | Extend aggregation and validation ranges before using rows beyond 650; the original workbook remains unchanged. |

### Control Formulas

**Journal Review Count**

`=COUNTIF(Journal!$M$6:$M$650,"Review")`

**Trial Balance Check (2018)**

`=SUM(E6:E27)`

**Balance Sheet Reconciliation (2018)**

`=ROUND(C13-C26,2)`

Expected results for the supplied sample: zero for all three controls.

The review count covers the entire supported journal range, while the other two examples refer to 2018. Repeat the reconciliation checks for 2019 and 2020 using the corresponding columns.

If a control fails, first inspect the Journal status and Reference mappings, then trace the relevant account
