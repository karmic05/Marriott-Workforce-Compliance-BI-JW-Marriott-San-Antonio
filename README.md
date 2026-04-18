# Marriott Workforce Compliance BI — JW Marriott San Antonio

**Power BI solution reconciling disconnected scheduling and time-clock systems to surface a $260K annual union-liability exposure and 4,000+ payroll anomalies across 146 employees.**

> Hult International Business School · DAT-8564 Business Intelligence · MBAN 2026
> Case data is **fictitious** (per case author disclosure) and was provided for educational purposes only.

---

## TL;DR

Two HR systems — **WhenToWork** (planned schedules) and **Kronos 2019** (actual punches) — had zero integration. Payroll ran, but compliance monitoring did not. I built a Power BI layer on top of both to reconcile them, enforce business rules in DAX, detect anomalies, and surface compliance risk that was invisible at the operational level.

- **Data window:** Jul 1, 2025 – Mar 14, 2026 (18 bi-weekly pay periods, ~8.5 months)
- **Scope:** 146 active employees · 36,771 rounded hours · $777.1K payroll
- **Deliverable:** 5-page dashboard + star-schema model + executive memo
- **Tool:** Microsoft Power BI (Power Query M + DAX)

---

## Business Context

The JW Marriott San Antonio Hill Country Resort runs a mixed workforce: unionized full-time employees ($25/hr + benefits ≈ $83K/yr loaded) and part-time college students ($19.17/hr, no benefits). Students are subject to **two hard compliance ceilings**:

| Threshold | Consequence if breached |
|---|---|
| 19 hrs/week | May trigger benefits eligibility |
| 1,000 career hrs | May trigger de facto union membership (≈ +$43K/yr per worker) |

Neither Kronos 2019 (legacy, no API, .xls export only) nor WhenToWork (read-only API since TCP acquisition in 2023) tracks these ceilings. A global system replacement is not planned until Summer 2028. Until then, the gap must be bridged with analytics.

---

## Data Sources

| System | Purpose | Format | Constraint |
|---|---|---|---|
| **WhenToWork (W2W)** | Planned shifts — students only | .xlsx | Read-only API, no actuals |
| **Kronos (UKG) 2019** | Actual punches — all employees | .xls (corrupted footer) | No biometrics, no API |
| **Oracle PeopleSoft** | Payroll (downstream, summary only) | — | Batch-only, no shift detail |

---

## Tech Stack

- **Power BI Desktop** — data model, visuals, report pages
- **Power Query (M)** — ETL, rounding logic, schema shaping
- **DAX** — measures, time intelligence, anomaly flags
- **Star schema** — 3 dimensions × 2 facts

---

## Data Model

```
dimEmployee ─┐
dimPosition ─┼──< factPlannedScheduleW2W
dimCalendar ─┼──< factActualScheduleKronos
             ┘
```

**Dimension tables**
- `dimEmployee` — employee master (hire date, type, hourly rate, department)
- `dimPosition` — role / department hierarchy
- `dimCalendar` — date table with pay-period, week-ending, fiscal-period attributes

**Fact tables**
- `factPlannedScheduleW2W` — grain: one row per planned shift per student
- `factActualScheduleKronos` — grain: one row per punch pair per employee per day

---

## ETL Highlights

1. **Kronos file sanitization** — stripped corrupted footer rows, converted legacy .xls to .xlsx, normalized punch timestamps.
2. **7-minute rounding rule** applied in Power Query *before* any aggregation (critical — otherwise every downstream calc is wrong).
3. **Missed-punch detection** — any shift duration > 16 hours flagged for HR correction and cross-referenced against W2W planned schedule.
4. **Calendar-driven joins** — Sunday–Saturday workweek enforced to match payroll calendar; all overtime computed off weekly totals, not daily.

---

## Key DAX Measures

| Measure | Logic |
|---|---|
| `RoundedHours` | Applies 7-min rule to every punch pair before summing |
| `WeeklyHoursTotal` | Σ `RoundedHours` per employee, Sunday–Saturday |
| `OvertimeHours` | `MAX(0, WeeklyHoursTotal - 40)` |
| `CumulativeCareerHours` | Running total from hire date; flags at 900 / 950 / 1000 |
| `MissedPunchFlag` | Punch-in with no punch-out inside 16-hour window |
| `AbsenteeismRate` | Planned shifts without matching actual / Total planned |
| `GamingFlag` | 5+ consecutive punches within 6–7 min of a quarter-hour mark |
| `PayPeriodSpend` | Σ (`RoundedHours` × `HourlyRate`) per employee per period |

---

## Report Pages

1. **Department Manager Dashboard** — weekly shift grid, planned vs. actual, 19-hour cap indicator
2. **HR Compliance & Punch Audit** — missed-punch table, night-punch anomalies, 1,000-hour cumulative tracker, gaming detection
3. **Overtime Tracking** — weekly OT summary, OT cost by dept/employee, seasonal trend
4. **Absenteeism & Schedule Adherence** — attendance rate, day-of-week patterns, chronic-absentee flags
5. **Executive One-Pager** — single-screen summary for CFO / GM / HR Director

---

## Key Findings

- **6 students breached the 1,000-hour ceiling** (Cuellar, Huang, Salon, Hudson, Roblero, Ortiz) → combined estimated exposure **$259,956/yr** if converted to benefits-eligible union status.
- **4,000+ gaming-rule flags** where employees punched consistently within 6–7 min of a quarter-hour — warrants threshold calibration and policy review.
- **53 night-punch anomalies** between 11 PM and 5 AM; with no Kronos biometrics, buddy-punching cannot be ruled out.
- **Rivera: 164 of 169 planned shifts missed (97% absence rate)** — occupies a roster slot, contributes zero hours. Three others > 60% absenteeism.
- **Cafe + Catering concentrate 65% of all overtime cost ($33K)** — structural understaffing, not individual behavior.
- **Property-wide schedule adherence: 83.57%** — 1 in 6 planned shifts had no confirmed punch-in.

---

## SMART Recommendations (from exec memo)

1. **By Apr 30** — HR to assess all six career-ceiling breaches for benefits/union status; deploy Power BI weekly-alert subscriptions at 15-hour threshold. Target: zero new breaches by Jun 30.
2. **By May 9** — remove chronic absentees from W2W roster; hire 2–3 part-time students for Cafe/Catering. Target: 40% reduction in Cafe/Catering OT by end of Q2.

---

## Limitations & Honest Pitfalls

- **No biometrics at the source.** Kronos 2019 cannot distinguish buddy-punching from legitimate punches; "gaming" and "impersonation" flags are indicative, not conclusive.
- **Gaming threshold is heuristic.** A 6–7 minute window catches genuine habit alongside intentional exploitation; the 4,000 flag count almost certainly needs calibration before HR action.
- **No shift-level data in PeopleSoft.** Anomalies corrected post-close cannot be retroactively reconciled — this solution shifts detection earlier in the cycle but does not fix the upstream pipeline.
- **Single-property scope.** Findings do not generalize to other JW Marriott locations without re-ETL against their local Kronos exports.
- **Hourly rate is a case-author estimate**, not a live PeopleSoft feed — payroll figures are directionally accurate, not audit-grade.

---

## Repo Structure

```
marriott-workforce-compliance-bi/
├── README.md
├── pbix/
│   └── Mariott_Emp_Tracker_A1_Jainam.pbix
├── docs/
│   ├── Executive_Narrative.docx       # 1-page exec memo
│   └── Case_Study.pdf                 # assignment brief
├── data/
│   └── raw/                           # W2W + Kronos source files (fictitious)
└── screenshots/
    ├── star_schema.png
    ├── page1_dept_dashboard.png
    ├── page2_hr_compliance.png
    ├── page3_overtime.png
    ├── page4_absenteeism.png
    └── page5_executive.png
```

---

## Author

**Jainam Gogree** — MBAN, Hult International Business School (Boston) · [LinkedIn](#) · [Portfolio](#)

Built solo as part of Hult's individual assessment policy. Case data is fictitious; Marriott corporate context sourced from public 10-K filings.
