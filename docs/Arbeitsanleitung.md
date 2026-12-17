# How to fill `work/WP03_Project_Monitor.xlsx`

Only the **orange cells** are yours. White cells are given data. In LibreOffice, separate formula arguments with `;`.
Save after each tab: **Ctrl+S → "Use Excel 2007-365!"**, then commit:
```bash
git add -A && git commit -m "tab X done" && git push
```

---

## Tab 1 – Work Package
Only your name in **Work Package Manager** (B6). Read the tab once: it shows what the customer wants (R1–R6), what you deliver (D1–D4), when, and when it counts as accepted.

---

## Tab 2 – Estimate & Capacity
*Job ad: "technische Angebote und Aufwandsschätzungen", "Ressourcen- und Kapazitätsplanung"*

**A – Effort estimate, rows 11–18** (type in row 11, then copy down to row 18):

| Cell | Formula |
|---|---|
| H11 Expected hours | `=(E11+4*F11+G11)/6` |
| I11 Uncertainty σ | `=(G11-E11)/6` |
| K11 Cost | `=H11*J11` |
| M11 Price | `=H11*L11` |

**Row 19, project management:** H19 `=(E19+4*F19+G19)/6*SUM(H11:H18)` · K19 `=H19*J19` · M19 `=H19*L19`
**Row 20, Total:** H20 `=SUM(H11:H19)` · K20 `=SUM(K11:K19)` · M20 `=SUM(M11:M19)`

**B – Offer, column H rows 24–33:**

| Cell | Formula |
|---|---|
| H24 | `=H20` |
| H25 | `=SQRT(SUMSQ(I11:I18))` |
| H26 | `=1*H25` |
| H27 | `=K20` |
| H28 | `=H26*K20/H20` |
| H29 | `=H27+H28` |
| H30 | `=M20+H26*M20/H20` |
| H31 | `=(H30-H29)/H30` (format as %) |
| H32 | `=IF(H30<=90000;"yes";"no")` |
| H33 | `=IF(H31>=0.25;"yes";"no")` |

**C – Capacity, rows 38–46:** G = link to the task's expected hours (e.g. G38 `=H11`, … G46 `=H19`) · H38 `=E38*40*F38` · I38 `=G38/H38` (format as %) · J38 `=IF(I38<=1;"ok";"overload")`, copied down.
**Your decision:** for every "overload", write an action in column K (e.g. start the task earlier, split it between two people, move part to nearshore) and what it costs you.

---

## Tab 3 – QCD Status W8
*Job ad: "Steuerung von Quality, Cost und Delivery (QCD)"*

**A – Actual cost:** D10 `=B10*C10`, copied to D15 · D16 `=SUM(D10:D15)` → **AC**

**B – Progress:** budget per deliverable from tab 2 (`'2 Estimate & Capacity'!` = tab 2):
- B21 `='2 Estimate & Capacity'!K11+'2 Estimate & Capacity'!K12` (D1)
- B22 `…K13+…K14` (D2) · B23 `…K15+…K16` (D3) · B24 `…K17+…K18` (D4) · B25 `='2 Estimate & Capacity'!K19` (PM)
- E21 `=B21*C21` (PV) · F21 `=B21*D21` (EV), copied to row 25 · row 26 = SUM of each column

**C – Documents, rows 31–33:** G31 `=IF(D31<=C31;"yes";"no")` · H31 yes or no: was it accepted at first submission? You decide whether "accepted with comments" counts.

**D – KPIs, column F rows 37–43:**

| Row | KPI | Formula |
|---|---|---|
| 37 | RFT | `=COUNTIF(H31:H33;"yes")/3` |
| 38 | Open findings | `=SUM(F31:F33)` |
| 39 | CPI | `=F26/D16` |
| 40 | EAC | `=B26/F39` |
| 41 | Forecast margin | `=('2 Estimate & Capacity'!H30-F40-'2 Estimate & Capacity'!H28)/'2 Estimate & Capacity'!H30` |
| 42 | SPI | `=F26/E26` |
| 43 | OTD | `=COUNTIF(G31:G33;"yes")/3` |

**Status, column G:** green / amber / red by the rule under the table. Example for CPI: `=IF(F39>=0.95;"green";IF(F39>=0.9;"amber";"red"))`. Then colour the cells with Format → Conditional → Condition.
**B45:** overall status = the worst of all KPIs.

---

## Tab 4 – Changes & Actions
*Job ad: "koordinierst die Umsetzung von Kundenanforderungen bis zur erfolgreichen Projektabwicklung"*

**A – Events, rows 11–15. Your decisions:**
- **Type:** customer change / internal / supplier
- **Who pays?** customer (via change request) or us
- **Extra hours:**
  - W3 = 6 pages × (task 3.1 hours ÷ 18)
  - W5 = 25 h
  - W6 = 0
  - W7 = 0
  - W8 = 40 h
- **Extra cost** = hours × cost rate of the role (MEB 58, MEA 58, TD 32)
- **Change request price** = hours × sales rate, **only** if the customer pays
- **Delay:** in weeks
- Row 16 = totals

**B – Recovery actions, rows 21–24:** at least 2 actions to bring SPI and margin back, each with type, effect, extra cost, owner and week.

**C – Forecast, column E rows 28–31:**
- Revenue = offer price + approved change request prices
- Total cost = EAC (tab 3) + extra cost + action cost
- Margin = (revenue − cost) ÷ revenue
- FAI week after the supplier delay

**D – Row 34:** one sentence: which decision you need from the customer (e.g. approve the change request for the A321 pages).
