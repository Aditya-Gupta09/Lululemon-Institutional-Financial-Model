# Visual Assets Guide

This folder contains 10 PNG screenshot exports from the LULULEMON_Model.xlsx workbook.
Each image corresponds to a key worksheet and shows the actual model mechanics in action.

## Visual Guide: What Each Chart Shows

### 1. cover_dashboard.png
**Worksheet:** 01_Cover & 02_Dashboard  
**Shows:** Headline valuation outputs and KPI dashboard  
**Key elements:**
- Price target: $224.4 (+71% upside)
- Current price: $131.3
- Key metrics: Revenue, EBIT, EPS, FCF trending
- Investment rating: BUY

**How to use:** Start here for headline summary and quick KPI review

---

### 2. financial_statements.png
**Worksheet:** 09_Historicals & 20_IncomeStmt  
**Shows:** Historical P&L data (FY2020-Q2FY24) + Income Statement structure  
**Key elements:**
- Revenue history: $4.4B (FY2020) → $10.6B (FY2024)
- Gross margin progression: 56-60%
- EBIT margin: 14-24%
- Quarterly detail available

**How to use:** Understand revenue/margin trends and validate reconciliation to 10-K

---

### 3. driver_tree.png
**Worksheet:** 32_DriverTree  
**Shows:** Revenue bridge and margin driver decomposition  
**Key elements:**
- Revenue drivers: Americas, International, DTC, New Categories
- Margin drivers: Gross profit, SG&A, D&A cascade
- Dependency links to 05_Assumptions and 16/17 segment sheets
- Reconciliation checks built in

**How to use:** See how segment outputs and assumptions flow into consolidated P&L

---

### 4. forecast_bridge.png
**Worksheet:** 20_IncomeStmt  
**Shows:** Operating forecast bridge FY2025A → FY2030E  
**Key elements:**
- Revenue path: Stabilization (0%) → Recovery (+3.7%)
- Margin evolution: 56% gross, 36.6% SG&A (historical) → 17.9% (normalized)
- EBIT margin expansion: 19.9% → 24.9%
- Per-share progression: EPS $13.26 → $19.90

**How to use:** Understand operating leverage assumptions and margin progression

---

### 5. controltower.png
**Worksheet:** 33_ControlTower  
**Shows:** Single source of truth for scenario assumptions  
**Key elements:**
- Scenario toggle: Bull / Base / Bear switches
- Manual override panel for ad-hoc testing
- Driver parameters: Growth rates, margins, WACC, capex, working capital
- Probability frame: Conservative 15%, Base 50%, Optimistic 35% base weights

**How to use:** Change any assumption and see real-time cascade through entire model

---

### 6. errorcheck_validation.png
**Worksheet:** 15_ErrorCheck  
**Shows:** Model integrity validation framework  
**Key elements:**
- 21+ automated audit checks (all PASS)
- Formula error scan (zero errors)
- Balance sheet reconciliation
- Cross-sheet validation (CF ties to BS, NI ties to FCF)
- Status indicator: GREEN = healthy

**How to use:** Verify model mechanical integrity before relying on outputs

---

### 7. sensitivity_matrix.png
**Worksheet:** 28_Sensitivity  
**Shows:** Valuation sensitivity to WACC and terminal growth  
**Key elements:**
- Heat map: WACC (rows 7.5%-11.0%) vs Terminal Growth (columns 1.5%-4.0%)
- Base case highlighted: WACC 8.69%, TGR 3.0% → PT $217.9
- Range: $139.6 (low) to $329.4 (high)
- Color coding: Red = downside, Green = upside

**How to use:** Understand how sensitive valuation is to key assumptions

---

### 8. scenario_analysis.png
**Worksheet:** 06_Scenarios  
**Shows:** Three discrete valuation cases with probabilities  
**Key elements:**
- Conservative: PT $197 (15% probability) — stabilization only
- Base: PT $224 (50% probability) — stabilization → recovery
- Optimistic: PT $260 (35% probability) — accelerated recovery
- Expected value: $232.6 (probability-weighted)
- Manual scenario override capability

**How to use:** See how recovery probability impacts valuation distribution

---

### 9. dcf_output.png
**Worksheet:** 25_DCF  
**Shows:** Discounted cash flow valuation mechanics  
**Key elements:**
- 5-year explicit FCF forecast
- Terminal value calculation (perpetuity growth model)
- Discount factor progression (year 0-5)
- WACC: 8.69% | Terminal growth: 3.0%
- Bridging from enterprise value → per-share (equity value / shares)

**How to use:** Audit DCF mechanics and understand terminal value sensitivity

---

### 10. football_field.png
**Worksheet:** 27_FootballField  
**Shows:** Valuation method comparison and blended PT calculation  
**Key elements:**
- DCF: $217.9 (45% weight) — fundamental anchor
- Comps: $260.0 (20% weight) — fair value cross-check
- P/E: $277.1 (15% weight) — market multiple benchmark
- Historical: $177.0 (20% weight) — ceiling/floor validation
- Blended: $224.4 (weighted average)
- Waterfall chart showing each method's contribution

**How to use:** Understand why multiple methods are used and how they blend

---

## How to Export Your Own Screenshots

If you want to export additional visuals from the workbook:

1. Open `LULULEMON_Model.xlsx` in Excel
2. Navigate to desired sheet (e.g., `20_IncomeStmt`, `28_Sensitivity`)
3. Select the range you want to capture
4. Right-click → "Copy as Picture" (or use Insert → Screenshot)
5. Paste into image editor (PowerPoint, Paint, etc.)
6. Save as PNG to `visuals/` folder with descriptive name
7. Update this guide with the new image

## Using Visuals in Presentations

These screenshots are ready-to-use for:
- **Pitch decks:** Copy paste directly into PowerPoint
- **Email summaries:** Embed 1-2 key charts (e.g., cover_dashboard.png)
- **Client reports:** High-resolution PNG suitable for printing
- **Web publishing:** 150-300 DPI, RGB color space

## Viewing Large Models

For models with many sheets (like this 53-sheet workbook):
- Use visuals to highlight key mechanics without opening workbook
- Refer to MODEL_OVERVIEW.md for full architecture
- Use screenshots as conversation starters in client meetings

## Quality Notes

- All visuals capture data as of **June 4, 2026**
- PNGs are uncompressed (high quality)
- Images show real data, not illustrations
- Charts include formulas and cell references visible
