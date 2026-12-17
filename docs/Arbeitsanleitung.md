# How to fill `work/Projektmonitor_WP03.xlsx`

Only the **yellow cells** are yours. White cells are given. In LibreOffice use `;` between formula arguments.
Save after each tab: **Ctrl+S → "Use Excel 2007-365!"**, then:
```bash
git add -A && git commit -m "Tab X" && git push
```

---

## Tab 1 Stammdaten
- **D5:** your name.
- On tabs 2–7, D5: `='1 Stammdaten'!D5`

## Tab 2 Taktanalyse
Already done (your Hour 1 result). Nothing to fill.

---

## Tab 5 Kalkulation (do this before tab 4)
**Aufwandsschätzung, rows 9–16.** Type in row 9, then copy down to row 16:

| Cell | Formula |
|---|---|
| I9 Erwartet | `=(F9+4*G9+H9)/6` |
| J9 Streuung | `=(H9-F9)/6` |
| L9 Kosten | `=I9*K9` |
| N9 Preis | `=I9*M9` |

**Row 17, Projektmanagement:**
- I17 `=(F17+4*G17+H17)/6*SUM(I9:I16)`
- L17 `=I17*K17`
- N17 `=I17*M17`

**Row 18, Summe:**
- I18 `=SUM(I9:I17)`
- L18 `=SUM(L9:L17)`
- N18 `=SUM(N9:N17)`

**Angebot, column D:**

| Cell | Formula |
|---|---|
| D22 | `=I18` |
| D23 | `=SQRT(SUMSQ(J9:J16))` |
| D24 | `=1*D23` |
| D25 | `=L18` |
| D26 | `=D24*L18/I18` |
| D27 | `=D25+D26` |
| D28 | `=N18+D24*N18/I18` |
| D29 | `=(D28-D27)/D28` |
| D30 | `=IF(D28<='1 Stammdaten'!C9;"ja";"nein")` |
| D31 | `=IF(D29>='1 Stammdaten'!C10;"ja";"nein")` |

---

## Tab 4 Ressourcen
**Stunden je Mitarbeiter, rows 9–14:**
- G9 `=SUMIF('5 Kalkulation'!$E$9:$E$17;D9;'5 Kalkulation'!$I$9:$I$17)`
- H9 `=F9*40*E9`
- I9 `=G9/H9`
- Copy down to row 14.
- Row 15: SUM of columns G, H and J.

**Kapazitätsprüfung, rows 19–27:**
- H19 `='5 Kalkulation'!I9`, and so on down to H27 `='5 Kalkulation'!I17`
- I19 `=F19*40*G19`
- J19 `=H19/I19`
- K19 `=IF(J19<=1;"ok";"Überlast")`
- Copy I, J and K down to row 27.

**Your decision, column L:** for every "Überlast", write a measure, e.g. start earlier, split between two people, or extend the period, and note what it costs.

---

## Tab 3 Termine (status at KW 8)
For each deliverable, using what happened (tab 6 Dokumente, tab 7 Risiken):
- **I, Ende Prognose:** the week you now expect.
- **J, Verzug:** `=I8-G8`
- **K, Status:** erledigt / im Plan / verzögert.

---

## Tab 6 QCD
**Ist-Kosten, rows 9–14:**
- D9 `='4 Ressourcen'!J9`
- F9 `=D9*E9`
- Copy down to row 14.
- F15 `=SUM(F9:F14)`

**Earned Value, rows 19–23 (Budget):**

| Cell | Formula |
|---|---|
| D19 | `='5 Kalkulation'!L9+'5 Kalkulation'!L10` |
| D20 | `='5 Kalkulation'!L11+'5 Kalkulation'!L12` |
| D21 | `='5 Kalkulation'!L13+'5 Kalkulation'!L14` |
| D22 | `='5 Kalkulation'!L15+'5 Kalkulation'!L16` |
| D23 | `='5 Kalkulation'!L17` |

- G19 `=D19*E19` (Planwert)
- H19 `=D19*F19` (Fertigstellungswert)
- Copy G and H down to row 23.
- Row 24: SUM of columns D, G and H.

**Dokumente, rows 28–30:**
- H28 `=IF(E28<=D28;"ja";"nein")`, copied down.
- **Column I:** ja or nein. Your decision: does "angenommen mit Kommentaren" count as first time right?

**QCD-Kennzahlen, column H:**

| Cell | Kennzahl | Formula |
|---|---|---|
| H34 | First Time Right | `=COUNTIF(I28:I30;"ja")/3` |
| H35 | Offene Findings | `=SUM(G28:G30)` |
| H36 | CPI | `=H24/F15` |
| H37 | EAC | `=D24/H36` |
| H38 | Prognose Marge | `=('5 Kalkulation'!D28-H37-'5 Kalkulation'!D26)/'5 Kalkulation'!D28` |
| H39 | SPI | `=H24/G24` |
| H40 | Termintreue | `=COUNTIF(H28:H30;"ja")/3` |

**Ampel, column I.** Example for CPI, I36: `=IF(H36>=0.95;"grün";IF(H36>=0.9;"gelb";"rot"))`. Write the same kind of formula for the other rows using their targets. Colour the cells with Format → Conditional → Condition.
**I41 Gesamtstatus:** the worst traffic light.

---

## Tab 7 Risiken & Nachträge
**Risiken, rows 9–14. Your estimates:**
- **E**, Tragweite in €
- **F**, Wahrscheinlichkeit in %
- **G** `=E9*F9`
- **H**, Maßnahme
- **I**, Kosten Maßnahme
- **J** and **K**, new values after the measure
- **L** `=J9*K9`
- **M** `=L9+I9`
- **N**, Freigabe

Row 4: copy the overloads from tab 4. Row 15: G15 `=SUM(G9:G14)` and M15 `=SUM(M9:M14)`.

**Nachträge, rows 19–20:**
- E19 `=6*'5 Kalkulation'!I13/18`
- F19 `=E19*58`
- G19 `=E19*90`
- E20 `25`
- F20 `=E20*58`
- G20 `=E20*90`
- **H, Status:** your decision, e.g. eingereicht / beauftragt / abgelehnt. Row 21 = sums.

**Ergebnisprognose:**
- D25 `='5 Kalkulation'!D28+G21`
- D26 `='6 QCD'!H37+F21+SUM(I9:I14)`
- D27 `=(D25-D26)/D25`
