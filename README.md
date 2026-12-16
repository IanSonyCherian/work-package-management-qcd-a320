# Work Package Management & QCD Steering – A320-family FAL Station X

> **Fictional case, simulated data.** Portfolio project. No real company data is used.

## Role
You are the **Work Package Manager** at an engineering services provider (Ingenieursdienstleister).
Your customer is the Final Assembly Line (FAL) of an aircraft OEM in Hamburg (fictional).
The station must support a **rate increase**. The work package is a **fixed-price** contract (PSP element P-2027-0103-WP03).
You own it from requirements to closure and steer **Quality, Cost and Delivery (QCD)** with a **Projektmonitor**.

## Rules
1. Use only the input data in `data/`. Formulas: `data/00_formula_reference.md`.
2. **No number without a formula.** Orange cells = your formulas or entries; never typed results.
3. Every decision has: options → criteria → choice → reason.
4. Missing data: write your assumption down, then proceed.
5. Never edit `data/`. All your work goes into `work/`.
6. Commit after every task: `git commit -m "2.3 PERT estimate"`.

## Files in `work/`
| File | Purpose |
|---|---|
| `01_Arbeitspaket_WP03.xlsx` | Work Package Description: Anforderungen, Taktanalyse, Austaktung, Entscheidung, Leistungsumfang, Anforderungsmatrix |
| `02_Kalkulation_Angebot.xlsx` | WBS, PERT estimate, cost, offer price, margin |
| `04_Schedule/` | GanttProject schedule |
| **`Projektmonitor_WP03.xlsx`** | **Control workbook, 6 sheets: Stammdaten · Ressourcen · Termine · Kosten · EV · QCD-Cockpit** |
| `06_Change_Request_CR01.md` | Formal change request (Nachtrag) |
| `08_*.md` | Status report (EN), Lenkungskreis-Vorlage (DE), lessons learned |

## How to fill the workbooks
Step-by-step instructions, terms and formulas: **`docs/Arbeitsanleitung.md`**. The workbooks themselves contain only project content.

## Task list – tick off as you go (`[x]`)

### Hour 1 – Requirements & WPD → `01_Arbeitspaket_WP03.xlsx`
- [ ] 1.1 Takt analysis; check REQ-02 (−10%) against REQ-01
- [ ] 1.2 Work content, minimum sub-stations; decide option 1 or 2 (decides whether D2 exists)
- [ ] 1.3 Clarification questions for vague requirements
- [ ] 1.4 WPD: scope, exclusions, deliverables, measurable acceptance criteria, assumptions
- [ ] 1.5 Requirements matrix

### Hour 2 – Estimate & offer → `02_Kalkulation_Angebot.xlsx`, monitor sheet **Stammdaten**
- [ ] 2.1 WBS (3 levels) incl. review loops and PM
- [ ] 2.2 PERT per task: TE, σ; project σ
- [ ] 2.3 Cost (internal rate) and sales value (sales rate) per task
- [ ] 2.4 Risk reserve from σ and confidence level
- [ ] 2.5 Offer price and margin vs. REQ-06 ceiling and 25% target; decide if it does not fit
- [ ] 2.6 Stammdaten: your name, end date, offer price, BAC, reserve, margin, period dates

### Hour 3 – Team & capacity → sheet **Ressourcen** (sections 1–5)
- [ ] 3.1 RACI (one "A" per row)
- [ ] 3.2 Availability, planned hours, load per role and week
- [ ] 3.3 Resolve every overload; document trade-offs

### Hour 4 – Baseline → `04_Schedule/`, sheets **Termine (1), Kosten (A), EV (1–2)**
- [ ] 4.1 Schedule in GanttProject; critical path; milestone weeks into Termine
- [ ] 4.2 Kosten column A (Ursprungsbudget) per cost element
- [ ] 4.3 EV technique per deliverable; PV baseline P1–P4

### Hour 5 – QCD system → sheet **QCD-Cockpit (1, 3)**, **Stammdaten (checks)**
- [ ] 5.1 KPI catalogue: ≥ 2 KPIs each for Q, C, D with formula, target, thresholds, source, owner
- [ ] 5.2 Escalation rules
- [ ] 5.3 Build the 4 consistency checks on Stammdaten

### Hour 6 – Change control & risks → sheet **QCD-Cockpit (4)**, `06_Change_Request_CR01.md`
- [ ] 6.1 Classify each event: customer change / internal / supplier; Nachtrag or absorb
- [ ] 6.2 Effort, cost, price and expected value per event; check coverage by risk reserve
- [ ] 6.3 Write CR-01

### Hour 7 – Period close P1 and P2 → sheets **Ressourcen (6), Kosten, EV (3–4), Termine (1–3), QCD-Cockpit (2, 5)**
- [ ] 7.1 Actual hours per period from the cumulative SAP values
- [ ] 7.2 Kosten: Ist, Obligo, Noch zu buchen, Gesamt, Abweichung; margin forecast
- [ ] 7.3 EV: progress check, EV, AC, CPI, SPI, EAC ×3, TCPI; compare with bottom-up EAC
- [ ] 7.4 Termine: forecast, OTD, milestone adherence, RFT, OQD
- [ ] 7.5 QCD-Cockpit: traffic lights, escalations, recovery plan with recalculated forecast

### Hour 8 – Reporting & closure
- [ ] 8.1 Status report EN → `08_Status_Report_EN.md`
- [ ] 8.2 Lenkungskreis-Vorlage DE → `08_Lenkungskreis_DE.md`
- [ ] 8.3 Lessons learned → `08_Lessons_Learned.md`
- [ ] 8.4 Rewrite this README: problem → decisions → QCD results (screenshot of the QCD-Cockpit)

## Glossary
FAL – Final Assembly Line · WP – Work Package (Arbeitspaket) · PSP – Projektstrukturplan (WBS) · WPD – Work Package Description ·
QCD – Quality, Cost, Delivery · SOI – Standard Operation Instruction · FAI – First Article Inspection · NCR – Non-Conformance Report ·
RFT – Right First Time · OQD – On-Quality Delivery · OTD – On-Time Delivery · EVM – Earned Value Management ·
PV / EV / AC – Planned Value / Earned Value (Fertigstellungswert) / Actual Cost (Ist) · CPI / SPI – Cost / Schedule Performance Index ·
EAC / ETC / VAC – Estimate at / to Complete, Variance at Completion · TCPI – To-Complete Performance Index · BAC – Budget at Completion ·
Obligo – commitment (ordered, not yet booked) · Nachtrag – change request to the customer ·
Erwartungswert – expected value · Deckungsbeitrag – contribution margin · Lenkungskreis – steering committee
