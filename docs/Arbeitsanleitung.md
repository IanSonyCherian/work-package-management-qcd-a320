# Arbeitsanleitung – how to fill the workbooks

The workbooks in `work/` contain only project content. All instructions are here.
In the workbooks: **orange cells** = your entries and formulas. Hover over a header with a **red triangle** for a short note.
Formulas: `data/00_formula_reference.md`. In LibreOffice, separate formula arguments with `;`.
Save after every task: **Ctrl+S → "Use Excel 2007-365!"**, then commit.

---

## Hour 1 – `01_Arbeitspaket_WP03.xlsx`
- **Taktanalyse:** takt time = how often one aircraft must leave the station (available time ÷ aircraft per month). It is a time limit, not the work needed.
- **Austaktung:** X1 and X2 are two consecutive work positions of Station X. The aircraft section stays max. one takt at each. Rule 1: hours per position ≤ target takt. Rule 2: an operation can only be at X1 if all its predecessors are at X1.
- **Entscheidung:** weights add up to 100%, score 1–5, weighted = weight × score.
- **Anforderungen:** rate REQ-03 and REQ-04 (klar / unklar / widersprüchlich) and write their clarification questions – answer needed before the dependent work starts.
- **Leistungsumfang:** in scope, exclusions, measurable acceptance criteria per deliverable, assumptions, milestone entry criteria and weeks.
- **Anforderungsmatrix:** per requirement the deliverable that fulfils it, the acceptance criterion and how it is proven (review / test / inspection / analysis).

---

## Hour 2 – `02_Kalkulation_Angebot.xlsx`

**Terms:** PSP (WBS): level 1 = work package, level 2 = deliverables D1–D4 + PM (given), level 3 = your tasks (orange rows) · O / M / P = optimistic / most likely / pessimistic hours **per unit** (`data/05_estimation_basis.csv`) · TE = expected hours · σ = uncertainty.

**Sheet PSP-Kalkulation**
1. One task per orange row under its deliverable: PSP-Nr. (e.g. 1.1.1), task, deliverable, role (WPM, MEA, MEB, QE, TD, IE), quantity, unit, O/M/P.
   - D1 → time study (per operation, 12) + line balancing study
   - D2 → jig modification specification (1)
   - D3 → SOI writing (per page, 18) + SOI review loop (per page, 18)
   - D4 → FAI support (1)
   - Only the 18 original SOI pages. The A321 pages come later as a change request.
2. Formulas per task row (row n):

| Column | Formula |
|---|---|
| TE je Einheit (J) | `=(Gn+4*Hn+In)/6` |
| σ je Einheit (K) | `=(In-Gn)/6` |
| TE gesamt (L) | `=Jn*En` |
| σ gesamt (M) | `=Kn*En` |
| σ² (N) | `=Mn^2` |
| Kostensatz (O) | `=INDEX('Stundensätze'!$E$…;MATCH(Dn;'Stundensätze'!$B$…;0))` – hover the header for the exact range |
| Kosten (P) | `=Ln*On` |
| Verkaufssatz (Q) | same INDEX/MATCH with column D of Stundensätze |
| Umsatz (R) | `=Ln*Qn` |

3. Row 1.5.1 Projektmanagement: Menge = SUM of TE gesamt of all other tasks; O = 12%, M = 14%, P = 16%. Same formulas.
4. Summe row: SUM of L, N, P, R.

**Sheet Angebot:** fill top to bottom – column "Berechnung" gives each formula. z = your choice (1 ≈ 84%, 2 ≈ 98% confidence) – justify it. If the offer price is above €160,000 or the margin below 25%, write what you do (cut scope, clarify a requirement, accept lower margin, use more nearshore hours).

**Projektmonitor → Stammdaten:** Projektleiter (your name), Projektende (`=DATE(2027;1;4)+16*7`), Angebotspreis / BAC / Risikoreserve / Marge (link or copy from Angebot), period start/end dates (P1 starts 04.01.2027, each period 28 days).

---

## Hour 3 – Projektmonitor → **Ressourcen**
- **RACI:** R = does the work · A = accountable, exactly one per row · C = consulted · I = informed. "Anzahl A" = `=COUNTIF(F…:K…;"*A*")` → must be 1.
- **Verfügbarkeit:** 40 h × availability % per week; 0 in absence weeks (MEA W10–W11, IE before W5).
- **Planbedarf:** spread each role's hours from the calculation over the weeks of your schedule. Row sum = calculation.
- **Auslastung:** `=IFERROR(plan cell/availability cell;0)`; conditional formatting > 100% red.
- **Maßnahmen bei Überlast:** for each overload: what you do (move week, move to nearshore, other person) and what it costs.

---

## Hour 4 – Baseline
- **Schedule** in GanttProject (`work/04_Schedule/README.md`); milestone weeks into **Termine → Basisplan**.
- **Kosten → Ursprungsbudget (A):** hours per role from the calculation × internal rate; Risikoreserve row.
- **EV → EV-Methode:** per deliverable 0/100, 20/80, weighted milestones or physical % (e.g. SOI pages released ÷ 18) + reason.
- **EV → Planwert:** budget per deliverable; PV P1–P4 = cumulative budget of work planned to be done by W4, W8, W12, W16. PV P4 = budget.

---

## Hour 5 – Projektmonitor → **QCD-Cockpit** (Kennzahlen, Eskalation) and **Stammdaten** (Plausibilitätsprüfung)
- ≥ 2 KPIs per letter from the formula reference (e.g. Q: RFT, findings per review · C: CPI, margin forecast, VAC · D: SPI, OTD, milestone adherence) with target and green / amber / red limits.
- Escalation: who is informed at amber / red, within how many days, what action.
- Plausibilitätsprüfung: each check as a comparison formula returning TRUE/FALSE + conditional formatting.

---

## Hour 6 – **QCD-Cockpit → Änderungen und Risiken**, `06_Change_Request_CR01.md`
For each event: class (customer change / internal / supplier) → Nachtrag (customer pays) or internal (reduces margin) → effort from the estimation basis, cost = h × internal rate, price = h × sales rate, expected value = probability × cost. Σ open risks ≤ Risikoreserve. Then write CR-01.

---

## Hour 7 – period close P1 (W4) and P2 (W8)
- **Ressourcen → Ist vs. Plan:** SAP values are cumulative: P1 = W4 · P2 = W8 − W4.
- **Kosten:** Ist = SAP hours × internal rate · Obligo (nearshore only) = order value − booked · Noch zu buchen = remaining hours × rate · Gesamt = Aktuell + Noch zu buchen · Abweichung = Budget aktuell − Gesamt.
- **Termine:** Prognose/Ist per milestone; Pünktlich / First Time Right per document; OTD, RFT, OQD (decide and write your rule for "angenommen mit Kommentaren").
- **EV:** check the team's progress claims against the document list with your EV technique; then EV, AC, CPI, SPI, EAC ×3, VAC, TCPI; compare with the bottom-up EAC (Kosten, Gesamt).
  Example: budget 100 €, plan 50% done → PV 50; really 40% done → EV 40; spent 60 → AC 60 → SPI 0.8 (behind), CPI 0.67 (over budget).
- **QCD-Cockpit:** values P1/P2 linked from the sheets, status by IF formula; recovery plan (fast-track, crash, re-scope, Nachtrag) with cost and gain; forecast SPI, EAC, margin, M4 after measures.

---

## Hour 8 – reporting
`work/08_Status_Report_EN.md`, `work/08_Lenkungskreis_DE.md`, `work/08_Lessons_Learned.md`; then rewrite `README.md` (problem → decisions → QCD results, screenshot of the QCD-Cockpit).
