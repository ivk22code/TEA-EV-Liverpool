# Techno-Economic Assessment (TEA) Model — EV Market in Liverpool Region

**MSc Business Analytics and Big Data | University of Liverpool | Awarded with Distinction**

> A bespoke Excel-based financial and technical model evaluating the investment feasibility of electric vehicle (EV) charging infrastructure and Vehicle-to-Grid (V2G) services across Liverpool, built using live regulatory datasets from SP Energy Networks (SPEN).

---

## 📌 Project Overview

This dissertation project developed a **Techno-Economic Assessment (TEA) model** to assess the commercial and technical viability of EV and V2G deployment in Liverpool from three perspectives:

- **DNO (Distribution Network Operator)** — SP Manweb network reinforcement costs, regulatory commitments, flexibility revenue
- **EV Owner** — cost savings, V2G participation revenue, battery degradation costs
- **EV + Grid System** — aggregate KPIs, CPO revenues, whole-system NPV and IRR

The model was built entirely in **Microsoft Excel**, incorporating demand forecasting, multi-scenario sensitivity analysis, battery lifecycle modelling, and a KPI dashboard.

---

## 🔍 Research Questions

1. What is the potential demand and value of Vehicle-to-Grid (V2G) services in Liverpool, and how does this influence the investment case for EV charging infrastructure?
2. How much battery capacity can be provided by EVs, and what is the impact on the grid?
3. What is the scale of investment required under different deployment scenarios (10 vs. 100 charging stations), and how does this affect techno-economic feasibility?

---

## 📂 Repository Contents

| File/Folder | Description |
|---|---|
| `TEA_Model_Liverpool_EV.xlsx` | Core Excel model — inputs, calculation engine, KPI dashboard |
| `Final_Dissertation_Report.pdf` | Full dissertation report (MSc submission) |
| `ANALYSIS.md` | Post-submission realism assessment — model assumptions benchmarked against 2025–26 real-world data |
| `Demand_Forecasting_Data/` | Processed SPEN ConnectMore LSOA demand projections |
| `Sensitivity_Analysis_Outputs/` | Scenario outputs across 15+ demand and cost assumptions |

---

## 🗂️ Data Sources

| Source | Description |
|---|---|
| **SPEN ConnectMore Tool** | LSOA-level EV charging demand projections (2025–2050), uptake scenarios |
| **SP Manweb DFES 2024** | Distribution Future Energy Scenarios — workplace, home, commercial charging forecasts |
| **SP Manweb RFPR 2023–24** | Regulatory Financial Performance data |
| **SP Manweb Annex 6 / DuOS Charges** | Grid charging costs (Red/Amber/Green tariff bands) |
| **ONS Open Geography Portal** | Liverpool LSOA codes for spatial matching |
| **Zap-Map Charging Price Index** | Retail electricity prices for EV charging (slow/fast) |
| **Geotab (2024)** | EV battery degradation benchmarks |
| **Nissan Leaf spec sheet** | Battery capacity reference (24 kWh) |

---

## ⚙️ Model Architecture

The TEA model consists of three interconnected layers:

### 1. Inputs & Assumptions
- General project parameters (25-year lifetime, 3% discount rate, 25% corporate tax)
- Technology mix: Fast (7–22 kW), Rapid (50 kW), Ultra-Rapid (150 kW), V2G (7 kW) chargers
- Battery inputs: capacity, degradation rate (1.8% p.a.), round-trip efficiency (80%), State-of-Health tracking
- CAPEX breakdown per charger type (purchase, site prep, installation, DNO connection, commissioning)
- OPEX rates, End-of-Life cost assumptions, price escalation (3% p.a.)

### 2. Calculation Engine

Key formulas implemented:

- **Battery SOH tracking** — annual decline triggering replacement cost at <80% threshold
- **Arbitrage Revenue** — DuOS Red/Green differential × annual V2G discharge volume, net of degradation cost
- **EV Charging Sales** — annual demand (kWh) × retail price with escalation
- **Demand Forecasting** — Excel FORECAST function interpolating between ConnectMore data points (2025, 2035, 2040, 2045, 2050)
- **Annual Energy Discharged to Grid** — 10% V2G participation rate applied to charging demand
- **NPV / IRR / LCOE / LCOS / LCOC / Payback Period** — standard discounted cash flow approach

### 3. KPI Dashboard

Visual outputs summarising performance across the three stakeholder viewpoints, including scenario toggles for 10-station vs 100-station deployment.

---

## 📊 Key Findings

### Scenario A — 10 Charging Stations (Whole-System)

| KPI | Value |
|---|---|
| Total CAPEX | £351,500 |
| NPV | £17,949,569 |
| IRR | 41.4% |
| Payback Period | 7 years |
| LCOE (System) | £0.419/kWh |
| LCOS (Battery) | £1.00/kWh |
| Cost-Benefit Ratio | 2.0 |
| ROI | 88% |

### Scenario B — 100 Charging Stations (DNO Perspective)

| KPI | Value |
|---|---|
| NPV | £7,018,932 |
| IRR | 0% (no return) |
| Payback Period | Does not pay back |
| ROI | -17% |

**Key insight:** System-level V2G deployment is economically attractive at smaller scales; however, DNO-specific investment without regulatory flexibility incentives is not commercially viable under current RIIO-2 arrangements. Battery degradation dominates OPEX at scale, accounting for £217,696 of the £248,256 annual OPEX by 2050.

> ⚠️ **Important context:** The headline NPV figures assume maximum-uptake demand scenarios from SPEN's ConnectMore dataset applied across all 10 chargers without a utilisation rate adjustment. See [ANALYSIS.md](./ANALYSIS.md) for a full post-submission assessment of which assumptions hold up against 2025–26 real-world data and where the model is intentionally optimistic as an investment planning tool.

---

## 🔋 Battery Degradation Analysis

- **Without V2G**: Battery SOH falls below 80% after **9 years**, triggering replacement cost of **£9,720**
- **With V2G**: Accelerated degradation reduces this to **8 years**, but replacement cost is lower at **£3,305** (fewer full charge cycles per year under V2G dispatch optimisation)
- Calendar aging dominates (~75–80% of total degradation cost), consistent with Zhang et al. (2025)
- LFP battery chemistry identified as preferable for V2G applications based on literature review

---

## 📈 Demand Projections

Aggregate daily EV charging demand across Liverpool LSOAs:

| Year | Daily Demand |
|---|---|
| 2025 | 79,216 kWh |
| 2050 | ~2.5 GWh |

Public destination charging shows the highest growth (+83% from 2030–2050). On-street residential charging is projected to become dominant by 2040, with workplace charging declining sharply after 2035.

---

## 🛠️ Technical Skills Demonstrated

- **Microsoft Excel** — advanced formula construction, dynamic scenario modelling, FORECAST function, linked data sources, KPI dashboard design
- **Data Integration** — cross-referencing LSOA geospatial codes (ONS) with SPEN network datasets
- **Financial Modelling** — DCF analysis, sensitivity analysis, multi-stakeholder perspective modelling
- **Regulatory Context** — OFGEM RIIO-2 framework, SP Manweb RFPR data, DuOS tariff structure
- **Literature Review** — 30+ peer-reviewed sources synthesised to derive model parameters

---

## 📚 Selected References

- Geng et al. (2024) — V2G vehicle-side cost and profit assessment, *eTransportation*
- Zhang et al. (2025) — V2G economic viability with degradation cost lifecycle analysis, *Sustainability*
- Sagaria et al. (2024) — V2G battery degradation and compensation modelling, *Applied Energy*
- Gough et al. (2017) — UK V2G techno-economic feasibility, *Applied Energy*
- Sheng et al. (2021) — EV charging station cost-effectiveness in UK rural areas, *World EV Journal*
- SP Energy Networks (2023) — ConnectMore Interactive Map
- SP Manweb (2024) — RFPR 2023–24 and DFES 2024

---

## 👩‍💻 Author

**Indulekha Varma Kodakkat**
MSc Business Analytics and Big Data (Distinction), University of Liverpool
[linkedin.com/in/indulekhavk](https://linkedin.com/in/indulekhavk) | indulekhavarmakodakkat@gmail.com

Supervisor: Dr Çağatay Iris, University of Liverpool Management School

---

## 📄 Licence

This repository is for academic and portfolio purposes. The Excel model and dissertation report are original work. SPEN dataset usage is subject to SP Energy Networks' open data terms.
