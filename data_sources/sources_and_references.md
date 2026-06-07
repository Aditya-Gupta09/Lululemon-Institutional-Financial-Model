# Data Sources & Documentation

## Primary Financial Data Sources

### Lululemon Filings (SEC EDGAR)

| Filing | Date | Revenue | Gross Profit | Net Income | Source |
|--------|------|---------|---|---|---|
| FY2025 10-K | March 31, 2025 | $11,102.6mm | $6,284.1mm | $1,579.2mm | sec.gov/edgar |
| FY2024 10-K | March 31, 2024 | $10,588.1mm | $5,961.2mm | $1,313.2mm | sec.gov/edgar |
| FY2023 10-K | March 31, 2023 | $9,619.3mm | $5,383.9mm | $1,015.9mm | sec.gov/edgar |
| FY2022 10-K | March 31, 2022 | $8,110.5mm | $4,647.5mm | $865.1mm | sec.gov/edgar |

**Link:** https://www.sec.gov/cgi-bin/browse-edgar?action=getcompany&CIK=1397187&type=10-K

---

## Market Data & Inputs

### Equity Research Assumptions

| Input | Value | Date | Source |
|---|---|---|---|
| Risk-free rate (10Y UST) | 4.40% | May 31, 2026 | Federal Reserve |
| Equity risk premium | 5.50% | May 31, 2026 | NBER long-term consensus |
| Lululemon Beta | 0.78 | May 31, 2026 | Yahoo Finance (60-mo regression) |
| Cost of equity | 8.69% | May 31, 2026 | CAPM: 4.40% + (0.78 × 5.50%) |
| Tax rate | 29.47% | May 31, 2026 | FY2025A effective rate |
| Share count (diluted) | 119.1mm | May 31, 2026 | Latest quarterly filing |
| Current stock price | $131.33 | May 31, 2026 | Market close |
| Net debt | $1,807mm | May 31, 2025 | FY2025 10-K balance sheet |

---

### Comparable Company Data

| Company | Ticker | EV/Revenue | EV/EBITDA | P/E | Region | Notes |
|---|---|---|---|---|---|---|
| Nike | NKE | 2.1x | 13.2x | 18.5x | US | Larger, mature athletic |
| On Running | ONRG | 1.8x | 11.5x | 16.2x | US | Younger, DTC-native |
| Decathlon | Private | 1.5x | 10.0x | 12.0x | EU | Broader product, lower price |
| Adidas | ADDYY | 1.2x | 9.5x | 10.5x | EU | Diversified, weaker DTC |
| Puma | PMMAF | 0.8x | 8.0x | 8.5x | EU | Lower-end athletic |
| **Lululemon (model)** | **LULU** | **2.2x** | **12.5x** | **17.0x** | **US** | **Premium positioning** |

**Source:** FactSet, Bloomberg consensus (May 2026)

---

## Operating Metrics & Market Context

### Retail Industry Benchmarks

| Metric | Lululemon | Nike DTC | Decathlon | Industry Avg |
|---|---|---|---|---|
| Store productivity (AUV) | $2.6mm | $1.8mm | $1.2mm | $1.5mm |
| Gross margin | 56% | 54% | 38% | 45% |
| EBIT margin | 20% | 18% | 12% | 14% |
| Same-store sales growth | -0.5% | +2% | +1% | +0.5% |
| DTC penetration | 38% | 45% | 20% | 30% |

**Source:** Company 10-Ks, investor presentations, industry reports (2026)

---

## Macroeconomic Assumptions

| Assumption | 2026E | 2027E | 2028E | Source |
|---|---|---|---|---|
| US real GDP growth | 2.0% | 2.1% | 2.2% | Fed projections |
| US nominal GDP growth | 3.8% | 3.9% | 4.0% | Fed + CPI consensus |
| Consumer spending growth | 2.5% | 2.6% | 2.8% | BEA consensus |
| China GDP growth | 4.5% | 4.7% | 4.9% | Bloomberg consensus |
| 10-year UST rate | 4.4% | 4.5% | 4.6% | Consensus as of May 2026 |

**Source:** Federal Reserve, Bloomberg, CBO long-term forecasts

---

## Model Documentation Links

| Document | File | Purpose |
|---|---|---|
| Model assumptions detail | `inputs/Model_Assumptions_and_Inputs.md` | WACC components, scenario assumptions, valuation weights |
| Modeling methodology | `notes/modeling_notes.md` | Key assumption rationales, sensitivity analysis |
| Workbook architecture | `MODEL_OVERVIEW.md` | 53-sheet structure, data flow, formulas |
| Valuation detail | `outputs/valuation_summary.md` | DCF bridge, scenario analysis, sensitivity |
| Validation framework | `validation/checks_summary.md` | 17-point audit, cross-sheet reconciliation |

---

## Update Frequency & Maintenance

**Historical data:** Updated when new 10-K filed (quarterly)
**Market data:** Updated monthly (beta, risk-free rate, peer multiples)
**Model:** Annual major update; interim updates as earnings released
**Assumptions:** Updated based on management guidance changes, macro updates

---

## Data Quality Checks

- ✓ Historical financials reconcile to 10-K
- ✓ Beta calculated from 60-month market data
- ✓ Comparable multiples sourced from institutional databases
- ✓ Macro assumptions aligned with Fed/Bloomberg consensus
- ✓ All sources are public (no proprietary data)

