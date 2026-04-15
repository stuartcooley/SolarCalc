# SolarCalc ☀️

**Residential Solar & Battery Cost-Benefit Analyzer**  
Live demo: https://stuartcooley.github.io/SolarCalc

---

## Features

- Input **1–20 months** of utility bill data (kWh delivered from grid / received to grid)
- Model an **existing array** + proposed **added solar** and/or **battery**
- Toggle between **NEM 2.0** (full retail export) and **NEM 3.0** (avoided cost export)
- Calculates:
  - Net cost after **30% Federal ITC**
  - **Year 1 savings**, **simple payback**, **discounted payback**
  - **NPV** over project life with configurable discount rate
  - **ROI** percentage
  - **LCOE** (levelized cost of energy) vs. projected utility rate
  - Annual production with panel degradation
  - Battery arbitrage value
- Four charts: NPV breakeven, annual cash flows, LCOE vs. utility rate, monthly usage profile
- Full year-by-year **cash flow table** with breakeven row highlighted
- **Assumptions summary** panel

## Usage

No build step required. Open `index.html` in any modern browser, or host via GitHub Pages.

```bash
git clone https://github.com/stuartcooley/SolarCalc.git
cd SolarCalc
open index.html
```

### Sample Data (LADWP 90066)
Click **"Load Sample LADWP Bill Data"** to populate:
- 12 months of usage from a January 2026 LADWP bill (926 kWh delivered, 195 kWh received)
- Existing 4 kW array + 2 kW added solar + 13.5 kWh battery ($18,000 installed)
- 30% ITC → $12,600 net cost
- 5.5 peak sun hours/day, 3.5% rate escalation, 4% discount rate

## Key Formulas

| Variable | Formula |
|---|---|
| Added Production | `addedKW × peakSunHrs × 365 × efficiency` |
| Export Rate (NEM 2.0) | Full retail rate |
| Export Rate (NEM 3.0) | ~17.5% of retail (avoided cost) |
| Battery Arbitrage | `kWh × 80% DoD × peak-offpeak spread × 300 cycles` |
| LCOE | `netCost / Σ(discountedAnnualProduction)` |
| NPV | `-netCost + Σ(discountedNetCashFlows)` |

## Tech Stack

- Vanilla HTML/CSS/JS — zero dependencies, zero build step
- [Chart.js 4.4](https://www.chartjs.org/) for all charts
- Google Fonts: Syne + DM Mono

## License

MIT © Stuart Cooley
