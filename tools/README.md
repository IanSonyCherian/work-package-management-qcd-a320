# Tools and repos – when to use them

| Tool / repo | Use in task | Required? |
|---|---|---|
| Excel / LibreOffice Calc | 1–7 | Yes |
| GanttProject – https://github.com/bardsoftware/ganttproject | 4 | Yes |
| airbus/discrete-optimization (SALBP module) – https://github.com/airbus/discrete-optimization | 1 – check your balancing against a solver | Optional |
| mageshkamalnathan96/project-controls-toolkit – https://github.com/mageshkamalnathan96/project-controls-toolkit | 7 – compare your EVM numbers with a second calculation | Optional |
| rangane90/industrial-project-controls – https://github.com/rangane90/industrial-project-controls | 7 – reference for baseline vs. current and recovery scenarios | Reference only |
| mfmadinaveitia1-del/a320-fuselage-agent-control – https://github.com/mfmadinaveitia1-del/a320-fuselage-agent-control | 7 – reference for A320 QCD KPI layout | Reference only (no license stated – do not copy code) |

Rule: do the calculation yourself first. Use a tool only to **check** it, and note any difference.

## Optional setup
```bash
cd tools
git clone https://github.com/airbus/discrete-optimization.git
git clone https://github.com/mageshkamalnathan96/project-controls-toolkit.git
```
Cloned repos are excluded from your repo by `.gitignore`.
