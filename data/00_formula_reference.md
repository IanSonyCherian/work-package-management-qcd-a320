# Formula reference – Work Package Management & QCD steering

These are the standard formulas used in work package control. Use them; do not invent your own.
German terms in brackets are the usual terms in German project offices.

---

## 1. Technical frame (Hour 1)
| KPI | Formula |
|---|---|
| Available time per month | working days × shifts × hours per shift |
| Takt time | available time per month ÷ aircraft per month |
| Theoretical minimum sub-stations | total work content ÷ takt time → round **up** |
| Line efficiency (%) | total work content ÷ (number of sub-stations × takt time) × 100 |

---

## 2. Estimate & offer (Hour 2) – Aufwandsschätzung, Angebot
| KPI | Formula |
|---|---|
| PERT expected value TE (Erwartungswert) | (O + 4·M + P) ÷ 6 |
| PERT standard deviation σ | (P − O) ÷ 6 |
| Project σ (independent tasks) | √(σ₁² + σ₂² + … + σₙ²) |
| Confidence levels (normal distribution) | TE ≈ 50% · TE + 1σ ≈ 84% · TE + 2σ ≈ 98% |
| Labour cost (Selbstkosten) | hours × internal cost rate |
| Sales value (Umsatz) | hours × sales rate |
| Project margin (%) (Projektmarge) | (revenue − total project cost) ÷ revenue × 100 |
| Budget at completion BAC | Σ planned cost of all work packages (excl. management reserve) |

---

## 3. Resources & capacity (Hour 3) – Ressourcen- und Kapazitätsplanung
| KPI | Formula |
|---|---|
| Available hours per week | 40 h × availability % (0 h in absence weeks) |
| Load (%) (Auslastung) | demand hours ÷ available hours × 100 → > 100% = overload |
| Billable utilisation (%) | billable hours ÷ total available hours × 100 |

---

## 4. Baseline (Hour 4) – Performance Measurement Baseline
**PV per period** = budget of the work scheduled up to that period (cumulative).

Earned value technique (EV-Methode) – choose **per deliverable before work starts**, document it, do not change it:
| Technique | Rule | Use for |
|---|---|---|
| 0/100 | 0% until finished, then 100% | short tasks (≤ 1 reporting period) |
| 20/80 (or 50/50) | 20% at start, 100% at finish | short tasks |
| Weighted milestones | each milestone earns a fixed % weight | long tasks with clear intermediate results |
| Physical % complete | verifiable measured progress (e.g. pages released ÷ pages total) | long tasks with countable output |

---

## 5. Cost & Delivery – Earned Value Management (Hours 7) – Earned-Value-Analyse
| KPI | Formula | Read it as |
|---|---|---|
| PV – Planned Value (Planwert) | budget of work scheduled to date | |
| EV – Earned Value (Fertigstellungswert) | Σ (% complete × budget) | |
| AC – Actual Cost (Istkosten) | Σ (booked hours × rate) | |
| CV – Cost Variance (Kostenabweichung) | EV − AC | < 0 = over budget |
| SV – Schedule Variance (Terminabweichung) | EV − PV | < 0 = behind (in €, not days) |
| CPI – Cost Performance Index | EV ÷ AC | < 1 = over budget |
| SPI – Schedule Performance Index | EV ÷ PV | < 1 = behind schedule |
| EAC – Estimate at Completion (typical) | BAC ÷ CPI | current cost efficiency continues |
| EAC (atypical) | AC + (BAC − EV) | past overrun was a one-off |
| EAC (composite) | AC + (BAC − EV) ÷ (CPI × SPI) | cost and schedule pressure both continue |
| ETC – Estimate to Complete | EAC − AC | |
| VAC – Variance at Completion | BAC − EAC | < 0 = forecast overrun |
| TCPI – To-Complete Performance Index | (BAC − EV) ÷ (BAC − AC) | efficiency needed to still hit BAC; > 1.2 is rarely achievable |

---

## 6. Delivery KPIs
| KPI | Formula |
|---|---|
| OTD – On-Time Delivery of deliverables (%) | deliverables submitted on or before due date ÷ deliverables due × 100 |
| Milestone adherence (%) | milestones reached on planned date ÷ milestones due × 100 |

A deliverable that is due and not submitted counts as **late**.

---

## 7. Quality KPIs
| KPI | Formula |
|---|---|
| RFT / FTR – Right First Time (%) | deliverables accepted at first submission ÷ deliverables submitted × 100 (define whether "accepted with comments" counts) |
| OQD – On-Quality Delivery (%) | deliverables with no quality issue ÷ deliverables delivered × 100 |
| Findings per deliverable | review findings ÷ deliverables reviewed |
| NCR Pareto | count per defect type, sort descending, cumulative % = running sum ÷ total × 100 |

---

## 8. Cost tracking per cost element (Projektmonitor, sheet Kosten)
| Column | Formula |
|---|---|
| A – Ursprungsbudget (original budget) | from your offer calculation (frozen at kick-off) |
| A' – Budget aktuell (current budget) | A + approved change requests (beauftragte Nachträge) |
| B – Ist (actual cost to date) | booked hours × internal cost rate |
| C – Obligo (commitment) | purchase order value − cost already booked (only for subcontracted work) |
| D – Aktuell (incurred + committed) | B + C |
| E – Noch zu buchen (estimate to complete, own staff) | remaining hours × internal cost rate |
| G – Gesamtsumme (bottom-up EAC) | D + E |
| H – Abweichung (variance) | A' − G → < 0 = overrun |

The bottom-up EAC (re-estimate of the remaining work) should be compared with the EVM EAC (BAC ÷ CPI). A large gap needs an explanation.

---

## 9. Schedule (sheet Termine)
| KPI | Formula |
|---|---|
| Milestone delay (weeks) | forecast or actual week − baseline week |
| Milestone adherence (%) | milestones reached on baseline date ÷ milestones due × 100 |

---

## 10. Changes and risks (sheet QCD_Cockpit, section 4)
| KPI | Formula |
|---|---|
| Risk score (qualitative) | probability (1–5) × impact (1–5) |
| Expected value of a risk (Erwartungswert) | probability (%) × cost impact (€) |
| Risk coverage check | Σ expected value of open risks ≤ risk reserve from the offer |


---

## Sources
- EVM formulas, EAC variants, TCPI, EV techniques: https://resources.rework.com/libraries/project-management/earned-value-management
- EVM standard ANSI/EIA-748, TCPI and EAC: https://www.pmi.org/blog/earned-value-management
- DOE EVMS Gold Card (CPI, SPI, TCPI): https://www.energy.gov/sites/default/files/2019/03/f60/DOE%20EVMS%20Gold%20Card%2020190308.pdf
- OTD formula: https://tractian.com/en/glossary/on-time-delivery
- OQD in aerospace supply chains: https://www.aerospacemanufacturinganddesign.com/article/managing-supply-chain-disruptions
- Project margin, billable utilisation: https://www.sage.com/en-us/blog/engineering-kpis/
- On-time design deliverables, SPI/CPI for engineering firms: https://www.simplekpi.com/kpi-dashboard-examples/engineering-project-management-kpi-dashboard-example
- German PM standard: DIN 69901 (Projektmanagementsysteme)
