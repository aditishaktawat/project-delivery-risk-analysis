# IT Portfolio Delivery Risk & Timeline Analytics (Power BI)

## Project Overview

This project is an end-to-end Power BI reporting solution built for a fictional IT services PMO (**Nexora**) managing **30 projects**, **1,500 tasks**, and **150 milestones** across five departments in 2025.

Instead of working off a single flat table, the report pulls from **12 monthly Excel snapshot files** (10,807 task-snapshot rows) combined with four master lookup tables. The goal was to turn scattered month-end status updates into a reliable executive view of portfolio health, delay root causes, effort overruns, and schedule variance.

> **Executive Summary:** For a short, non-technical walkthrough of the findings and recommended actions, view the [Project Delivery & Risk Review (PDF)](docs/executive_summary.pdf).

---

## Business Problem

Every month, project teams submit updated Excel task trackers. Management had plenty of files, but they still couldn't get straight answers to basic delivery questions:

* **Moving targets:** A single task changes status across months (e.g., *In Progress* in January, *Blocked* in February, *Completed* in March), making simple row counts inaccurate.
* **Cumulative effort confusion:** Hours are logged as running totals (`Actual_Effort_Hours_To_Date`), so summing them across monthly files double-counts work and hides how much effort actually went into a given month.
* **Blind spots in delivery risk:** Leadership could see that projects were slipping, but couldn't separate isolated task delays from systemic estimation or scoping problems.

---

## Business Questions Answered

This dashboard was designed around five core PMO questions:

1. **Portfolio Health:** How many projects are active right now, and how many are at high delivery risk?
2. **Current Bottlenecks:** Which tasks are overdue or blocked this month, and how have those numbers trended over the year?
3. **Root Causes:** Why are tasks getting delayed, and how many critical milestones are still overdue at month-end?
4. **Effort Overruns:** Where is actual effort running above the original estimate, and which projects have the largest variance?
5. **Schedule Reality:** How do actual project completion dates and timelines compare against what was originally planned?

---

## My Thinking Process

Before building any visuals, I had to solve two data-modeling traps that usually break project management dashboards:

1. **Handling Snapshot Grain Without Double-Counting** Because the same `Task_ID` appears in multiple monthly files, connecting a standard date slicer directly to the fact table would break either the point-in-time KPIs or the full-year trend charts. To fix this, I built a **disconnected reporting-month table (`dim_reporting_Month`)**. In DAX, current-state KPIs filter `fact_task` to the exact selected month-end date, while trend visuals use `CALCULATE` with targeted `REMOVEFILTERS` so the chart still shows the full Jan–Dec trajectory.

2. **Converting Cumulative Hours into Monthly Effort** Since `Actual_Effort_Hours_To_Date` is a running total, I couldn't just sum it by month. In Power Query, I duplicated `fact_task`, shifted each snapshot date forward to the next month-end, and merged it back onto `fact_task` by `Task_ID` and date. Subtracting the prior month's cumulative hours from the current month's gave me true incremental monthly effort (`Monthly_Effort_Hours`), matching **86.75%** of rows to a prior-month record (with the remaining 13.25% being first-time task appearances).

---

## Dashboard Structure

The report is split into three focused pages, moving from high-level status to root causes and schedule tracking:

### 1. Project Overview

Tracks portfolio health as of the selected reporting month (December 2025 by default): active projects with MoM change, overdue and blocked task counts, overdue task rate, active projects by risk tier, monthly bottleneck trends, top 3 delayed projects, and department-wise effort distribution.

![Project Overview](images/01_project_overview.png)

### 2. Delay Analysis

Digs into *why* work is slipping: overdue critical milestones, count of projects exceeding effort estimates, delay reason breakdown, monthly incremental effort trend, and a project-level actual vs. estimated effort variance table.

![Delay Analysis](images/02_delay_analysis.png)

### 3. Project Timeline

A Gantt view grouped by department comparing planned start-to-end timelines against actual completion dates, current project status (*Active* vs. *Completed*), and schedule variance in days.

![Project Timeline](images/03_project_timeline.png)

---

## Key Findings

Based on the December 2025 reporting snapshot:

* **High risk across a high-stakes portfolio:** Out of **15 active projects** (`-9` vs. previous month as year-end initiatives closed), **14 are Critical or High priority**, and **12 (80%) are classified as High Risk**.
* **Nearly half of open work is overdue:** **44 of 93 incomplete tasks (47.3%)** are overdue, averaging **22.4 days late**.
* **Blockers are rising despite fewer active projects:** Even though active projects dropped by 9 and overdue tasks fell by 14 MoM, **blocked tasks increased by +2 to 25**. Historically, spikes in blocked tasks (March, June, and September) directly precede or coincide with surges in overdue tasks.
* **Long-tail bottlenecks drive the worst delays:** The top 3 delayed projects—*BluePeak Holdings – Application Modernization* (50.5 avg delay days), *Nova Commerce – Cloud Migration* (44.0 days), and *Pinnacle Finance – Data Platform* (41.0 days)—each have only **1 to 2 overdue tasks**. Their delays are nearly double the portfolio average, pointing to single stalled items rather than broad team failure.
* **Chronic under-estimation:** **27 of 30 projects (90%)** have exceeded their estimated effort, accumulating **+9.93K variance hours** out of **80,388.8 total actual hours**. Cloud Migration and ERP Implementation projects account for the top 5 overruns (running 21%–29% over estimate).
* **Internal issues drive 84% of delays:** The top 5 delay reasons—*Environment/Infrastructure* (8), *Requirement Clarification* (8), *Dependency Blockage* (7), *Scope Change* (7), and *Technical Issues* (7)—account for **37 of 44 overdue tasks**. External factors like *Client Approval Delay* (3) and *Vendor Delay* (2) are minor by comparison.
* **Q3 capacity ceiling:** Monthly effort climbed to **7.8K–8.0K hours/month** across July–September, peaking in **September (8.0K hours)**—the exact month blocked and overdue tasks hit their annual high.
* **Highest-risk project overall:** *Nova Commerce – Cloud Migration* shows up as a red flag across pages, logging the highest actual effort (**3.56K hours**), the 3rd-largest effort overrun (**+0.63K hours**), and the 2nd-worst average delay (**44.0 days**).
* **Late delivery is the norm:** Nearly every completed project on the Gantt chart finished behind schedule (+8 to +55 days late). **PRJ-006** (Enterprise Apps) is the only visible project that finished ahead of schedule (**-12 days**).

---

## Recommendations

* **Re-baseline Cloud Migration and ERP estimates:** Since 90% of projects overrun their estimates—with Cloud Migration and ERP consistently 21%–29% over—add a 20–25% historical contingency buffer to scoping templates for these project types.
* **Introduce a pre-kickoff readiness gate:** Because 84% of overdue tasks stem from internal environment, dependency, and requirement gaps, require environment provisioning and requirement sign-off before tasks move into active build sprints.
* **Run targeted unblock reviews on long-tail tasks:** Focus immediate PMO intervention on tasks overdue by more than 30 days and the **7 overdue critical milestones**, starting with *Nova Commerce – Cloud Migration*.
* **Cap concurrent Q3-style workload peaks:** Portfolio congestion visibly spikes once monthly effort hits \~7.8K–8.0K hours. Staggering high-priority project kickoffs to stay under \~7.5K hours/month should reduce dependency pileups.
* **Audit PRJ-006 as an internal benchmark:** Review how *PRJ-006* (Enterprise Apps) finished 12 days early to see which scoping or execution habits can be replicated across other teams.

---

## Project Workflow

All data cleaning and transformation were handled in **Power Query**, with business logic built in **DAX**:

1. **Folder Combine:** Appended all 12 monthly Excel task files into a single `fact_task` table.
2. **Data Type Cleanup:** Standardized ISO dates to Date type and converted `progress_pct` into percentages.
3. **Master Lookup Merge:** Merged `Project_ID`, `Priority`, `Planned_Start_Date`, `Planned_End_Date`, and `Estimated_Effort_Hours` from `dim_task` into `fact_task`.
4. **Delay & Overdue Flags:** Created `Is_Overdue` (0/1), `Days_Overdue`, and `Completion_Delay_days`.
5. **Incremental Effort Calculation:** Duplicated `fact_task`, shifted snapshot dates to the following month-end, merged back on `Task_ID` to pull prior-month cumulative hours, and calculated `Monthly_Effort_Hours`.
6. **Date & Reporting Tables:** Built a standard `dim_date` table and a separate, disconnected `dim_reporting_Month` table for point-in-time DAX calculations.
7. **DAX & Visual Design:** Wrote snapshot-aware DAX measures (active projects, MoM deltas, risk classification, overdue rate) and designed the 3-page report layout.

---

## Dataset

The dataset is a **synthetic 2025 IT project portfolio** structured into two layers:

* **`master_data/`** — 4 lookup workbooks (`Project_Master.xlsx`, `Task_Master.xlsx`, `Milestone_Master.xlsx`, `Delay_Reason_Master.xlsx`).
* **`monthly_task_updates/`** — 12 month-end snapshot workbooks (`2025_01_Tasks.xlsx` through `2025_12_Tasks.xlsx`), totaling **10,807 snapshot rows**.

---

## Data Model

The semantic model uses a **star schema** with one-to-many relationships flowing from dimensions to facts (`fact_task` and `fact_milestone`), plus two utility tables:

* **Dimensions:** `dim_project`, `dim_task`, `dim_delay`, `dim_date`
* **Facts:** `fact_task` (grain: `Task_ID` + `Snapshot_Date`), `fact_milestone` (grain: `Milestone_ID`)
* **Utility Tables:** `dim_reporting_Month` (intentionally disconnected for DAX snapshot control) and `Metrics` (dedicated measure table)

![Data Model](images/04_data_model.png)

---

## Tools Used

* **Power BI Desktop** — Data modeling, interactive visuals, and report design
* **Power Query (M)** — Multi-file folder ingestion, data cleaning, self-merges, and incremental effort logic
* **DAX** — Snapshot-aware KPIs, MoM comparisons, risk tiering, and controlled filter context
* **Microsoft Excel** — Raw source data files (`.xlsx`)

---

## Repository Structure

```text
it-portfolio-delivery-risk-powerbi/
├── README.md
├── powerbi/
│   └── project_dashboard.pbix
├── data/
│   ├── master_data/
│   │   ├── Project_Master.xlsx
│   │   ├── Task_Master.xlsx
│   │   ├── Milestone_Master.xlsx
│   │   └── Delay_Reason_Master.xlsx
│   └── monthly_task_updates/
│       ├── 2025_01_Tasks.xlsx
│       └── ... (through 2025_12_Tasks.xlsx)
├── docs/
│   ├── data_dictionary.md
│   └── executive_summary.pdf
└── images/
    ├── 01_project_overview.png
    ├── 02_delay_analysis.png
    ├── 03_project_timeline.png
    └── 04_data_model.png
```

## Author

Aditi Shaktawat | [LinkedIn](https://www.linkedin.com/in/aditi-shaktawat/)

