# Screenshots & Interpretation Guide

This guide explains how to read and interpret each major worksheet in the LULULEMON model.
Actual PNG screenshots of each worksheet are available in `../visuals/` folder.

## Key Worksheets Map

### LAYER 1: HEADLINE OUTPUTS (Sheets 01-03)

**01_Cover** → See `visuals/cover_dashboard.png`
- Valuation headline: $224.4
- Current price context: $131.3
- Upside: 70.9%
- Verification: All cells formula-linked to source calculations
- Start here for 30-second review

**02_Dashboard** → See `visuals/cover_dashboard.png` (second image)
- KPI trends: Revenue, EBIT, EPS, FCF across forecast period
- Quick health check: All green = model running correctly
- Use for: Monthly model updates and executive summaries

**03_Thesis** → Part of cover_dashboard.png
- Investment thesis bridge
- Links headline PT ($224.4) to 27_FootballField
- Scenario table showing Bull/Base/Bear outcomes

---

### LAYER 2: INPUTS & CONTROL (Sheets 05-06, 09)

**05_Assumptions** → See `visuals/controltower.png` (left panel)
- Central input control panel
- All forecast assumptions in one place
- Change any cell = entire model recalculates
- Compare across Bull/Base/Bear scenarios

**06_Scenarios** → See `visuals/scenario_analysis.png`
- Three discrete valuation cases
- Probabilities: Bull 35%, Base 50%, Bear 15%
- Expected value calculation (weighted average)
- Toggle between scenarios to test sensitivity

**09_Historicals** → See `visuals/financial_statements.png` (left panel)
- 4 years of actual data (FY2020-FY2024)
- Source: SEC 10-K filings
- Reconciliation baseline for forecast assumptions

---

### LAYER 3: FORECASTS (Sheets 16-22)

**16_Americas** & **17_International** → See `visuals/forecast_bridge.png`
- Segment-level revenue forecasts
- Americas: 0% → +3.7% (stabilization then recovery)
- International: 5.5% constant growth
- These feed into 20_IncomeStmt

**20_IncomeStmt** → See `visuals/forecast_bridge.png`
- Complete P&L forecast (FY2025A → FY2030E)
- Revenue bridge: Americas + International only
- Margin progression: GM 56%, SG&A de-leverage then re-leverage
- EBIT margin: 19.9% → 24.9% (operating leverage)
- Links: All segments roll up, all assumptions auto-cascade

**21_BalanceSheet** → Part of financial_statements.png
- Balance sheet forecast (must balance exactly)
- Check: Assets = Liabilities + Equity
- Cash build from FCF

**22_CashFlow** → Part of forecast_bridge.png
- Cash flow statement
- FCF = OCF - CapEx
- Funds buyback and debt reduction (if any)

---

### LAYER 4: VALUATION (Sheets 25-30)

**25_DCF** → See `visuals/dcf_output.png`
- Discounted cash flow analysis
- WACC: 8.69% (cost of capital)
- Terminal growth: 3.0%
- Result: PT $217.9
- Terminal value = 81% of DCF (high sensitivity)

**26_TradingComps** → Referenced in football_field.png
- Peer multiples: EV/Revenue, EV/EBITDA, P/E
- Lululemon valuation from each multiple
- Provides market-based cross-check

**27_FootballField** → See `visuals/football_field.png`
- Blended four-method valuation
- DCF: $217.9 (45%)
- Comps: $260 (20%)
- P/E: $277 (15%)
- Historical: $177 (20%)
- Blended: $224.4 (headline PT)

**28_Sensitivity** → See `visuals/sensitivity_matrix.png`
- Heat map: WACC (rows) × Terminal Growth (columns)
- Base case: 8.69% WACC, 3.0% TGR → $217.9
- Shows valuation range: $139.6 (low) to $329.4 (high)
- Use to understand assumption risk

**30_Tearsheet** → Part of cover_dashboard.png
- One-page summary
- Headline metrics + key assumptions
- Print-friendly format for clients

---

## Common Analysis Workflows

### Workflow #1: Audit Model Integrity
1. Open `15_ErrorCheck` (see `visuals/errorcheck_validation.png`)
2. Verify all checks show PASS (green)
3. If any RED: drill to specific sheet for error
4. Check: Balance sheet balances, FCF calculates, EPS formula correct

### Workflow #2: Update Assumptions
1. Go to `05_Assumptions`
2. Find assumption you want to change (e.g., Revenue Growth Americas)
3. Type new value
4. Press Enter
5. Watch `02_Dashboard` and `01_Cover` auto-update
6. Review `27_FootballField` for new PT

### Workflow #3: Compare Scenarios
1. Open `06_Scenarios`
2. Select scenario toggle: Bull / Base / Bear
3. Review resulting PT: $260 / $224 / $197
4. Probability-weighted EV: $232.6
5. Use to communicate range of outcomes

### Workflow #4: Understand Margin Bridge
1. See `visuals/forecast_bridge.png`
2. Historical SG&A: 36.6% of revenue (fixed costs)
3. Forecast SG&A: 19% declining to 17.9% (de-leverage then re-leverage)
4. Gross margin: stable 56%
5. Result: EBIT margin 19.9% → 24.9%

### Workflow #5: Sensitivity Analysis
1. See `visuals/sensitivity_matrix.png`
2. Base case: Green box at WACC 8.69%, TGR 3.0%
3. Red zones (low): High WACC or low TGR
4. Green zones (high): Low WACC or high TGR
5. Use to stress-test assumptions

---

## Key Metrics to Watch

### Revenue
- FY2025A: $11.1B actual
- FY2026E: $11.3B (0.8% growth)
- FY2030E: $14.3B (base case recovery)
- Watch: Americas inflection from 0% → 3.7% in FY2028

### Gross Margin
- Historical: 56-60%
- Forecast: 56% stable (conservative, no expansion assumed)
- Why: No pricing power, DTC fulfillment costs offset mix benefit
- Watch: Any compression would be negative flag

### EBIT Margin
- FY2025A: 19.9%
- FY2026-27: ~22% (stabilization)
- FY2028+: 23-25% (recovery + operating leverage)
- Watch: Operating leverage = SG&A re-leveraging as revenue grows

### FCF
- FY2025A: $922mm
- FY2030E: $2,149mm
- FCF margin: 8.3% → 15%
- Watch: Supports buyback program and deleveraging

### EPS
- FY2025A: $13.26
- FY2030E: $19.90 (+50%)
- Drivers: NI +45%, buyback accretion +5%
- Watch: Share count decline (buyback reduces shares)

---

## Troubleshooting Guide

**Q: Model won't calculate (green triangle warning)**
A: Check 15_ErrorCheck. Any RED = formula error. Click cell to see error type.

**Q: Workbook opens but looks blank**
A: Click 01_Cover to see outputs. May need to press Ctrl+Home to navigate.

**Q: Changed assumption but output didn't update**
A: Make sure you're editing 05_Assumptions, not a dependent sheet. Calculation mode should be Automatic.

**Q: Valuation changed after I updated a number**
A: That's expected. Every assumption change cascades through to 27_FootballField (blended PT).

**Q: Scenario PTs don't match documentation**
A: Check 06_Scenarios for current values. Documentation may be dated. Live model is source of truth.

---

## Next Steps

1. **Open the workbook** and navigate through worksheets using map above
2. **Review visuals** in `../visuals/` alongside each worksheet
3. **Change an assumption** in 05_Assumptions and watch PT update
4. **Compare scenarios** by toggling Bull/Base/Bear in 06_Scenarios
5. **Audit mechanics** by checking 15_ErrorCheck and 28_Sensitivity

Good luck! The model is built to be auditable, transparent, and easily updated.
