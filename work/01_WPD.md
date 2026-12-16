# WP-03 – Work Package Description (WPD)

| Field | Entry |
|---|---|
| Work package | WP-03 Industrialisation Station X – System Installation |
| Customer | Aircraft OEM, A320-family FAL Hamburg (fictional) |
| Work Package Manager | *Ian* |
| Version / date | v0.1 / |

---

## 1. Takt analysis (Task 1.1)
Show every calculation step. Source: `data/01_customer_requirements.md`.

| Item | Calculation | Result |
|---|---|---|
| Available working time per month | 21 days × 2 shifts × 7.5 h | 315 h |
| Current takt time (14 aircraft/month) | 315 h ÷ 14 | 22.50 h |
| Target takt time (16 aircraft/month) | 315 h ÷ 16 | 19.69 h |
| Required takt reduction | (22.50 − 19.69) ÷ 22.50 | 12.5 % |
| Rate reached with exactly −10% takt | 315 h ÷ (22.50 × 0.9 = 20.25 h) | 15.6 aircraft/month |

**Conclusion on REQ-02 :** REQ-02 is not sufficient: −10 % gives a takt of 20.25 h and only 15.6 aircraft/month. REQ-01 (16 aircraft/month) needs a takt of 19.69 h.

---

## 2. Technical decision (Task 1.2)
Calculations in `work/01_Technical_Decision.xlsx`. Summarise here:

| Item | Result |
|---|---|
| Total work content (h) | 40.5 h today · 38.5 h with option 1 |
| Minimum sub-stations at target takt | 3 today · 2 with option 1 |
| Line balancing option 1 | X1 = A, B, C, D, F → 19.0 h · X2 = E, G, H, I, J, K, L → 19.5 h (both ≤ 19.69 h) |
| Chosen option | Option 1 – jig modification  |
| Consequence for scope (does D2 exist?) | Yes – D2 (jig modification specification) is achieved. |

---

## 2b. Clarification questions to the customer (Task 1.3)
One question per vague requirement. Say what answer you need and by when.

| Req. | What is unclear | Question to customer | Needed by (week) |
|---|---|---|---|
| | | | |
| | | | |
| | | | |

---

## 3. Scope (Task 1.4)
### 3.1 In scope

### 3.2 Exclusions (at least 3)
1.
2.
3.

### 3.3 Deliverables & acceptance criteria
Acceptance criteria must be **measurable** (number, document status or signature).

| ID | Deliverable | Acceptance criterion | Accepted by |
|---|---|---|---|
| D1 | Line balancing study | | |
| D2 | Jig modification specification | | |
| D3 | Updated SOIs | | |
| D4 | FAI support & handover | | |

### 3.4 Assumptions

### 3.5 Milestones
| ID | Milestone | Planned week | Entry criterion |
|---|---|---|---|
| M0 | Kick-off | | |
| M1 | Line balancing approved | | |
| M2 | Tooling design freeze | | |
| M3 | SOI released | | |
| M4 | FAI passed | | |
| M5 | WP closure | | |

---

## 4. Requirements matrix (Task 1.5)
| Req. | Deliverable | Acceptance criterion | Verification method (review / test / inspection / analysis) | Status |
|---|---|---|---|---|
| REQ-01 | | | | open |
| REQ-02 | | | | open |
| REQ-03 | | | | open |
| REQ-04 | | | | open |
| REQ-05 | | | | open |
| REQ-06 | | | | open |
