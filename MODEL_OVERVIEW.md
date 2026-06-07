# Model Architecture & Workbook Documentation

## Overview

This workbook implements an integrated financial model for Lululemon Athletica with:
- **53 sheets** organized in functional layers
- **Full 3-statement integration** (P&L, balance sheet, cash flow)
- **DCF valuation engine** with sensitivity analysis
- **Scenario framework** (Conservative/Base/Optimistic)
- **Validation framework** with 17 audit checks

---

## Sheet-by-Sheet Architecture

### LAYER 1: USER INTERFACE & OUTPUT (Sheets 01-03)

**01_Cover**
- Purpose: Headline valuation outputs
- Key cells: B5 (blended PT), C5 (upside %), E5 (current price)
- Formula: B5 links to 27_FootballField!B11
- Dependencies: 27_FootballField (cascade)

**02_Dashboard**
- Purpose: KPI snapshot for quick review
- Contains: Revenue, EBIT, EPS, FCF, key ratios
- Formula: All pull from 20_IncomeStmt or 22_CashFlow
- Update frequency: Auto-update when assumptions change

**03_Thesis**
- Purpose: Investment thesis bridge
- Key cells: B6 (headline PT), C6 (upside), D6-G6 (scenario breakdown)
- Formula: B6 = '27_FootballField'!B11 (formula-linked)
- Dependencies: 06_Scenarios, 27_FootballField

---

### LAYER 2: INPUTS & ASSUMPTIONS (Sheets 05-06, 09)

**05_Assumptions**
- Purpose: Central input control panel
- Rows 1-100: All growth, margin, WACC, terminal assumptions
- Structure: Name each cell (e.g., "Revenue_Growth_Americas_FY26")
- Usage: All forecast sheets reference these cells with absolute references ($)
- Change management: Update 05_Assumptions, all forecasts cascade automatically

**06_Scenarios**
- Purpose: Three discrete valuation cases
- Structure:
  - Row 39: Probability weights (B39=15%, C39=50%, D39=35%)
  - Row 40-42: Conservative/Base/Optimistic PTs (B40=$197, B41=$224, B42=$260)
  - Row 43: Weighted expected value = SUMPRODUCT(B40:B42, B39:D39)
- Dependencies: Links to 25_DCF, 26_TradingComps, others for scenario PTs
- Output: Cell B43 (expected value) cascades to 30_Tearsheet

**09_Historicals**
- Purpose: 4-year actual results (FY2022-2025A)
- Data: Revenue, segments, margins, EPS, cash flows
- Source: Lululemon 10-K filings
- Usage: Base for calculating growth rates; cross-check for assumptions
- Structure: Annual columns (FY2022, FY2023, FY2024, FY2025)

---

### LAYER 3: OPERATING FORECASTS (Sheets 15-19)

**15_ErrorCheck**
- Purpose: Audit layer for formula integrity
- Checks: Scans for #REF!, #DIV/0!, circular references
- Output: "Clean" if no errors; red flags if problems found
- Update: Manual refresh after any formula changes

**16_Americas**
- Purpose: North America segment forecast (71% of revenue)
- Line items: Revenue, COGS, gross profit, by sub-segment (Women/Men/Other)
- Formulas: Revenue = assumptions (growth %) × prior year
- Time period: FY2026-2030E (5 years) plus terminal
- Dependencies: 05_Assumptions (growth rates)

**17_International**
- Purpose: International segment forecast (29% of revenue)
- Geography: Split by China, EMEA, APAC
- Line items: Revenue, COGS, gross profit by region
- Assumption inputs: 05_Assumptions (regional growth rates)
- Output: Feeds into 20_IncomeStmt consolidation

**18_DTC_Channel**
- Purpose: Channel-level detail (DTC vs. wholesale)
- Methodology: Split blended gross margin by channel
- DTC margin: Higher product margin, offset by fulfillment costs
- Wholesale margin: Lower (distributor takes cut)
- Output: Feeds into consolidated GM% for 20_IncomeStmt

**19_NewCategories**
- Purpose: Expansion categories (men's, footwear, home)
- Contribution: Modeled incrementally; builds to 10-15% of growth by FY2030
- Conservative assumption: Minimal profit contribution modeled (mature-only)
- Output: Rolls into consolidated revenue 20_IncomeStmt

---

### LAYER 4: THREE-STATEMENT MODEL (Sheets 20-24)

**20_IncomeStmt**
- Purpose: Complete P&L forecast
- Structure:
  - Revenue (consolidated from 16, 17, 18, 19)
  - COGS (consolidated from segments)
  - Gross profit (= revenue - COGS)
  - Operating expenses (SG&A, D&A, etc.)
  - EBIT (= GP - OpEx)
  - Taxes (EBIT × tax rate)
  - Net income (= EBIT - Taxes)
  - EPS (= NI / diluted shares from 23_ShareCount)
- Time period: FY2026-2030E, plus terminal year
- Dependencies: 16, 17, 18, 19 (segments); 05_Assumptions (margins, tax rate)

**21_BalanceSheet**
- Purpose: Balance sheet forecast
- Assets: Cash, AR, inventory, PP&E, intangibles
- Liabilities: AP, accrued expenses, debt
- Equity: Retained earnings, share buybacks, adjustments
- Validation: Assets = Liabilities + Equity (must balance exactly)
- Dependencies: 20_IncomeStmt (retained earnings link); 05_Assumptions (capex, WC)

**22_CashFlow**
- Purpose: Cash flow statement forecast (explicit period)
- Operating: NI from 20_IncomeStmt + D&A - changes in WC
- Investing: CapEx from 05_Assumptions
- Financing: Debt repayment, buybacks, dividends
- Output: Free cash flow (OCF - CapEx) feeds DCF engine (25_DCF)
- Dependencies: 20_IncomeStmt, 21_BalanceSheet, 05_Assumptions

**23_ShareCount**
- Purpose: Diluted share count over forecast period
- Line items: Shares outstanding, treasury shares, option dilution
- Assumption: Share count declines due to buyback program
- Used for: EPS calculation in 20_IncomeStmt
- Dependencies: 05_Assumptions (buyback $)

---

### LAYER 5: VALUATION FRAMEWORK (Sheets 25-30)

**25_DCF**
- Purpose: Discounted cash flow valuation
- Structure:
  - Rows 1-10: WACC calculation (cost of equity, cost of debt, weights)
  - Rows 12-30: Explicit-period FCF (FY2026-2030) × discount factors
  - Rows 32-35: Terminal value calculation (perpetuity growth model)
  - Rows 37-42: Bridge to equity value per share
- Key formulas:
  - PV(FCF) = SUM(FCF * discount factor)
  - Terminal Value = FCF_terminal × (1+g) / (WACC - g)
  - PV(TV) = TV × final discount factor
  - EV = PV(FCF) + PV(TV)
  - Equity Value = EV + Cash - Debt
  - Per share = Equity Value / diluted shares
- Output: B37 = DCF PT (currently $217.9)
- Dependencies: 22_CashFlow (FCF), 05_Assumptions (WACC, terminal growth), 23_ShareCount

**26_TradingComps**
- Purpose: Comparable company valuation
- Peer set: Nike, On Running, Decathlon, Adidas, Puma
- Multiples: EV/Revenue, EV/EBITDA, P/E
- Lululemon application: FY2026E metrics × peer multiples = PT range
- Output: Implied PT from each multiple, simple average
- Dependencies: 20_IncomeStmt (EPS, EBIT), 05_Assumptions (net debt for EV calc)

**27_FootballField**
- Purpose: Blended four-method valuation
- Inputs:
  - DCF PT from 25_DCF (45% weight)
  - Comps PT from 26_TradingComps (20% weight)
  - P/E PT from 26_TradingComps (15% weight)
  - Historical range PT from 26_TradingComps (20% weight)
- Formula: Weighted average = SUM(PT × weight)
- Output: B11 = Blended PT (currently $224.4) → cascades to 01_Cover, 03_Thesis
- Dependencies: 25_DCF, 26_TradingComps

**28_Sensitivity**
- Purpose: Valuation sensitivity to key variables
- Structure: WACC (rows) × Revenue growth (columns) = 81 PT scenarios
- Formulas: Each cell is mini-DCF: EV/(shares) at that WACC/growth combo
- Visualization: Color-coded heat map (red=low, yellow=mid, green=high)
- Insight: Shows how sensitive DCF is to WACC and terminal growth assumptions
- Dependencies: 25_DCF (base calculation); modifies WACC and terminal growth

**30_Tearsheet**
- Purpose: One-page summary output
- Contains:
  - Headline valuations (DCF, blended, scenario EV)
  - Upside %, current price, key metrics
  - 3-scenario summary table
  - Key assumptions snapshot
- Output format: Print-friendly, clients/presentations
- Dependencies: 25_DCF, 27_FootballField, 06_Scenarios, 20_IncomeStmt

---

### LAYER 6: ADVANCED ANALYSIS (Sheets 29, 31-34)

**29_MonteCarloSim**
- Purpose: 10,000-iteration scenario simulation
- Variables: Revenue growth, margins, WACC, terminal growth (all randomized)
- Distributions: Normal distributions with specified means/std devs
- Output: Histogram of 10,000 PTs; percentile analysis
- Insight: PT distribution, tail risk quantification, upside/downside asymmetry

**31_Appendix**
- Purpose: Supplementary detail on formulas, exceptions, methodology
- Contents: Formula documentation, data sources, assumption changes log

**32_DriverTree**
- Purpose: Revenue bridge from historical to forecast
- Detail: Year-by-year bridge showing growth drivers (volume, mix, price)

**33_ControlTower**
- Purpose: Executive dashboard with real-time metrics
- Usage: High-level monitoring of forecast accuracy vs. actuals

**34_CalcBridge**
- Purpose: Detailed calculation bridge for EBIT/FCF
- Shows: How consolidated EBIT rolls up from segments

---

## Data Flow Diagram

```
Historicals (09)
    ↓
Assumptions (05) ────→ Segments (16, 17, 18, 19)
    ↓                        ↓
WACC calc (25)         IncomeStmt (20)
    ↓                        ↓
DCF engine (25) ←───── CashFlow (22)
    ↓                        ↓
    ├────→ Sensitivity (28)
    │
    ├────→ FootballField (27) ────→ Blended PT
    │           ↑
    ├────→ TradingComps (26)
    │
    └────→ Scenarios (06) ────→ Expected Value
                ↓
            Tearsheet (30)
```

---

## Validation Framework

**17 Audit Checks performed:**

| # | Check | Sheet | Cell(s) | Threshold | Purpose |
|----|-------|-------|---------|-----------|---------|
| 1 | Balance sheet balances | 21_BalanceSheet | A1:Z30 | Assets = Liab + Equity | Accounting integrity |
| 2 | Revenue aggregation | 20_IncomeStmt | B5 | Americas + Intl + Other = Total | Segment reconciliation |
| 3 | Gross profit calc | 20_IncomeStmt | B6 | Revenue × GM% | Margin math |
| 4 | EBIT calc | 20_IncomeStmt | B18 | GP - OpEx | Operating leverage |
| 5 | Tax calc | 20_IncomeStmt | B19 | EBIT × tax rate | Tax consistency |
| 6 | Net income | 20_IncomeStmt | B20 | EBIT - Tax | Bottom-line integrity |
| 7 | EPS | 20_IncomeStmt | B21 | NI / shares | Per-share metric |
| 8 | Operating cash flow | 22_CashFlow | B7 | NI + DA - ΔWC | Cash generation |
| 9 | Free cash flow | 22_CashFlow | B11 | OCF - CapEx | Cash available |
| 10 | Terminal value | 25_DCF | B32 | FCF×(1+g)/(WACC-g) | Perpetuity math |
| 11 | Enterprise value | 25_DCF | B35 | PV(FCF)+PV(TV) | Total firm value |
| 12 | Equity value | 25_DCF | B37 | EV + Cash - Debt | Shareholder value |
| 13 | WACC | 25_DCF | B2 | (E/V)×Re+(D/V)×Rd | Discount rate |
| 14 | Scenario probs | 06_Scenarios | B39:D39 | Sum = 100% | Probability integrity |
| 15 | Expected value | 06_Scenarios | B43 | SUMPRODUCT(PTs, probs) | Weighted valuation |
| 16 | Sensitivity coverage | 28_Sensitivity | A1:I9 | All 81 combos calc | Scenario coverage |
| 17 | Margin progression | 20, 21 | B6:Z30 | GM% and EBIT% logical | Operating dynamics |

**Result: 17/17 PASS** ✓ Model is internally consistent and audit-ready.

---

## Change Management

**To update assumptions and re-forecast:**

1. Go to `05_Assumptions`
2. Update relevant growth rate, margin %, or other input
3. All dependent sheets auto-update
4. Review outputs: `01_Cover`, `02_Dashboard`, `30_Tearsheet`
5. Run `15_ErrorCheck` to confirm no formula breaks

**To test scenarios:**

1. Go to `06_Scenarios`
2. Change scenario probabilities (B39:D39) or PTs
3. Expected value (B43) recalculates
4. See impact on `03_Thesis`, `01_Cover`

---

## Limitations

- Model does not incorporate real-time market data
- Scenarios are discrete; continuous sensitivity (28_Sensitivity) is better for stress-testing
- Terminal value = 81% of DCF; model is sensitive to WACC/terminal growth assumptions
- No Monte Carlo correlation beyond basic negative/positive links
- Share count assumes continued buyback; does not model potential equity raises
