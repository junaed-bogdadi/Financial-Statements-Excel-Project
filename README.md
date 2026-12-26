<h1 align="center">
Financial Statements Preparation & Performance Analysis
</h1>

<h3 align="center">
Microsoft Excel | Financial Reporting | Accounting Analytics
</h3>

<p align="center">
An end-to-end financial reporting project transforming journal-level
transactions into structured financial statements, profitability insights,
and reconciled financial reports.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Microsoft%20Excel-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white">
  <img src="https://img.shields.io/badge/Financial-Reporting-14213D?style=for-the-badge">
  <img src="https://img.shields.io/badge/Data-Analytics-0078D4?style=for-the-badge">
  <img src="https://img.shields.io/badge/Period-2018--2020-555555?style=for-the-badge">
</p>

<p align="center">
  <a href="./Financial_Statements_Project_Solved.xlsx">
    <strong>Explore Excel Workbook</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="#financial-performance-overview">
    <strong>Financial Performance</strong>
  </a>
  &nbsp; | &nbsp;
  <a href="#key-business-insights">
    <strong>Business Insights</strong>
  </a>
</p>

---

## Executive Summary

This project demonstrates a complete formula-driven financial
reporting workflow in Microsoft Excel using simulated business
transactions covering the financial years 2018–2020.

The model integrates double-entry accounting, account classification,
journal validation, Trial Balance preparation, Profit and Loss
reporting, Balance Sheet construction, and financial performance
evaluation within a structured Excel workbook.

The primary objective is to transform transaction-level accounting
data into meaningful financial information while maintaining
consistency, accuracy, and traceability.

### Project Highlights

| Key Performance Indicator | Result |
|:---|---:|
| Financial Years Analyzed | 3 |
| Journal Entries | 495 |
| Account Codes | 22 |
| Worksheets | 7 |
| 2020 Total Revenue | **$5,827,200** |
| 2020 Gross Profit | **$3,169,997** |
| 2020 Operating Profit | **$1,495,157** |
| 2020 Net Profit | **$1,122,268** |
| 2020 Total Assets | **$5,833,400** |
| Balance Sheet Difference | **$0.00** |
| Journal Rows Requiring Review | **0** |

*All financial figures are based on illustrative USD transactions.*

---

## Financial Performance Overview

![Financial Performance Overview](./01-financial-performance-overview.png)

> Sales and net profit increased throughout the analysis period.
> However, declining profitability margins indicate increasing
> cost pressure despite continued revenue growth.

---

## Table of Contents

- [Business Problem](#business-problem)
- [Project Objectives](#project-objectives)
- [Dataset Overview](#dataset-overview)
- [Workbook Architecture](#workbook-architecture)
- [Financial Reporting Workflow](#financial-reporting-workflow)
- [Journal Entry and Account Mapping](#journal-entry-and-account-mapping)
- [Trial Balance Preparation](#trial-balance-preparation)
- [Profit and Loss Analysis](#profit-and-loss-analysis)
- [Balance Sheet Analysis](#balance-sheet-analysis)
- [Excel Formula Methodology](#excel-formula-methodology)
- [Financial Reconciliation](#financial-reconciliation)
- [Data Quality and Validation](#data-quality-and-validation)
- [Key Business Insights](#key-business-insights)
- [Business Recommendations](#business-recommendations)
- [Skills Demonstrated](#skills-demonstrated)
- [Repository Structure](#repository-structure)
- [Project Author](#project-author)

---

## Business Problem

Organizations generate numerous financial transactions
that must be accurately classified, recorded, aggregated,
and transformed into financial statements.

Manual reporting can introduce calculation errors,
incorrect account classification, inconsistent financial
figures, and reconciliation difficulties.

This project addresses these challenges through an
interconnected Excel reporting model that supports
transaction-level traceability, automated calculations,
financial validation, and management reporting.

---

## Project Objectives

- Prepare financial statements from journal-level data.
- Apply double-entry accounting principles.
- Build a structured Chart of Accounts.
- Map debit and credit codes to relevant accounts.
- Classify transactions by territory and geographical region.
- Automate annual account-level calculations.
- Prepare and reconcile the Trial Balance.
- Develop annual Profit and Loss statements.
- Construct cumulative year-end Balance Sheets.
- Analyze revenue growth and profitability.
- Implement transaction-level data validation.
- Identify business performance trends and financial risks.

---

## Dataset Overview

| Dataset Information | Description |
|:---|:---|
| Data Type | Simulated Accounting Transactions |
| Analysis Period | 2018–2020 |
| Currency | USD |
| Journal Entries | 495 |
| Unique Account Codes | 22 |
| Territory Codes | 8 |
| Geographical Regions | 4, including Corporate |
| Reporting Frequency | Annual |
| Primary Tool | Microsoft Excel |

### Financial Transaction Categories

- Cash and credit sales
- Accounts receivable collections
- Inventory purchases
- Supplier payments
- Administrative expenses
- Marketing expenses
- Sales and distribution expenses
- Depreciation and amortization
- Interest income and expenses
- Dividend income
- Loan repayments
- Income tax transactions
- Capital contributions

---

## Workbook Architecture

| Worksheet | Analytical Purpose |
|:---|:---|
| Overview | Financial KPIs, performance chart, and reconciliation summary |
| Profit and Loss | Annual revenue, expenses, and profitability calculations |
| Balance Sheet | Assets, liabilities, equity, and retained earnings |
| Trial Balance | Annual account-level debit and credit aggregation |
| Journal | General journal and transaction-level validation |
| Reference | Chart of Accounts and territory mapping |
| Project Solution | Worked solutions, reconciliation, and analytical findings |

---

## Financial Reporting Workflow

```mermaid
flowchart TD
    A[General Journal] --> B[Account Classification]
    C[Chart of Accounts] --> B
    D[Territory Reference] --> B
    B --> E[Data Validation]
    E --> F[Trial Balance]
    F --> G[Profit and Loss Statement]
    F --> H[Balance Sheet]
    G --> I[Retained Earnings]
    I --> H
    G --> J[Financial Overview]
    H --> J
    J --> K[Business Insights]
```

The reporting model follows a structured accounting process,
from recording individual transactions to preparing
reconciled financial statements.

---

## Journal Entry and Account Mapping

The General Journal stores individual business transactions
using a standardized double-entry accounting structure.

### Journal Data Structure

| Field | Purpose |
|:---|:---|
| Journal ID | Unique transaction identifier |
| Posting Date | Transaction date |
| Description | Nature of transaction |
| Territory | Market or business location |
| Debit Code | Debit account identifier |
| Credit Code | Credit account identifier |
| Amount | Transaction value |
| Year | Derived reporting year |
| Debit Account | Mapped debit account name |
| Credit Account | Mapped credit account name |
| Region | Mapped geographical region |
| Input Status | Transaction validation result |

### Chart of Accounts Classification

| Account Class | Example Accounts |
|:---|:---|
| Assets | Cash, Receivables, Inventory, Property and Equipment |
| Liabilities | Accounts Payable, Tax Payable, Long-Term Loan |
| Equity | Contributed Capital |
| Revenue | Sales, Dividend Income, Interest Income |
| Expenses | Cost of Sales, Marketing, Administration, Tax |

### Practical Double-Entry Example

| Transaction Detail | Value |
|:---|:---|
| Journal Entry | JE-0006 |
| Posting Date | 28 January 2018 |
| Transaction Type | Credit Sales |
| Debit Account | 1100 — Accounts Receivable |
| Credit Account | 4010 — Sales |
| Transaction Amount | $196,143 |
| Territory | USA |
| Region | North America |

This transaction increases accounts receivable
and sales revenue by the same amount,
maintaining the double-entry accounting principle.

---

## Trial Balance Preparation

The Trial Balance aggregates all valid journal transactions
by account code and financial year.

![Trial Balance Preparation](./04-trial-balance.png)

### Accounting Sign Convention

- Debit postings are represented as positive amounts.
- Credit postings are represented as negative amounts.
- Annual net postings are calculated as total debits
  minus total credits.
- Invalid journal rows are excluded from the calculation.

### Trial Balance Reconciliation

| Financial Year | Net Postings Difference | Status |
|:---:|---:|:---|
| 2018 | $0.00 | Reconciled |
| 2019 | $0.00 | Reconciled |
| 2020 | $0.00 | Reconciled |

The zero difference demonstrates that the included
debit and credit postings are mathematically balanced.

---

## Profit and Loss Analysis

The Profit and Loss statement measures revenue,
cost of sales, operating expenses, financing costs,
taxation, and net profitability.

![Profit and Loss Statement](./02-profit-and-loss-statement.png)

### Annual Income Statement

| Financial Metric | 2018 | 2019 | 2020 |
|:---|---:|---:|---:|
| Sales Revenue | 3,955,200 | 4,891,200 | 5,827,200 |
| Cost of Sales | 1,661,184 | 2,142,348 | 2,657,203 |
| **Gross Profit** | **2,294,016** | **2,748,852** | **3,169,997** |
| Administration | 479,160 | 560,760 | 642,360 |
| Marketing | 236,460 | 314,460 | 392,460 |
| Sales and Distribution | 312,420 | 361,620 | 410,820 |
| Total Operating Expenses | 1,028,040 | 1,236,840 | 1,445,640 |
| **Operating EBITDA** | **1,265,976** | **1,512,012** | **1,724,357** |
| Depreciation | 150,000 | 175,200 | 200,400 |
| Amortization | 28,800 | 28,800 | 28,800 |
| **Operating Profit (EBIT)** | **1,087,176** | **1,308,012** | **1,495,157** |
| Dividend Income | 14,800 | 19,400 | 24,000 |
| Interest Income | 10,800 | 13,800 | 16,800 |
| Interest Expense | 55,200 | 47,400 | 39,600 |
| Profit Before Tax | 1,057,576 | 1,293,812 | 1,496,357 |
| Income Tax | 264,394 | 323,453 | 374,089 |
| **Net Profit** | **793,182** | **970,359** | **1,122,268** |

*All amounts are expressed in USD.*

### Profitability and Growth Analysis

| Financial KPI | 2018 | 2019 | 2020 |
|:---|---:|---:|---:|
| Sales Growth | N/A | 23.67% | 19.14% |
| Gross Profit Margin | 58.00% | 56.20% | 54.40% |
| Net Profit Margin | 20.05% | 19.84% | 19.26% |
| Cost of Sales / Revenue | 42.00% | 43.80% | 45.60% |

### Key Finding

Although sales and net profit increased each year,
gross profit margin declined from 58.00% to 54.40%.

The increasing proportion of cost of sales indicates
that revenue growth was accompanied by rising cost pressure.

---

## Balance Sheet Analysis

The Balance Sheet presents the financial position
at the end of each reporting year.

![Balance Sheet and Reconciliation](./03-balance-sheet-reconciliation.png)

### Assets

| Asset Category | 2018 | 2019 | 2020 |
|:---|---:|---:|---:|
| Cash and Bank | 1,987,132 | 2,496,599 | 3,069,752 |
| Accounts Receivable | 264,998 | 592,708 | 983,130 |
| Inventory | 276,867 | 604,577 | 977,518 |
| Total Current Assets | 2,528,997 | 3,693,884 | 5,030,400 |
| Property and Equipment, Net | 750,000 | 749,800 | 769,400 |
| Intangible Assets, Net | 91,200 | 62,400 | 33,600 |
| **Total Assets** | **3,370,197** | **4,506,084** | **5,833,400** |

### Liabilities and Equity

| Financial Metric | 2018 | 2019 | 2020 |
|:---|---:|---:|---:|
| Accounts Payable | 174,424 | 396,730 | 669,442 |
| Income Tax Payable | 47,591 | 105,813 | 173,149 |
| Total Current Liabilities | 222,015 | 502,543 | 842,591 |
| Long-Term Loan | 555,000 | 440,000 | 305,000 |
| Total Liabilities | 777,015 | 942,543 | 1,147,591 |
| Contributed Capital | 1,800,000 | 1,800,000 | 1,800,000 |
| Retained Earnings | 793,182 | 1,763,541 | 2,885,809 |
| Total Equity | 2,593,182 | 3,563,541 | 4,685,809 |
| **Total Liabilities and Equity** | **3,370,197** | **4,506,084** | **5,833,400** |

*All amounts are expressed in USD.*

The financial statements maintain the fundamental
accounting equation:

**Assets = Liabilities + Equity**

---

## Excel Formula Methodology

The workbook uses interconnected Excel formulas to
automate financial calculations, account mapping,
and reconciliation.

### Reporting Year Extraction

```excel
=IF(C11="","",IFERROR(YEAR(C11),0))
```

Extracts the financial reporting year from the posting date.

### Debit Account Mapping

```excel
=IF(COUNTA(B11:H11)=0,"",
IFERROR(VLOOKUP(F11,Reference!$B$6:$E$27,2,FALSE),"Unmapped"))
```

Maps the debit code to its corresponding account name.

### Credit Account Mapping

```excel
=IF(COUNTA(B11:H11)=0,"",
IFERROR(VLOOKUP(G11,Reference!$B$6:$E$27,2,FALSE),"Unmapped"))
```

### Geographic Region Mapping

```excel
=IF(COUNTA(B11:H11)=0,"",
IFERROR(VLOOKUP(E11,Reference!$G$6:$I$13,3,FALSE),"Unmapped"))
```

### Trial Balance Calculation

```excel
=SUMIFS(Journal!$H$6:$H$650,
Journal!$F$6:$F$650,$B6,
Journal!$I$6:$I$650,E$5,
Journal!$M$6:$M$650,"OK")
-
SUMIFS(Journal!$H$6:$H$650,
Journal!$G$6:$G$650,$B6,
Journal!$I$6:$I$650,E$5,
Journal!$M$6:$M$650,"OK")
```

Aggregates valid debit and credit postings by
account code and financial year.

### Gross Profit Calculation

```excel
=C7-C8
```

### Gross Profit Margin

```excel
=IF(C7=0,"—",C9/C7)
```

### Operating EBITDA

```excel
=C9-C16
```

### Operating Profit (EBIT)

```excel
=C17-SUM(C18:C19)
```

### Net Profit Calculation

```excel
=C26-C27
```

### Net Profit Margin

```excel
=IF(C7=0,"—",C28/C7)
```

### Year-over-Year Sales Growth

```excel
=IF(C6=0,"—",D6/C6-1)
```

### Cumulative Retained Earnings

```excel
=SUM('Profit and Loss'!$C28:E28)
```

### Balance Sheet Verification

```excel
=ROUND(E13-E26,2)
```

---

## Financial Calculation Framework

| Financial Metric | Calculation Method |
|:---|:---|
| Trial Balance | Total Debits − Total Credits |
| Gross Profit | Revenue − Cost of Sales |
| Gross Margin | Gross Profit / Revenue |
| Operating Expenses | Administration + Marketing + Distribution |
| Operating EBITDA | Gross Profit − Operating Expenses |
| EBIT | EBITDA − Depreciation − Amortization |
| Profit Before Tax | EBIT + Other Income − Interest Expense |
| Net Profit | Profit Before Tax − Income Tax |
| Net Margin | Net Profit / Revenue |
| Revenue Growth | (Current Revenue / Previous Revenue) − 1 |
| Retained Earnings | Cumulative Net Profit, with no distributions |
| Total Equity | Contributed Capital + Retained Earnings |
| Balance Sheet Difference | Assets − Liabilities − Equity |

---

## Financial Reconciliation

![Journal to Balance Sheet Reconciliation](./05-journal-to-balance-sheet.png)

### Financial Statement Verification

| Reconciliation Metric | 2018 | 2019 | 2020 |
|:---|---:|---:|---:|
| Annual Net Postings | 0.00 | 0.00 | 0.00 |
| Total Assets | 3,370,197 | 4,506,084 | 5,833,400 |
| Total Liabilities | 777,015 | 942,543 | 1,147,591 |
| Contributed Capital | 1,800,000 | 1,800,000 | 1,800,000 |
| Retained Earnings | 793,182 | 1,763,541 | 2,885,809 |
| Total Liabilities and Equity | 3,370,197 | 4,506,084 | 5,833,400 |
| **Balance Sheet Difference** | **0.00** | **0.00** | **0.00** |

### Retained Earnings Reconciliation

For 2020:

```text
2018 Net Profit     = $793,182
2019 Net Profit     = $970,359
2020 Net Profit     = $1,122,268
--------------------------------
Retained Earnings   = $2,885,809
```

The model accumulates annual net profit
because no owner distributions are included
in the sample dataset.

---

## Data Quality and Validation

The workbook incorporates formula-based validation
to identify incomplete or invalid journal transactions.

### Validation Rules

- Missing mandatory transaction fields
- Invalid posting dates
- Non-numeric transaction amounts
- Non-positive transaction amounts
- Reporting years outside the analysis period
- Duplicate Journal IDs
- Identical debit and credit account codes
- Unmapped debit accounts
- Unmapped credit accounts
- Unmapped geographical territories

### Journal Review Formula

```excel
=COUNTIF(Journal!$M$6:$M$650,"Review")
```

### Error Handling Test

The worked solution demonstrates temporarily entering
an invalid debit account code and observing the
transaction validation status.

| Scenario | Debit Code | Lookup Result | Input Status |
|:---|:---:|:---|:---|
| Original Entry | 1100 | Accounts Receivable | OK |
| Temporary Test | 9999 | Unmapped | Review |
| Restored Entry | 1100 | Accounts Receivable | OK |

Invalid transactions are excluded from financial reporting
until corrected.

> A balanced Trial Balance alone does not establish
> transaction completeness. Both debit and credit postings
> may be excluded when a transaction is invalid.
> Therefore, journal validation and reconciliation checks
> must be monitored together.

---

## Key Business Insights

### 1. Consistent Revenue Growth

Sales revenue increased from $3.96 million in 2018
to $5.83 million in 2020, demonstrating continued
growth throughout the reporting period.

### 2. Increasing Net Profit

Net profit increased from $793,182 in 2018
to $1,122,268 in 2020.

### 3. Declining Profitability Margins

Gross margin declined from 58.00% to 54.40%,
while net margin declined from 20.05% to 19.26%.

### 4. Increasing Cost Pressure

Cost of sales increased from 42.00% of revenue
in 2018 to 45.60% in 2020.

This highlights the importance of cost management
alongside revenue growth.

### 5. Working Capital Expansion

Accounts receivable and inventory increased substantially,
indicating a need to monitor collection efficiency
and inventory management.

### 6. Reduced Long-Term Debt

Long-term loans decreased from $555,000 in 2018
to $305,000 in 2020.

### 7. Reconciled Financial Statements

The accounting equation reconciles with a zero difference
for all three financial years in the supplied model.

---

## Business Recommendations

| Business Area | Recommended Action |
|:---|:---|
| Revenue Growth | Maintain sales growth while monitoring profitability |
| Cost Management | Investigate increasing cost-of-sales ratios |
| Accounts Receivable | Review customer collection efficiency |
| Inventory | Evaluate stock turnover and inventory requirements |
| Debt Management | Monitor borrowing costs and repayment performance |
| Financial Reporting | Maintain regular reconciliation procedures |
| Data Quality | Correct flagged transactions before reporting |
| Business Monitoring | Track revenue, gross margin, and net margin together |

---

## Tools and Techniques

| Excel Function / Feature | Application |
|:---|:---|
| VLOOKUP | Account and territory mapping |
| SUMIFS | Conditional transaction aggregation |
| COUNTIF | Duplicate and review-status detection |
| IF | Conditional calculations |
| IFERROR | Lookup error handling |
| COUNTA | Mandatory field validation |
| YEAR | Financial year extraction |
| ISNUMBER | Numeric data validation |
| OR / NOT | Transaction validation logic |
| SUM | Financial statement aggregation |
| ROUND | Reconciliation precision |
| Cross-Sheet References | Integrated financial reporting |
| Excel Charts | Revenue and profitability visualization |

---

## Skills Demonstrated

| Technical Skills | Financial and Analytical Skills |
|:---|:---|
| Advanced Microsoft Excel | Double-Entry Accounting |
| Excel Formula Development | Financial Statement Preparation |
| Data Transformation | Chart of Accounts Classification |
| Lookup Functions | Trial Balance Preparation |
| Conditional Aggregation | Profit and Loss Analysis |
| Data Quality Management | Balance Sheet Analysis |
| Formula-Based Reporting | Financial Reconciliation |
| Excel Data Visualization | Revenue and Profitability Analysis |
| Cross-Sheet Data Integration | Business Performance Evaluation |
| Error Handling | Accounting Data Validation |

---

## How to Explore the Project

1. Download the [Excel workbook](./Financial_Statements_Project_Solved.xlsx).
2. Open the file in Microsoft Excel.
3. Review the **Overview** worksheet.
4. Explore the transaction-level **Journal**.
5. Review the **Reference** account mappings.
6. Inspect the **Trial Balance** calculations.
7. Analyze the **Profit and Loss** statement.
8. Review the **Balance Sheet** reconciliation.
9. Explore the **Project Solution** worksheet.
10. Test journal validation on a separate working copy.

---

## Repository Structure

```text
Financial-Statements-Excel-Project/
│
├── README.md
├── Financial_Statements_Project_Solved.xlsx
├── 01-financial-performance-overview.png
├── 02-profit-and-loss-statement.png
├── 03-balance-sheet-reconciliation.png
├── 04-trial-balance.png
└── 05-journal-to-balance-sheet.png
```

---

## Project Scope and Limitations

- The project uses simulated financial transactions.
- All monetary figures are expressed in illustrative USD.
- Tax calculations are based on classroom assumptions.
- No owner distributions are included in the dataset.
- The Trial Balance shows annual net postings,
  while the Balance Sheet presents cumulative year-end balances.
- The workbook contains a Profit and Loss Statement and Balance Sheet;
  a separate Cash Flow Statement is outside the project scope.
- This is an educational and professional portfolio project,
  not an audited financial report.

---

## Project Author

### Junaed Bogdadi

**Focus Areas:** Data Analytics, Microsoft Excel,
Financial Reporting, Accounting Analytics,
and Business Intelligence.

<p align="center">
  <a href="https://github.com/junaed-bogdadi">
    <img src="https://img.shields.io/badge/GitHub-Junaed%20Bogdadi-181717?style=for-the-badge&logo=github">
  </a>
</p>

---

<p align="center">
<strong>
From Financial Transactions to Actionable Business Insights
</strong>
</p>

<p align="center">
Microsoft Excel • Financial Reporting • Accounting Analytics • Data Analytics
</p>
