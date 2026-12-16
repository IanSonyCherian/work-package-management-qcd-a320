# WP-03 – Work Package Management & QCD Steering: A320-family FAL Station X

> **Fictional case, simulated data.** Portfolio project. No real company data is used.

## Role
You are the **Work Package Manager** at an engineering services provider (Ingenieursdienstleister).
Your customer is the Final Assembly Line (FAL) of an aircraft OEM in Hamburg (fictional).
The station must support a **rate increase**. The work package is a **fixed-price** contract.
You own it from requirements to closure and steer **Quality, Cost and Delivery (QCD)**.

## Rules
1. Use only the input data in `data/`. Formulas: `data/00_formula_reference.md`.
2. **No number without a formula in a file.** Excel: write formulas, never typed results.
3. Every decision has: options → criteria → choice → reason.
4. Missing data: write your assumption down, then proceed.
5. Never edit `data/`. All your work goes into `work/`.
6. Commit after every task: `git commit -m "2.3 PERT estimate"`.

## Task list – tick off as you go (`[x]`)

### Hour 1 – Requirements & WPD (Work Package Management) → `work/01_WPD.md`, `work/01_Technical_Decision.xlsx`
- [ ] 1.1 Takt analysis; check REQ-02 (−10%) against REQ-01
- [ ] 1.2 Work content, minimum sub-stations; decide option 1 or 2 (decides whether D2 exists)
- [ ] 1.3 Clarification questions for vague requirements
- [ ] 1.4 WPD: scope, exclusions, deliverables, measurable acceptance criteria, assumptions
- [ ] 1.5 Requirements matrix

### Hour 2 – Estimate & offer (Aufwandsschätzung, Angebot) → `work/02_WBS_Estimate_Offer.xlsx`
- [ ] 2.1 WBS (3 levels) incl. review loops and PM
- [ ] 2.2 PERT per task: TE, σ; project σ
- [ ] 2.3 Cost (internal rate) and sales value (sales rate) per task
- [ ] 2.4 Risk reserve from σ and chosen confidence level
- [ ] 2.5 Offer price, margin, check vs. REQ-06 ceiling and 25% target margin; decide what to do if it does not fit

### Hour 3 – Resources & capacity (Ressourcen- und Kapazitätsplanung) → `work/03_RACI_Capacity.xlsx`
- [ ] 3.1 RACI (one "A" per row)
- [ ] 3.2 Availability, demand and load per role per week (W1–W16)
- [ ] 3.3 Resolve every overload; document trade-offs
- [ ] 3.4 Nearshore interface rules

### Hour 4 – Schedule & baseline (Performance Measurement Baseline) → `work/04_Schedule/`, `work/04_Baseline.xlsx`
- [ ] 4.1 Schedule in GanttProject; critical path; M0–M5
- [ ] 4.2 EV technique per deliverable (and why)
- [ ] 4.3 Cumulative PV per week (baseline) per deliverable

### Hour 5 – QCD KPI system → `work/05_QCD_KPI_Definition.xlsx`
- [ ] 5.1 Define ≥ 2 KPIs each for Quality, Cost, Delivery: formula, target, thresholds, data source, frequency, owner
- [ ] 5.2 Define escalation rules (who is informed at amber / red)

### Hour 6 – Events & change control → `work/06_Change_Request_CR01.md`, `work/06_Risk_Register.xlsx`
- [ ] 6.1 Classify each event; CR or absorb
- [ ] 6.2 Write CR-01 with effort, cost, price and schedule impact
- [ ] 6.3 Risk register

### Hour 7 – QCD steering at W4 and W8 → `work/07_QCD_Dashboard.xlsx`
- [ ] 7.1 Check self-reported % complete against the deliverable log and your EV technique
- [ ] 7.2 PV, EV, AC; CV, SV, CPI, SPI; EAC (3 variants), ETC, VAC, TCPI; forecast margin
- [ ] 7.3 OTD and milestone adherence
- [ ] 7.4 RFT, OQD, findings per deliverable; NCR Pareto; 5-Why
- [ ] 7.5 Traffic lights per your Hour-5 thresholds
- [ ] 7.6 Recovery plan with recalculated forecast

### Hour 8 – Reporting & closure
- [ ] 8.1 Status report EN → `work/08_Status_Report_EN.md`
- [ ] 8.2 Lenkungskreis-Vorlage DE → `work/08_Lenkungskreis_DE.md`
- [ ] 8.3 Lessons learned → `work/08_Lessons_Learned.md`
- [ ] 8.4 Rewrite this README: problem → decisions → QCD results

## Glossary
FAL – Final Assembly Line · WP – Work Package (Arbeitspaket) · WPD – Work Package Description · WBS – Work Breakdown Structure (Projektstrukturplan) ·
QCD – Quality, Cost, Delivery · SOI – Standard Operation Instruction · FAI – First Article Inspection ·
NCR – Non-Conformance Report · RFT – Right First Time · OQD – On-Quality Delivery · OTD – On-Time Delivery ·
EVM – Earned Value Management · PV / EV / AC – Planned Value / Earned Value (Fertigstellungswert) / Actual Cost ·
CPI / SPI – Cost / Schedule Performance Index · EAC / ETC / VAC – Estimate at / to Complete, Variance at Completion ·
TCPI – To-Complete Performance Index · BAC – Budget at Completion · CR – Change Request · RACI – Responsible, Accountable, Consulted, Informed ·
Lenkungskreis – Steering Committee
