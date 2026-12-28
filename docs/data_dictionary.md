# Data Dictionary & Business Rules

This document outlines the semantic model, table grains, key columns, and KPI definitions for the **Enterprise IT Services PMO Portfolio** Power BI report.

---

## 1. Model Overview & Table Grains

The model follows a **star schema** with one-to-many relationships flowing from dimension tables to fact tables, plus a disconnected reporting-month table to control point-in-time snapshot filtering in DAX.

| Table Name | Type | Grain (1 Row Per...) | Row Count | Description |
| :--- | :--- | :--- | :--- | :--- |
| `fact_task` | Fact (Snapshot) | `Task_ID` + `Snapshot_Date` | 10,807 | Monthly task status and effort snapshots combined from 12 Excel files (`2025_01` to `2025_12`). |
| `fact_milestone` | Fact | `Milestone_ID` | 150 | Key project checkpoints with planned vs. actual completion dates and criticality flags. |
| `dim_project` | Dimension | `Project_ID` | 30 | Master project metadata, ownership, department, and baseline schedule dates. |
| `dim_task` | Dimension | `Task_ID` | 1,500 | Static task attributes, priority, category, and original effort estimates. |
| `dim_delay` | Dimension | `Delay_Reason_ID` | 8 | Lookup table classifying delay root causes and responsible groups. |
| `dim_date` | Dimension | `Date` | 365 | Daily calendar table for 2025 used for time-series axis plotting. |
| `dim_reporting_Month` | Utility (Disconnected) | `Reporting_date` | 12 | Month-end reporting dates intentionally disconnected from the model to drive point-in-time DAX measures without breaking trend visuals. |
| `Metrics` | Measure Table | N/A | — | Dedicated container for all DAX measures. |

---

## 2. Table & Column Definitions

### `fact_task` (Snapshot Fact Table)

* **Primary / Composite Key:** `Task_ID` + `Snapshot_Date`
* **Foreign Keys:** `Task_ID` $\rightarrow$ `dim_task[Task_ID]`, `Delay_Reason_ID` $\rightarrow$ `dim_delay[Delay_Reason_ID]`, `Snapshot_Date` $\rightarrow$ `dim_date[Date]`

| Column | Data Type | Source / Transformation | Description |
| :--- | :--- | :--- | :--- |
| `Planned_End_Date` | Date | Merged from `dim_task` | Original target completion date for the task. |
| `Actual_Completion_Date` | Date | Raw snapshot (cleaned to Date) | Actual date the task was completed (blank if incomplete as of snapshot). |
| `Is_Overdue` | Whole Number (0/1) | Calculated in Power Query | `1` if task is incomplete as of `Snapshot_Date` and `Planned_End_Date < Snapshot_Date`; otherwise `0`. |
| `Days_Overdue` | Whole Number | Calculated in Power Query | Number of days past `Planned_End_Date` as of `Snapshot_Date` for overdue tasks. |
| `Completion_Delay_days` | Whole Number | Calculated in Power Query | Schedule variance in days between `Actual_Completion_Date` and `Planned_End_Date`. |
| `Estimated_Effort_Hours` | Decimal | Merged from `dim_task` | Original planned effort hours for the task. |
| `Actual_Effort_Hours_To_Date` | Decimal | Raw snapshot | **Cumulative** running total of hours logged on the task up to `Snapshot_Date`. Never summed across months. |
| `Monthly_Effort_Hours` | Decimal | Power Query self-merge | Incremental hours logged *during that specific month* (`Current Cumulative - Prior Month Cumulative`). |
| `Effort_Variance_Hours` | Decimal | Calculated in Power Query | `Actual_Effort_Hours_To_Date - Estimated_Effort_Hours`. Positive values indicate overruns. |

### `fact_milestone` (Milestone Fact Table)

* **Primary Key:** `Milestone_ID`
* **Foreign Key:** `Project_ID` $\rightarrow$ `dim_project[Project_ID]`

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Milestone_ID` | Text | Unique identifier for each milestone. |
| `Milestone_Name` | Text | Descriptive name of the delivery checkpoint. |
| `Milestone_Type` | Text | Category of milestone (e.g., Kickoff, Go-Live, UAT). |
| `Planned_Date` | Date | Baseline target date for milestone completion. |
| `Actual_Completion_Date` | Date | Actual date achieved (blank if still open). |
| `Is_Critical` | Boolean / Flag | Indicates whether the milestone is a critical executive deadline. |

### `dim_project` (Project Dimension)

* **Primary Key:** `Project_ID`

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Project_ID` | Text | Unique project identifier (e.g., `PRJ-001`). |
| `Project_Name` | Text | Full engagement name (Client + Initiative). |
| `Client_Name` | Text | Client organization name. |
| `Department` | Text | Delivery unit (`Enterprise Apps`, `Infrastructure`, `Cloud Engineering`, `Data & Analytics`, `Digital Solutions`). |
| `Project_Manager` | Text | Assigned project lead. |
| `Project_Type` | Text | Engagement category (e.g., `Cloud Migration`, `ERP Implementation`, `Application Modernization`). |
| `Project_Start_Date` | Date | Official project kickoff date. |
| `Planned_End_Date` | Date | Baseline target completion date. |
| `Actual_End_Date` | Date | Actual closure date (blank if project is still active). |

### `dim_task` (Task Dimension)

* **Primary Key:** `Task_ID`
* **Foreign Key:** `Project_ID` $\rightarrow$ `dim_project[Project_ID]`

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Task_ID` | Text | Unique task identifier. |
| `Task_Name` | Text | Name of the individual work item. |
| `Task_Category` | Text | Granular task type. |
| `Activity Group` | Text | Grouped delivery phase (`Design & Build`, `Integration & Deployment`, `Planning & Documentation`, `Testing & Validation`). |
| `Assigned_To` | Text | Team member assigned to the task. |
| `Priority` | Text | Task urgency tier (`Critical`, `High`, `Medium`, `Low`). |
| `Task_Created_Date` | Date | Date the task was logged. |
| `Planned_Start_Date` | Date | Scheduled start date. |
| `Planned_End_Date` | Date | Scheduled completion date. |
| `Estimated_Effort_Hours` | Decimal | Baseline effort estimate in hours. |

### `dim_delay` (Delay Reason Dimension)

* **Primary Key:** `Delay_Reason_ID`

| Column | Data Type | Description |
| :--- | :--- | :--- |
| `Delay_Reason_ID` | Text | Unique delay reason code. |
| `Delay_Category` | Text | Standardized root cause (e.g., `Environment / Infrastructure`, `Requirement Clarification`, `Dependency Blockage`, `Scope Change`). |
| `Delay_Description` | Text | Detailed explanation of the delay category. |
| `Responsible_Group` | Text | Internal or external party associated with the delay. |

---

## 3. Core KPI Business Rules

| Metric | Definition / Business Rule |
| :--- | :--- |
| **Active Projects** | Count of projects where `Project_Start_Date <= SelectedReportingDate` AND (`Actual_End_Date` is blank OR `Actual_End_Date > SelectedReportingDate`). |
| **Overdue Tasks** | Count of tasks in `fact_task` at `SelectedReportingDate` where `Is_Overdue = 1` (incomplete past `Planned_End_Date`). |
| **Blocked Tasks** | Count of tasks in `fact_task` at `SelectedReportingDate` where recorded status equals `"Blocked"`. |
| **Overdue Task Rate** | $\frac{\text{Overdue Tasks}}{\text{Total Incomplete Tasks}}$ at `SelectedReportingDate` (e.g., $\frac{44}{93} = 47.31\%$ in Dec 2025). |
| **Active Projects by Risk** | Risk tier assigned to active projects based on overdue task rate and schedule slippage (`High`, `Medium`, `Low`). |
| **Projects Above Estimate** | Count of projects where cumulative `Actual_Effort_Hours_To_Date > Estimated_Effort_Hours` (`27` of `30` projects). |
| **Critical Milestones Overdue** | Count of milestones in `fact_milestone` where `Is_Critical = True`, `Planned_Date < SelectedReportingDate`, and `Actual_Completion_Date` is blank or after `SelectedReportingDate`. |