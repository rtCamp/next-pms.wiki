# Project Timesheet

## Introduction

Project Timesheet is the manager's view of where time went across projects. Instead of one person's week, it aggregates every logged hour and rolls it up by week, then by project, then by the members who worked on it, and finally by task. It is available to the **Projects User**, **Projects Manager**, **PMS Leadership**, and **System Manager** roles; a Projects User sees only the projects they manage and their direct reports. Find it in the sidebar under **Timesheet › Projects** (the view switcher at the top of the page calls it **Project**).

Use it to see how much time each project consumed in a given week and who contributed it. To review one person's week instead, use the [Team Timesheet](Team-Timesheet); your own time lives on the [Personal Timesheet](Personal-Timesheet).

## What you can do

### Toolbar

The bar across the top holds the view switcher and the actions for logging time and leave.

![Project Timesheet searched for one project, with the toolbar and the project-week rollup](public/timesheet-project/timesheet-project-overview.png)

1. **Project** — the timesheet view switcher, after the **Timesheets** breadcrumb label (which does not navigate anywhere); switches between the **Personal**, **Team**, and **Project** timesheets.
2. **Add time-off** — opens the **Add time off** dialog to record leave for a chosen employee. It starts with a required **Employee** selector, so it books leave for a chosen person rather than only yourself. It appears only if you have permission to create leave applications.
3. **Add time** — opens the **Add time** dialog to log hours for a chosen employee against a project and task; it starts with a required **Employee** selector.
4. **Search project** — filters the table to projects whose name matches your text.
5. **Filter** — opens a condition builder to narrow the table. Its count is the number of active conditions plus any **Search project** text (here **1**, the project search). The page opens with no filter, and the **×** next to it clears every filter.
6. **Week / Project / Member / Task** — the fixed grouping hierarchy; time rolls up by week first, then by project, then by the member who logged it, then by the individual task.
7. **Mon–Sun / Total** — the day columns for the week and the weekly total.

### The rollup table

The rollup table below the toolbar groups logged time from the top down. Every row can be expanded or collapsed with the chevron at its left edge.

![A week expanded down to the Lumina — Checkout Redesign project, one member and that member's tasks](public/timesheet-project/timesheet-project-week.png)

1. **Last week** — a week group header (for example **This week**, **Last week**, or a dated range such as **Nov 23 - 29, 2026**) and the top level of the rollup. Each week carries its own dated day columns (here **Dec 7–Dec 13**) and a weekly total.
2. **Lumina — Checkout Redesign** — a project row inside the week, showing the project's total time for that week.
3. **Expand/collapse control** — the chevron that opens or closes a row to reveal the level beneath it.
4. **Freya Lindgren** — a member row under the project, shown when you expand the project: a person who logged time on that project, with that person's hours on the project that week.
5. **Client workshop** — a task row under the member, shown when you expand the member: the individual task the time was booked to, and the most detailed level of the rollup.

Also in this view:

- **Status badge** — next to each member's name, the approval state of that member's time on this project for the week, such as **Not submitted** or **Approved**.
- **Status icon** — the icon at the end of a member row, right of **Total**: a green check when approved, a check button when pending. Selecting it opens the review panel described on [Team Timesheet](Team-Timesheet#weekly-approval).
  - The panel is limited to that project's entries and shows the project's name under the member's; approving or rejecting there decides only this project's entries for the week.
  - The icon is not shown for a **Not submitted** member, or on your own member row, since you cannot approve your own time (see [Roles & permissions](#roles--permissions)).

| Element | Description |
| --- | --- |
| Day columns (**Mon–Sun**) | Hours logged on each day of the week; a dash (**-**) means nothing was logged that day. Each week group also labels these columns with its dates (for example **Dec 7–Dec 13**). A member's day cell is also an **Add time** target: selecting it opens the **Add time** dialog prefilled with that member, their project, and the chosen day. A project row's day cell opens the same dialog prefilled with that project and day. |
| **Total** | The total hours for that row, whether it is a week, a project, a member, or a task. |
| **Time-off** | Inside an expanded member row, that member's leave and public holidays for each day. A weekday public holiday counts as a full working day in the member's day totals and **Total**, but not in the project row, which counts logged time only; a holiday marked **Weekly Off** adds nothing. See [Personal Timesheet](Personal-Timesheet) for details. |

### Filter

The **Filter** builder narrows the table with one or more conditions. Select **Filter** in the toolbar to open it.

| Control | Description |
| --- | --- |
| **Where** | Introduces a filter condition. |
| **Field** | The field the condition applies to: **Project**, **Date**, or **Member**. |
| **Operator** | How the field is compared to the value. |
| **Value** | The value to match. |
| **Add filter** | Adds another condition to the list. |

## How to use

### Review where a week's time went

1. Select **Timesheet › Projects** in the sidebar, or select **Project** in the view switcher at the top of the page.
2. Read the table from the top. Weeks are listed newest first, with **This week** at the top, and each week lists the projects that had time logged against it.
3. Select the chevron on a project row to expand it and see the members who worked on that project during the week.
4. Select the chevron on a member row to expand it and see the individual tasks their time was booked to.
5. Read the **Total** column across each level to see exactly where the week's time went, from the whole project down to a single task.

### Narrow the table

1. To find a project by name, type in **Search project**.
2. To add conditions instead, select **Filter**.
3. Set the **Field**, **Operator**, and **Value** for the condition.
4. To add another condition, select **Add filter** and repeat the previous step.

### Log time for a listed employee

1. Expand a week and a project to show its member rows.
2. Select a day cell in a member's row. The **Add time** dialog opens, prefilled with that member, the project the row sits under, and the chosen day.
3. Complete the remaining fields, as described for the **Add time** dialog on [Team Timesheet](Team-Timesheet).
4. Select **Save and close**.

## Behaviour & states

- Weeks are listed newest first, each with its own dated day columns and a weekly total, so the current week is always at the top.
- The grouping hierarchy is fixed to **Week / Project / Member / Task** on this page; the levels cannot be reordered here.
- Rows expand and collapse independently. A project shows its member rows when expanded, and a member shows its task rows when expanded.
- Days with no logged time show a dash (**-**) rather than a zero.
- Project totals and the member and task subtotals beneath them are colour-coded so the aggregate and its parts are easy to tell apart at a glance.
- The current day is highlighted in the week header so today is easy to find.
- **Search project** and **Filter** only change which rows are shown; they do not change the logged time itself.

## Roles & permissions

- Project Timesheet is available to the **Projects User**, **Projects Manager**, **PMS Leadership**, and **System Manager** roles.
- It is primarily a review rollup: it aggregates time that people have already logged, grouped by project and week, so a manager can see where effort went across projects without opening each person's timesheet.
- The grid is also interactive, not read-only: selecting a day cell in a member's row opens the **Add time** dialog prefilled with that member, the project the row sits under, and the chosen day. A manager can log or correct time for a listed employee directly from the grid without leaving the page, within the same role limits as on [Team Timesheet](Team-Timesheet#roles--permissions): a **Projects Manager**, **PMS Leadership**, or **System Manager** for anyone, and not available to a **Projects User**, who has no **Add time** button here and every day cell is locked.
- The view switcher shows **Personal**, **Team**, and **Project** together for users who have access to the team and project views; a plain employee who only manages their own time works from the **Personal** timesheet instead.
- **Add time** and **Add time-off** here open the team dialogs, which each start with a required **Employee** selector, so they log time or leave for a chosen employee rather than acting on your own timesheet. **Add time-off** appears only if you have permission to create leave applications. The rest of the page reflects the logged time of the members you can see: everyone for a **Projects Manager**, **PMS Leadership** or **System Manager**, and your direct reports and the members of projects you manage for a **Projects User**. A **Projects User** has no **Add time** button here.
- The status icon that opens a member's review panel is shown only for members you may approve. A **Projects Manager**, **PMS Leadership** or **System Manager** can approve every member except themselves. A **Projects User** can approve only their direct reports and the members of projects they manage.
- For the full role matrix, see [Who can see what](Roles-and-Access#who-can-see-what).
