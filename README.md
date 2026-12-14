# Greggs plc (LSE: GRG) 3-Statement Forecast and DCF Valuation Model

A UK corporate and commercial finance portfolio project analyzing Greggs plc (FTSE 250) across three historical audited years (FY2023A to FY2025A) and a three-year forecast (FY2026E to FY2028E), built under IFRS and FAST modeling standards.

## Project Overview

This repository contains an integrated, macro-free 3-statement financial model, working capital analysis, and unlevered DCF valuation for Greggs plc, accompanied by a 1-page commercial executive memo and supporting annual report extraction templates.

The model is designed to answer three commercial questions:
1. Why did unlevered free cash flow dip in FY2024 and FY2025 despite revenue crossing £2.0bn?
2. How resilient are Greggs' operating margins and working capital cycle to UK wage and ingredient inflation?
3. What is the commercial cash flow outlook and implied valuation from FY2026E to FY2028E as supply-chain CapEx tapers?

## Key Financial Findings (Base Case)

| Metric (£m unless stated) | FY2023A | FY2024A | FY2025A | FY2026E | FY2027E | FY2028E |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Closing Shop Estate | 2,473 | 2,618 | 2,739 | 2,859 | 2,979 | 3,099 |
| Total Revenue (£m) | 1,809.6 | 2,014.4 | 2,151.2 | 2,301.6 | 2,470.1 | 2,646.7 |
| Underlying EBIT (£m) | 171.7 | 195.3 | 187.5 | 202.5 | 227.3 | 251.4 |
| Underlying EBIT Margin | 9.5% | 9.7% | 8.7% | 8.8% | 9.2% | 9.5% |
| Cash CapEx (£m) | 198.1 | 240.9 | 285.4 | 200.0 | 160.0 | 165.0 |
| Unlevered Free Cash Flow (£m) | 69.3 | 27.3 | 3.5 | 64.1 | 131.8 | 163.4 |

- **Supply-Chain CapEx Cycle:** Revenue grew +6.8% YoY in FY2025A to £2,151.2m, while unlevered free cash flow compressed to £3.5m because Cash CapEx peaked at £285.4m to fund automated National Distribution Centres in Derby and Kettering alongside net store openings.
- **Inflation and Working Capital:** Gross margin held at 61.5% in FY2025A, and a structurally negative Cash Conversion Cycle (-31.4 days in FY2025A) meant suppliers funded working capital. However, UK National Living Wage and Employer NI increases compressed Underlying EBIT margin from 9.7% (FY2024A) to 8.7% (FY2025A).
- **Valuation Summary:** Under Base Case assumptions (8.8% WACC, 2.5% terminal growth, 25% UK Corporation Tax), the unlevered DCF implies an Enterprise Value of £2,361.4m and an Equity Value of £2,407.2m (including £45.8m FY2025A Net Cash). Two-way sensitivity testing across WACC (7.8% to 9.8%) and FY2028E EBIT Margin (7.5% to 10.5%) shows that a 100 bps margin squeeze impacts Equity Value more than a 50 bps shift in discount rate.

## Model Snapshots

### 1. Executive Commercial and Valuation Summary
![Executive Commercial and Valuation Summary](images/01_executive_summary.png)

### 2. Master 3-Statement Financial Model (FY2023A to FY2028E)
![Master 3-Statement Financial Model](images/02_3statement_model.png)

### 3. Unlevered DCF Valuation and 2-Way Sensitivity Matrix
![Unlevered DCF Valuation and Sensitivity Analysis](images/03_dcf_valuation_sensitivity.png)

## Modeling Standards and Workbook Architecture

The master workbook (`03_Final_Portfolio_Deliverables/Greggs_Master_3Statement_Valuation_Model_FINAL.xlsx`) is macro-free and follows FAST modeling conventions:
- **Color Coding:** Blue font for hardcoded inputs, black font for same-sheet formulas, and green font for cross-sheet links.
- **Reconciliation:** Automated Balance Sheet checks equal £0.0m across all historical and forecast periods.
- **Tabs Included:**
  - `Executive_Summary`: Key performance indicators and active scenario valuation snapshot.
  - `Assumptions_Drivers`: Store rollout, like-for-like sales, margin, CapEx, and working capital assumptions.
  - `Master_3Statement_Model`: Integrated Income Statement, Balance Sheet (including IFRS 16 leases), and Cash Flow Statement.
  - `DCF_Valuation_Sensitivity`: Unlevered Free Cash Flow schedule, Gordon Growth terminal value, EV-to-Equity bridge, and WACC vs. EBIT Margin sensitivity matrix.
  - `Historical_Ratios`: Margin, return (ROCE), and working capital day calculations (DIO, DSO, DPO, CCC).
  - `FY2023_Statements_Input`, `FY2024_Statements_Input`, `FY2025_Statements_Input`, and `Notes_CFS_Inputs`: Audited primary statement extractions.

## Repository Structure

```text
03_Final_Portfolio_Deliverables/
  Greggs_1Page_Commercial_Executive_Memo.pdf
  Greggs_Master_3Statement_Valuation_Model_FINAL.xlsx
Annual Reports/
  01_Greggs_FY2023_Extraction_Template.xlsx
  02_Greggs_FY2024_Extraction_Template.xlsx
  03_Greggs_FY2025_Extraction_and_Master_Forecast_Model.xlsx
  2023.pdf
  2024.pdf
  2025.pdf
images/
  01_executive_summary.png
  02_3statement_model.png
  03_dcf_valuation_sensitivity.png
.gitignore
README.md
```

## Sources

- Greggs plc Annual Report and Accounts 2023, 2024, and 2025 (Audited IFRS).
