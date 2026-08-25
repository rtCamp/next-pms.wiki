### Table of Contents

- [Revenue, Cost & Profit Margin](#revenue-cost--profit-margin)
- [Allocation Heatmap](#allocation-heatmap)
- [KPI Cards](#kpi-cards)
- [Utilized Time & Forecast Breakdown](#utilized-time--forecast-breakdown)
- [Calendar Timeline](#calendar-timeline)
- [Assigned Projects Summary](#assigned-projects-summary)
- [Timesheets & Upcoming Time-offs](#timesheets--upcoming-time-offs)
- [Notifications](#notifications)

The Dashboard is the leadership view for financial KPIs, resource allocation, and team timesheet status.

### Revenue, Cost & Profit Margin

![Revenue, cost, and profit margin widgets](public/dashboard-revenue-cost-profit-margin.png)

API: `/api/method/next_pms.api.dashboard.get_leadership_kpis`

**Revenue:** Sum of `grand_total` from all submitted Sales Invoices in the selected period. Amounts are converted to USD. Current and previous period revenue are calculated in one query and compared for the trend.

**Cost:** Sum of `costing_amount` from Timesheet Detail entries in the selected period. `costing_amount` is logged time multiplied by the employee's cost rate. Amounts are converted to USD. Draft and submitted timesheets are both included.

**Profit Margin:** `((Revenue − Cost) ÷ Revenue) × 100`, calculated for the current and previous periods from the USD revenue and cost values, then compared for the trend.

### Allocation Heatmap

![Resource allocation heatmap](public/dashboard-allocation-heatmap.png)

API: `/api/method/next_pms.api.dashboard.get_allocation_heatmap`

For each job role and each week in the selected date range, the system calculates:

- **Total Available Hours:** Sum of employees' working hours on working days.
- **Total Booked Hours:** Sum of confirmed resource allocation hours for those employees.

Working days exclude holidays and, by default, weekends. Weekends are included only if **Allow Weekend Entries** is enabled in **Timesheet Settings**.

This powers the Resource Allocation Heatmap so you can see under-allocated and over-allocated job roles week by week.

### KPI Cards

![KPI cards](public/dashboard-kpi-cards-1.png)

![KPI cards continued](public/dashboard-kpi-cards-2.png)

**Active Projects**

- API: `/api/method/next_pms.api.dashboard.get_active_projects_count`
- Count of currently active projects. Optionally filter by client or project.

**At Risk Projects**

- API: `/api/method/next_pms.api.dashboard.get_at_risk_projects_count`
- Count of active projects with RAG status Red or Amber. Optionally filter by client or project.

**Members Without Allocation**

- API: `/api/method/next_pms.api.dashboard.get_members_without_allocation`
- Active employees who are under-allocated on at least one working day in the look-back period (default: 7 days).
- An employee is flagged when confirmed allocation hours for a day are less than their expected daily working hours.
- Weekends are excluded unless **Allow Weekend Entries** is enabled in **Timesheet Settings**.
- Public holidays are **not** excluded.
- The response includes a total count and a per-employee breakdown of affected dates and missing hours.

**Non-Billable Hours**

- API: `/api/method/next_pms.api.dashboard.get_non_billable_hours`
- Total non-billable hours logged in Timesheet Detail entries in the look-back period (default: 30 days).
- Only entries with `is_billable = 0` are included.
- Optionally filter by client or project.

**Timesheets to Review**

- API: `/api/method/next_pms.api.dashboard.get_timesheets_to_review`
- Timesheets pending approval from the current user's direct reports.
- Only timesheets submitted in the look-back period (default: 7 days) with Approval Pending status.

**Outstanding Timesheets**

- API: `/api/method/next_pms.api.dashboard.get_outstanding_timesheets`
- Direct reports missing timesheets for one or more past working days in the look-back period (default: 7 days, ending yesterday; today is excluded).
- Full-day approved leave, open leave, and public holidays are excluded.
- Employees on half-day leave still need a timesheet for the remaining working hours.
- Weekends are included only if **Allow Weekend Entries** is enabled in **Timesheet Settings**.
- The response includes a total count and a per-employee breakdown of missing dates.

### Utilized Time & Forecast Breakdown

![Utilised time and forecast breakdown](public/dashboard-utilised-time-forecast.png)

**Utilised Time**

- API: `/api/method/next_pms.api.dashboard.get_time_utilisation`
- Total billable and non-billable hours logged across all timesheets in the selected period.
- Optionally filter by employee designation.
- All timesheets except Rejected are included.

**Forecast Breakdown**

- API: `/api/method/next_pms.api.dashboard.get_forecast_breakdown`
- Forward-looking breakdown of planned capacity from today for a given number of future days.
- For each job role:
  - Confirmed allocated hours
  - Tentative allocation hours
  - Unallocated (available) hours
- Weekends and employee holidays are excluded.
- Employees without a designation are not included.

### Calendar Timeline

![Calendar timeline](public/dashboard-calendar-timeline.png)

API: `/api/method/next_pms.api.dashboard.get_calendar_timeline_items`

Returns tasks and milestones for projects in the Calendar Timeline view, so you can track upcoming activities, deadlines, and progress on a calendar.

### Assigned Projects Summary

![Assigned projects summary](public/dashboard-assigned-projects.png)

API: `/api/method/next_pms.api.dashboard.get_my_projects_summary`

Summary of open projects where the current user is the Project Manager, including billable and non-billable hours logged against each project in the look-back period (default: last 7 days). Draft and submitted timesheets are included.

### Timesheets & Upcoming Time-offs

![Team timesheets and upcoming time-offs](public/dashboard-timesheets-time-offs.png)

**Timesheet Summary**

- API: `/api/method/next_pms.api.dashboard.get_team_timesheets`
- Timesheet summary for each active direct report in the look-back period (default: 7 days).
- For each team member:
  - Billable hours
  - Non-billable hours
  - Expected hours
  - Delta (expected minus logged hours)
  - Weekly approval status
- Expected hours are daily working hours multiplied by working days in the period.
- Weekends are excluded unless **Allow Weekend Entries** is enabled in **Timesheet Settings**.
- Public holidays are excluded using each employee's holiday list.
- Approved leave is **not** excluded, so someone on approved leave with no logged hours still shows a gap in Delta.

**Employees on Leave**

- API: `/api/method/next_pms.api.dashboard.get_employees_on_leave`
- Direct reports currently on approved leave, or with approved leave scheduled in the future.
- Only approved leave applications are included.

### Notifications

![Notifications](public/dashboard-notifications-1.png)

![Notifications list](public/dashboard-notifications-2.png)

URL: `/desk/nextpms-notifications`

Notifications for key project and timesheet events:

1. Timesheets to review
2. Risk status updates
3. Client feedback
4. Project RAG status updates
