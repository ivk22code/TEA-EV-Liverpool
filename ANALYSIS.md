# Model Assumptions — Realism Assessment

**Post-submission analysis | April 2026**

This document benchmarks the TEA model's key assumptions against real-world data available as of early 2026. It is intended to contextualise the headline KPI results and demonstrate critical, evidence-based reflection on the model's limitations — a standard requirement for applied TEA work.

---

## Overall Verdict

**The model is academically sound but commercially optimistic.**

It is well-structured, uses credible sources for most individual parameters, and correctly identifies the key cost and revenue drivers. However, the headline NPV of £18M should not be read as a bankable commercial forecast. The model's primary limitation is that it applies LSOA-level aggregate demand directly to 10 chargers without a utilisation rate — the single assumption most responsible for the attractive KPI results. Most other individual parameters are defensible within their stated scope.

### Summary scorecard

| Assumption | Verdict |
|---|---|
| Battery degradation rate (1.8%/yr) | ✅ Broadly realistic |
| CAPEX figures — charger costs | ✅ Broadly realistic |
| Discount rate (3%) | ✅ Broadly realistic for public sector appraisal |
| Corporate tax rate (25%) | ✅ Correct as of 2025 |
| EV model — Nissan Leaf with V2G | ✅ Correct choice for 2025 UK context |
| Charging demand growth (31× over 25 years) | ⚠️ Optimistic — maximum uptake scenario, home charging not adjusted for |
| Electricity price (76p/kWh with 3%/yr escalation) | ⚠️ Optimistic — prices fell in 2024–25; mixed charger types not differentiated |
| Project lifetime (25 years) | ⚠️ Optimistic for hardware; no mid-life refresh costs modelled |
| Charger utilisation rate | ❌ Not modelled — the model's most significant limitation |
| V2G participation and revenue at scale | ❌ Overstated for 2025 commercial deployment context |

---

## Assumption-by-Assumption Analysis

### 1. Charging demand growth — 31× over 25 years

**Model assumption:** Aggregate daily EV charging demand grows from 79,216 kWh (2025) to 2.5 GWh (2050), sourced from SPEN ConnectMore projections.

**Real-world benchmark:**
- UK EV market share reached 23.4% of new car sales in 2025, up from 6.7% in 2020 (SMMT/Zap-Map, 2026)
- 1.88 million BEVs registered in the UK as of February 2026 — nearly tripling since 2022
- UK EV charging industry projected to grow from £620M (2024) to £9.7B by 2033 (IMARC Group)

**Assessment:** The direction of travel is correct and well-supported by market data. However, two factors make the model's demand figures optimistic for a 10-charger deployment specifically:

1. The ConnectMore dataset represents maximum-uptake scenarios, not central projections
2. Around 80% of UK EV charging still happens at home (DfT/Zap-Map, 2025), meaning demand available to public CPOs is materially lower than the gross LSOA-level figures suggest

The demand curve is appropriate as an investment planning tool at network level, but overstates realistic throughput for a specific 10-charger site.

---

### 2. Electricity price — 76p/kWh with 3% annual escalation

**Model assumption:** Single retail electricity price of 76p/kWh (Zap-Map fast charging rate) applied to all charger types, escalated at 3%/yr to reach approximately £1.53/kWh by 2050.

**Real-world benchmark:**
- Slow/fast charger average (July 2025): 52p/kWh
- Rapid/ultra-rapid charger average (July 2025): 76p/kWh
- Slow/fast prices fell ~9% year-on-year between July 2024 and July 2025 (Uswitch/Zap-Map)
- Market competition and home charging pressure are driving prices down, not up

**Assessment:** Using 76p across all charger types overstates revenue from the 4 fast chargers in the mix, which should be priced closer to 52p. Modelling a 3% annual escalation contradicts the observed downward pricing trend driven by infrastructure competition. A more conservative central estimate would use 52p for fast and 76p for rapid/ultra-rapid, with flat or modestly declining real prices. This likely overstates EV charging revenue by 20–30% in early years.

---

### 3. Charger utilisation rate — not modelled

**Model assumption:** All projected LSOA-level charging demand is applied to the 10 chargers without a utilisation cap or market share adjustment.

**Real-world benchmark:**
- UK average charger utilisation: approximately 10–15% (industry consensus, 2024–25)
- Best-performing US markets are only now breaking 25% average utilisation (Paren/EVCanDI, 2025)
- Greater London accounts for ~30% of UK public chargers; Liverpool/North West coverage is lower

**Assessment:** This is the model's most significant limitation. In a real deployment, a CPO operating 10 chargers would capture a small fraction of the city-wide demand projected in ConnectMore. Applying a realistic 15% utilisation rate would reduce annual charging revenue by approximately 85%, extend the payback period well beyond 25 years, and produce a negative NPV at the system level. The model is best understood as a demand-side planning tool — estimating the scale of infrastructure required to meet projected demand — rather than a site-level commercial forecast.

---

### 4. V2G arbitrage revenue and participation rate

**Model assumption:** 10% V2G participation rate applied fleet-wide; arbitrage revenue calculated on DuOS Red/Green price differential (0.08 – 0.019 = 0.061 £/kWh).

**Real-world benchmark:**
- UK's largest domestic V2G trial (OVO/Kaluza, 330 devices): customers earned up to £725/year (Ofgem case study)
- V2G hardware cost premium over smart charger: ~£3,700 at trial scale; mass production expected to reduce this (Ofgem)
- Nissan launching affordable AC V2G system in the UK in 2026 (Nissan Energy, November 2025)
- In 2025 UK/European pilots, households with V2G earned median £330–£615/year from grid services (Energy Solutions, 2026)
- Most mainstream OEM warranties still exclude unapproved bidirectional grid export as of 2025

**Assessment:** The model's arbitrage revenue of £824 in year 1 is plausible and consistent with the Ofgem/OVO trial data. The concern is the structural inconsistency: 30 EVs are attributed V2G participation revenue, but only 2 chargers are V2G-enabled. In practice, a 30-vehicle fleet using 2 V2G chargers would have severely constrained dispatch capacity. The upward compounding to £57,648 by year 25 is optimistic. Additionally, commercial-scale V2G deployment in the UK remains pilot-stage — widespread CPO-level V2G aggregation does not yet exist as a mature revenue stream.

---

### 5. Battery degradation rate — 1.8%/year

**Model assumption:** Annual battery degradation of 1.8%, sourced from Geotab (2024). SOH replacement trigger at 80%.

**Real-world benchmark:**
- Geotab (2024) large-scale fleet analysis confirms median annual battery capacity loss of approximately 1.8% across real-world EV fleets
- Calendar aging accounts for 75–80% of total degradation (Zhang et al., 2025; Sagaria et al., 2024) — consistent with model treatment
- Geotab data indicates batteries can last 20+ years under controlled cycling

**Assessment:** This is one of the model's strongest and best-evidenced parameters. The 1.8% figure is directly confirmed by the most comprehensive real-world fleet dataset available. The finding that V2G batteries are cheaper to replace (£3,305 vs £9,720 for standard EV) because of lower annual full-cycle counts is counterintuitive but correctly reasoned from first principles. No adjustment needed.

---

### 6. CAPEX figures — charger hardware and installation

**Model assumption:** Fast £5,000, Rapid £27,500, Ultra-Rapid £42,000, V2G £6,000 per unit, with proportional breakdown across purchase, site prep, installation, DNO connection, and commissioning (following Sheng et al., 2021).

**Real-world benchmark (Serconnect, 2025):**
- Fast charger (7–22 kW): £3,000–£8,000 installed
- Rapid charger (50 kW): £20,000–£40,000 installed
- Ultra-Rapid (150 kW+): £40,000–£65,000 installed
- V2G charger: £6,000–£10,000 (current trial hardware; expected to fall to near smart-charger price with Nissan's 2026 launch)

**Assessment:** Model CAPEX values sit within realistic industry ranges for 2025 UK installations. Total CAPEX of £351,500 for 10 chargers and 30 EV batteries is plausible. One gap: no provision for network planning, grid connection upgrade costs at scale, or reliability compliance costs under the November 2024 Public Charge Point Regulations (PCPR), which mandate 99% rapid charger uptime and could add 10–20% to OPEX.

---

### 7. Discount rate — 3%

**Model assumption:** 3% discount rate, sourced from HM Treasury Green Book (2013).

**Real-world benchmark:**
- Current HM Treasury Green Book (2022 update) recommends 3.5% for public sector project appraisal
- Private sector CPO or DNO commercial hurdle rate: typically 8–12%
- SP Manweb/SPEN as a regulated utility might apply 5–7% in regulatory submissions

**Assessment:** 3% is appropriate for a public sector planning analysis (its intended purpose) but understates the cost of capital for a private CPO or DNO making a commercial investment decision. At an 8% discount rate, the £18M system NPV would fall substantially — likely below £5M — and the DNO scenario would become clearly negative NPV. The choice of 3% is methodologically justified given the dissertation's focus on public investment feasibility, but the sensitivity to discount rate is not explored in the model and would be a valuable addition.

---

### 8. EV model — Nissan Leaf, 24 kWh battery

**Model assumption:** Nissan Leaf (24 kWh, CHAdeMO) selected as the reference EV for all V2G calculations.

**Real-world benchmark:**
- Nissan Leaf remains the only widely commercially available V2G-compatible passenger car in the UK as of early 2026
- Nissan launched G99 Grid Code certification for its AC V2G system in November 2025, with UK commercial rollout planned for 2026
- New V2G-capable models entering market: Hyundai IONIQ 5, Kia EV6/EV9, Renault 5 E-Tech, Volvo EX90 — all via CCS rather than CHAdeMO
- The 24 kWh variant is the older Leaf generation; 40 kWh and 62 kWh versions are more common in current UK fleets

**Assessment:** Selecting the Nissan Leaf is the correct choice for 2025 UK V2G analysis. The 24 kWh battery capacity is slightly conservative — more common Leaf variants now carry 40–62 kWh — meaning the model modestly underestimates available V2G discharge capacity. Nissan's 2026 commercial V2G launch directly validates the model's forward-looking framing. The emerging CCS-standard V2G vehicles will require updated model parameters for any future iteration.

---

### 9. Project lifetime — 25 years

**Model assumption:** 25-year project lifetime with straight-line depreciation over the same period. No mid-life hardware refresh modelled.

**Real-world benchmark:**
- 25 years is standard for infrastructure investment appraisal under Green Book guidance
- EV charger hardware in practice is typically refreshed every 7–10 years as standards evolve
- Ultra-rapid chargers face faster obsolescence as power ratings and protocols evolve (current 150 kW standard already being superseded by 300–400 kW installations at major hubs)
- Public Charge Point Regulations (November 2024) introduce 99% reliability mandates which may accelerate replacement cycles for older hardware

**Assessment:** The 25-year assumption is academically standard but operationally optimistic. A more conservative model would include at least one mid-life capital refresh (estimated at 50% of original CAPEX) around year 12–15. The absence of this underestimates whole-life costs. This is a known simplification in TEA modelling at dissertation level.

---

## Recommendations for Future Model Development

The following enhancements would strengthen the model's commercial applicability:

1. **Apply a charger utilisation rate** (10–25% range) to translate LSOA-level demand into realistic site throughput
2. **Differentiate electricity prices by charger type** — fast at 52p, rapid at 76p — and model price competition scenarios rather than uniform escalation
3. **Increase the discount rate sensitivity analysis** — run scenarios at 3%, 5%, 8%, and 12% to show the range of outcomes for different investor types
4. **Add a mid-life hardware refresh cost** around year 12–15 (approximately 50% of original CAPEX)
5. **Model V2G charger count relative to fleet size** — the current 2-charger/30-vehicle ratio constrains dispatch capacity and should be explicitly modelled
6. **Incorporate stochastic demand profiles** — replacing single-point demand forecasts with probabilistic ranges drawn from ConnectMore uptake scenarios
7. **Update for CCS-standard V2G** as Hyundai/Kia/Renault models enter the UK fleet, replacing the CHAdeMO-only constraint

---

## References for Benchmarking Data

- Zap-Map / DfT (2026) — *UK EV Charging Infrastructure Statistics, January 2026*
- Ofgem (2022) — *Case study: Electric vehicle-to-grid (V2G) charging* (OVO/Kaluza trial)
- Uswitch / Zap-Map (2025) — *EV Charging Statistics 2025: Industry Report*
- Geotab (2024) — *New Geotab data highlights how EV batteries can last 20 years or more*
- Paren / EVCanDI (2025) — *EV Charging Station Utilisation Report*
- Nissan (November 2025) — *Nissan to launch affordable vehicle-to-grid technology in 2026*
- Energy Solutions (2026) — *Bidirectional EV Charging 2026: Which Cars Can Power Your Home and the Grid?*
- Serconnect (2025) — *Commercial EV Charger Installation Cost UK*
- HM Treasury (2022) — *The Green Book: Central Government Guidance on Appraisal and Evaluation*
- SMMT / Zap-Map (March 2026) — *UK EV registration and market share data*

---

*This analysis was prepared in April 2026 as a post-submission critical reflection. It does not alter the dissertation's findings, which were correctly scoped as a public sector investment planning tool using maximum-uptake scenarios.*
