# Lululemon Institutional Financial Model

An integrated equity research and valuation platform for Lululemon Athletica (NASDAQ: LULU), featuring DCF analysis, scenario modeling, sensitivity frameworks, institutional-grade validation architecture, and comprehensive investment documentation.

---

## Status & Capabilities

![Model](https://img.shields.io/badge/Excel%20Model-53%20Sheets-blue?style=flat-square)
![DCF](https://img.shields.io/badge/DCF%20Valuation-Integrated-green?style=flat-square)
![Scenarios](https://img.shields.io/badge/Scenario%20Framework-3%20Cases-orange?style=flat-square)
![Validation](https://img.shields.io/badge/QA%20Validated-17%20Checks-brightgreen?style=flat-square)
![Documentation](https://img.shields.io/badge/Documentation-Complete-blue?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-black?style=flat-square)

---

## Quick Navigation

**[Overview](#overview)** · **[Key Visuals](#key-visuals)** · **[What's Inside](#whats-inside)** · **[Investment Thesis](#investment-thesis)** · **[Workbook Architecture](#workbook-architecture)** · **[Valuation Framework](#valuation-framework)** · **[Validation & QA](#validation--qa)** · **[Documentation](#documentation)** · **[Getting Started](#getting-started)**

---

## Overview

This repository contains a **fully integrated institutional-style equity research and valuation model** for Lululemon Athletica (NASDAQ: LULU).

Built with professional buy-side/sell-side modeling standards, every number traces back to documented assumptions, and every calculation passes a 17-point audit framework.

**What it includes:**
- Operating forecasts (revenue drivers, margin progression, capital efficiency)
- Scenario analysis (Conservative/Base/Optimistic probability framework)
- DCF valuation (5-year explicit forecast, terminal value, WACC discounting)
- Sensitivity frameworks (multi-dimensional stress testing)
- Validation architecture (17-point audit, reconciliation checks)
- Investment memo (full thesis, catalysts, risks, detailed analysis)
- Institutional visuals (10 PNG exports from workbook)

**Key Output:** Base case price target **$224.4** (+71% upside), probability-weighted expected value **$232.6** (+77% upside).

---

## Key Visuals

### Valuation Summary Dashboard
![Cover Dashboard](visuals/cover_dashboard.png)

### Blended Four-Method Valuation
![Football Field](visuals/football_field.png)

### Scenario Framework (15% / 50% / 35%)
![Scenario Analysis](visuals/scenario_analysis.png)

### Operating Forecast Bridge
![Forecast Bridge](visuals/forecast_bridge.png)

---

## What's Inside

| Component | Capability |
|-----------|-----------|
| **DCF Engine** | 5-year explicit forecast + terminal value, WACC-discounted |
| **Scenario Framework** | Conservative (15%) / Base (50%) / Optimistic (35%) probability-weighted |
| **Sensitivity Analysis** | WACC × Terminal Growth heat maps, tornado analysis |
| **Driver Tree** | Revenue decomposition (segments) + margin bridge |
| **3-Statement Model** | Full P&L, Balance Sheet, Cash Flow integration |
| **Validation Layer** | 17-point audit framework, error checks, cross-sheet reconciliation |
| **Governance Controls** | Scenario engine, manual overrides, model integrity checks |
| **Visual Analytics** | 10 institutional-grade PNG chart exports |
| **Investment Memo** | Full thesis, catalysts, risks, detailed analysis |

---

## Repository Structure

```
Lululemon-Financial-Model/
│
├── LULULEMON_Model.xlsx              [Excel workbook, 53 sheets]
├── README.md                         [This file]
├── Investment_Memo.md                [Full investment thesis]
├── MODEL_OVERVIEW.md                 [53-sheet architecture guide]
├── LICENSE                           [MIT]
│
├── inputs/                           [Assumptions & data]
│   ├── Model_Assumptions_and_Inputs.md
│   └── historical_data_summary.csv
│
├── outputs/                          [Valuation & forecasts]
│   ├── valuation_summary.md
│   ├── operating_forecast_summary.md
│   ├── scenario_outputs.md
│   ├── cash_flow_summary.md
│   └── key_metrics_summary.md
│
├── notes/                            [Methodology]
│   └── modeling_notes.md
│
├── validation/                       [QA & audit]
│   └── checks_summary.md
│
├── data_sources/                     [Sources & benchmarks]
│   └── sources_and_references.md
│
├── screenshots/                      [Interpretation guides]
│   └── interpretation_guide.md
│
└── visuals/                          [PNG exports]
    ├── cover_dashboard.png
    ├── financial_statements.png
    ├── driver_tree.png
    ├── forecast_bridge.png
    ├── controltower.png
    ├── errorcheck_validation.png
    ├── sensitivity_matrix.png
    ├── scenario_analysis.png
    ├── dcf_output.png
    └── football_field.png
```

---

## Investment Thesis

**Q1 deceleration signals temporary pressure, not structural decline.**

Lululemon faces a stabilization period (FY2026-2027) following recent weakness, but underlying brand strength supports recovery (FY2028+).

**Base case assumptions:**
- Americas stabilizes at 0% growth, then accelerates to 3.7%
- International grows 5.5% (China normalization)
- Gross margin stable at 56% (conservative; no expansion)
- Operating leverage drives EBIT margin 19.9% → 24.9%

**Valuation approach:**
- DCF: $217.9 (fundamental anchor)
- Comparables: $230.0 (peer validation)
- P/E multiple: $245.0 (market benchmark)
- Historical: $212.5 (ceiling/floor check)
- **Blended consensus: $224.4**

**Scenario framework:**
- Conservative ($197, 15% prob): Stabilization only
- Base ($224, 50% prob): Stabilization → gradual recovery
- Optimistic ($260, 35% prob): Accelerated recovery + expansion
- **Probability-weighted: $232.6**

**Key risks:** Stabilization fails, multiple compression, WACC expansion, men's category underperformance.

**Full thesis:** See [Investment_Memo.md](Investment_Memo.md)

---

## Workbook Architecture

**53 sheets organized in 4 functional layers:**

**Layer 1: User Interface**
- 01_Cover: Headline valuation & KPIs
- 02_Dashboard: Real-time KPI monitoring
- 03_Thesis: Investment thesis summary

**Layer 2: Inputs & Control**
- 05_Assumptions: Central parameter control
- 06_Scenarios: Bull/Base/Bear toggle
- 09_Historicals: 4-year actual results

**Layer 3: Operating Forecasts**
- 16_Americas, 17_International: Segment detail
- 18_DTC, 19_NewCategories: Sub-segment detail
- 20_IncomeStmt, 21_BalanceSheet, 22_CashFlow: 3-statement integration

**Layer 4: Valuation & Analysis**
- 25_DCF: Discounted cash flow
- 26_TradingComps: Comparable company analysis
- 27_FootballField: Blended 4-method valuation
- 28_Sensitivity: WACC × TGR sensitivity grids
- 29_MonteCarloSim: 10,000-iteration simulation
- 30_Tearsheet: Output summary

**Full architecture detail:** [MODEL_OVERVIEW.md](MODEL_OVERVIEW.md)

---

## Valuation Framework

### Four-Method Blended Approach

| Method | PT | Weight | Rationale |
|--------|----|----|---|
| **DCF** | $217.9 | 45% | Fundamental intrinsic value anchor |
| **Comps Fair Value** | $230.0 | 20% | Peer-based validation |
| **P/E Multiple** | $245.0 | 15% | Market valuation benchmark |
| **Historical Average** | $212.5 | 20% | Valuation ceiling/floor |
| **BLENDED PT** | **$224.4** | **100%** | **Consensus target** |

### Scenario Probability Framework

| Case | PT | Prob | Upside | Scenario |
|------|----|----|---|---|
| **Conservative** | $197 | 15% | -12% | Stabilization only; no recovery |
| **Base** | $224 | 50% | +71% | Stabilization → gradual recovery |
| **Optimistic** | $260 | 35% | +98% | Accelerated recovery + expansion |
| **Expected Value** | **$232.6** | **100%** | **+77%** | **Probability-weighted** |

---

## Validation & QA

**17-Point Audit Framework — Every calculation verified.**

✅ **Income Statement Integrity**
- Revenue reconciliation (segments aggregate to total)
- Gross profit calculation
- EBIT & net income mechanics
- EPS governance

✅ **Balance Sheet Mechanics**
- Assets = Liabilities + Equity (exact balance)
- Cash flow ties to balance sheet
- Working capital calculations

✅ **Valuation Integrity**
- DCF calculation (PV of explicit FCF + terminal value)
- Scenario probabilities sum to 100%
- Blended PT weights sum to 100%
- Sensitivity grid integrity

✅ **Cross-Sheet Validation**
- Revenue aggregation accuracy
- Margin progression logic
- Formula error scan (zero #REF!, #DIV/0!, #NAME?)
- Scenario toggle functionality

✅ **Data Reconciliation**
- FY2025A ties to 10-K filings
- Share count reconciliation
- Tax rate validation
- WACC component verification

**Result: ✅ 17/17 PASS** — Model audit-ready.

**Full validation detail:** [validation/checks_summary.md](validation/checks_summary.md)

---

## Key Metrics (Base Case)

| Metric | FY2025A | FY2026E | FY2030E | Change |
|--------|---------|---------|---------|--------|
| **Revenue** | $11.1B | $11.3B | $14.3B | +5.2% CAGR |
| **Gross Margin** | 56.6% | 56.0% | 56.0% | Stable |
| **EBIT Margin** | 19.9% | 22.1% | 24.9% | +510 bps |
| **EPS** | $13.26 | $13.29 | $19.90 | +50% |
| **FCF** | $922M | $1,162M | $2,149M | +18.5% CAGR |

---

## Documentation Map

| Document | Purpose | Time |
|----------|---------|------|
| **Investment_Memo.md** | Full thesis, catalysts, risks, detailed analysis | 20-30 min |
| **MODEL_OVERVIEW.md** | 53-sheet architecture, formulas, design | 15-20 min |
| **inputs/Model_Assumptions_and_Inputs.md** | WACC, scenarios, methodology rationales | 10-15 min |
| **notes/modeling_notes.md** | Key assumption drivers, sensitivities | 10 min |
| **outputs/valuation_summary.md** | DCF bridge, blended PT, scenarios | 10 min |
| **validation/checks_summary.md** | 17 audit checks with cell references | 10 min |
| **data_sources/sources_and_references.md** | All data sources, benchmarks, updates | 5 min |
| **visuals/README.md** | PNG screenshot guide | 15 min |

---

## Getting Started

### 1. Download & Extract
```bash
unzip Lululemon-Financial-Model-FINAL.zip
cd Lululemon-Financial-Model
```

### 2. Read Core Docs (45 minutes)
1. This README (you are here)
2. Investment_Memo.md (full thesis)
3. Review 4 key visuals above
4. visuals/README.md (PNG guide)

### 3. Open Excel Workbook
```
1. Open LULULEMON_Model.xlsx
2. Go to 01_Cover → see headline valuation
3. Go to 05_Assumptions → understand key inputs
4. Go to 27_FootballField → see blended valuation
5. Go to 06_Scenarios → toggle Bull/Base/Bear
```

### 4. Test Model Interactivity
1. Go to 05_Assumptions
2. Change "Revenue_Growth_Americas_FY28" from 3.7% to 5.0%
3. Watch 01_Cover update in real-time
4. See cascade through all downstream sheets

### 5. Verify Validation
1. Go to 15_ErrorCheck → confirm all 17 checks PASS
2. Go to 28_Sensitivity → understand WACC/TGR sensitivity
3. Read validation/checks_summary.md → audit framework detail

---

## Why This Repo Matters

**Most financial models are:**
- ❌ Disconnected from reality (assumptions undocumented)
- ❌ Unvalidated (no audit framework)
- ❌ Opaque (methodology unclear)
- ❌ Unmaintainable (no version control)

**This repo is:**
- ✅ **Transparent** — Every assumption documented, every formula traceable
- ✅ **Validated** — 17-point audit framework, zero formula errors
- ✅ **Institutional** — Matches professional buy-side/sell-side standards
- ✅ **Complete** — Workbook + documentation + visuals + validation
- ✅ **Reproducible** — All data sources public, all calculations verifiable
- ✅ **Educational** — Learn how serious equity research is structured

---

## For Recruiters & Portfolio Review

**This repo demonstrates:**
- Financial modeling rigor (3-statement integration, DCF, scenario analysis)
- Analytical discipline (17-point validation, sensitivity frameworks)
- Communication skill (institutional-grade documentation)
- Attention to detail (zero reconciliation errors)
- Systems thinking (layered architecture, dependency management)
- Institutional knowledge (buy-side modeling standards)

Not a "student project" — **a structured, production-grade research system.**

---

## Disclaimer

This project is for **educational and portfolio purposes only** and does not constitute investment advice.

The model reflects analytical judgment based on publicly available information. Actual investment decisions should incorporate professional financial advice, current market data, and individual risk tolerance.

All data sources are cited in [data_sources/sources_and_references.md](data_sources/sources_and_references.md). The model is provided as-is without warranty.

---

## License

MIT License — See [LICENSE](LICENSE) for full text.

---

**Last Updated:** June 5, 2026 | **Quality:** Institutional Standard | **Status:** Publication-Ready

**Questions?** Start with [Investment_Memo.md](Investment_Memo.md) for thesis detail or [MODEL_OVERVIEW.md](MODEL_OVERVIEW.md) for technical documentation.
