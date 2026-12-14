# Personal Timesheet

## Introduction

Personal Timesheet is where you record your own working hours, week by week, and send each week to your manager for approval. Every signed-in employee has it, and it is the page Next PMS opens to when you sign in. Find it in the sidebar under **Timesheet › Personal**; a plain employee sees a single **Timesheet** link instead, which opens straight to this page.

From here you log time against projects and tasks, add time-off, and track which weeks are still pending, partially approved, or approved. If you hold the Projects User, Projects Manager, PMS Leadership, or System Manager role, you can also switch to the [Team Timesheet](Team-Timesheet) and [Project Timesheet](Project-Timesheet) from this page.

## What you can do

### Toolbar

The bar across the top of the page holds the view switcher and every action that applies to your whole timesheet.

![Personal Timesheet with the toolbar and the weeks grid, each week expanded to its Projects / Tasks row](public/timesheet-personal/timesheet-personal-overview.png)

1. **Personal** — the timesheet view switcher, shown after the **Timesheets** breadcrumb. A Projects User, Projects Manager, PMS Leadership, or System Manager uses it to switch between the **Personal**, **Team**, and **Project** timesheets; anyone else only ever sees their own.
2. **Add time-off** — opens the **Add time off** leave dialog to record time off for one or more days.
3. **Add time** — opens the **Add time** dialog to log hours against a project and task.
4. **Search tasks** — filters the grid to tasks whose name matches your text.
5. **Approval status** — filters the weeks list by approval status. You can select several statuses at once; every status except **Processing timesheet** and **None** is offered.
6. **Filter** — opens additional filters for the list.
7. **Week / Project / Task** — the static column headers above the grid, naming the grid's three levels (week, then projects, then tasks). Each **Week** expands to the **Projects** you logged against, and each project to its **Tasks**; the headers label the columns and are not a control.

### The weeks grid

The weeks grid below the toolbar lists your weeks, newest first. Each week is a row you can expand to see the time logged in it, with day columns **Mon–Sun** and a **Total**.

| Element | Description |
| --- | --- |
| Week row | One row per week (for example **This week**, **Last week**, or a dated range like **Nov 23 - 29, 2026**), showing a status badge and the week's total hours. Its submit control sits at the end of the row. |
| Status badge | The week's approval state, such as **Not submitted** or **Partially approved**. |
| Day columns (**Mon–Sun**) | Hours logged on each day; a dash (**-**) means nothing was logged. |
| **Total** | The total hours for the week. |
| **Projects / Tasks** row | The week's total row: the first row inside an expanded week. Its day cells add up everything logged on that day across all projects and tasks, plus that day's time-off and holiday hours, and its **Total** is the week's total. It carries the star control (see below). It is hidden while **Search tasks** or a task filter is active. |
| Project and task rows | Inside an expanded week, below the **Projects / Tasks** row: one row per project you logged time against, each expanding to the rows of its tasks. |
| **Time-off** | Inside an expanded week, a row showing approved leave and public holidays for each day; it appears only in weeks that have either. Hovering a holiday's cell shows the holiday's name. |
| **Import liked tasks to this week** | The star control on the **Projects / Tasks** row (this label is its tooltip). It pulls the tasks you have starred into the current week so you can log against them quickly. It then toggles to **Clear imported tasks**, which removes them again. |
| Aggregate day cells | Selecting a day cell on the **Projects / Tasks** row or a project row opens the **Add time** dialog, pre-filled with that date (and project). |
| Task day cells | Selecting a day cell on a **task** row opens an inline popover where you view, edit, add, or remove the time entries logged to that task on that day (see [Log time on a task](#log-time-on-a-task)). |
| Task name | Selecting a task's name opens a dialog with that task's log; hovering it shows a quick preview card. The star on each task row stars or unstars the task. |
| Submit control | The icon at the end of each week row submits or resubmits that week for approval. It shows a send arrow when the week is not submitted, an hourglass while approval is pending, and a spinner while the timesheet is processing. It shows a check once the week is approved (or partially approved), and a cross when it is rejected (or partially rejected). Hovering it shows a tooltip: **Submit for approval** for a week not yet submitted, **Resubmit for approval** for a rejected, partially approved or partially rejected week, and otherwise the week's status. |

### Log time on a task

Select a day cell on a task row to open this inline popover. It is the quickest way to work with the time already on that task and day, and to edit or remove it without leaving the grid.

![The inline time-entry popover open on the Monday cell of the Documentation task, with the entry, its edit pencil and Add time highlighted](public/timesheet-personal/timesheet-personal-inline.png)

1. **Entry** — each entry on this task and day: its duration (**02:00**), approval-status icon and comment, plus an amber dot if non-billable. A rejected entry also shows its rejection reason, in a red-outlined box headed **Rejection reason**, so it stands out from the entry's comment.
2. **Edit (pencil)** — shown on hover; lets you change **Edit time**, **Edit date** and the comment. Approved, rejected and locked-day entries have no pencil (see [Behaviour & states](#behaviour--states)). Editing offers two actions.
   - **Save entry** — keeps the change.
   - **Delete entry** — shown alongside the fields while editing; removes the entry straight away, with no confirmation step.
3. **Add time** — adds another entry to the same task and day without closing the popover.

### Add time

The **Add time** dialog logs a single time entry against a task. Select **Add time** in the toolbar, or a day cell on a week's **Projects / Tasks** row or a project row, to open it.

![The Add time dialog with its fields and both save buttons highlighted](public/timesheet-personal/timesheet-personal-addtime.png)

1. **Project** — the project to log time against (required).
2. **Task** — the task within that project (required).
3. **Date** — the day the time is logged to (required).
4. **Duration** — how long you worked (required). Type an HH:MM value into the field (here **00:00**); the field also works as a slider, so you can drag across it instead. The readout above it shows the hours still expected that day, here **8h left**, and turns red with an **over** value (such as **1h over**) once you exceed them.
5. **Add calendar events** — imports events from a connected calendar. It stays switched off, with an **Enable** link, until calendar setup is enabled.
6. **Comment** — a short note describing the work (required).
7. **Save and add another** — saves this entry and keeps the dialog open for the next one.
8. **Save and close** — saves this entry and returns to the grid.

### Add time-off

The **Add time off** dialog records leave, which then appears in the **Time-off** row of the grid. Select **Add time-off** in the toolbar to open it.

![The Add time off dialog for two days with First Half selected and the Half Day Date field visible](public/timesheet-personal/timesheet-personal-halfday.png)

1. **From** — the first day of the leave (required).
2. **To** — the last day of the leave (required).
3. **Leave duration** — whether the leave is a **Full Day**, **First Half**, or **Second Half** (required); here **First Half** is selected.
4. **Half Day Date** — the specific day the half-day applies to. It appears, and is required, only when **First Half** or **Second Half** is selected and the **From** and **To** dates differ.
5. **Leave type** — the category of leave (required).
6. **Reason** — why you are taking the leave (required).

Also in this view:

- **Add time-off** — records the leave and closes the dialog.

### Submit for approval

The **Submit for approval** dialog sends one week to an approver. Select the submit control at the end of a week row to open it. Its header shows the week (here **Week of Nov 23 - Nov 29**) and the total hours being submitted (here **00:00**, since that week holds only leave).

![The Submit for approval dialog for the week of Nov 23 - Nov 29, with Note, Send to, Submit and Close highlighted](public/timesheet-personal/timesheet-personal-submit.png)

1. **Note** — an optional message for the approver.
2. **Send to** — the approver who receives the week for sign-off (required). It starts on your reporting manager (here **Tomas Weber**), but reads **Select approver** when that person isn't in the list.
   - The list shows your reporting manager and the managers of the projects you logged time on that week: the Project Manager, Engineering Manager and Account Manager, each holding Projects User or System Manager.
   - An approver outside that list is refused, and the dialog shows **Selected approver is not authorized to approve timesheets.** Choosing yourself is refused with **You cannot select yourself as the approver.**
3. **Submit** — sends the selected week for approval.
4. **Close (×)** — dismisses the dialog without submitting the week.

## How to use

### Find a week

1. Sign in to Next PMS. The Personal Timesheet opens automatically, with the current week at the top of the list.
2. Find the week you want to fill. Weeks are newest first, so **This week** is at the top.
3. To narrow the list, use **Approval status** or **Filter**.
4. Expand the week to see its projects, and a project to see its tasks. The **Week / Project / Task** headers above the grid name these three levels.

### Log time with the Add time dialog

1. Select **Add time** in the toolbar, or select a day cell on the week's **Projects / Tasks** row or a project row. The **Add time** dialog opens.
2. Select a **Project** and a **Task**.
3. Set the **Date** and **Duration**.
4. Type a **Comment**.
5. Select **Save and add another** to log more entries, or **Save and close** to return to the grid.

See [Add time](#add-time) for every field in the dialog.

### Log or edit time inline

1. Select a day cell on a **task** row. The inline popover opens, where you can view, log, or edit the time on that task and day.
2. To log more time on the same task and day, select **Add time** in the popover.
3. To change an entry, select its **Edit (pencil)** and change **Edit time**, **Edit date** or the comment.
4. Select **Save entry**. To remove the entry instead, select **Delete entry**; it is removed immediately.

See [Log time on a task](#log-time-on-a-task) for what each entry shows.

### Record time-off

The **Add time-off** button is available if you can create leave.

1. Select **Add time-off** in the toolbar.
2. Set the **From** and **To** dates.
3. Select the **Leave duration** and the **Leave type**.
4. If you selected **First Half** or **Second Half** across more than one day, also select the **Half Day Date**.
5. Enter a **Reason**.
6. Select **Add time-off**.

### Submit a week for approval

1. When a week is complete, select its submit control at the end of the week row.
2. Optionally, add a **Note** for the approver.
3. Select an approver in **Send to**.
4. Select **Submit**.

## Behaviour & states

- The weeks list loads newest first, and each week carries a status badge so you can see at a glance what still needs attention.
- A week's status badge shows one of: **Not submitted**, **Approval pending**, **Approved**, **Rejected**, **Partially approved**, **Partially rejected**, or **Processing timesheet**.
  - **None** means the week has no approval status at all. Such a week shows no badge and no submit control, and **None** cannot be chosen in the **Approval status** filter.
- A **Not submitted** week is editable, but not every cell. The send icon submits the week.
  - A day whose logged entries are all approved is locked, even inside a week that is not yet approved.
  - Any date before your backdating cut-off (the earliest date you may still log time for) is locked, regardless of the week's status, except a day that was rejected within the **Rejected timesheet edit/approval window (working days)** (see [System Timesheets](Settings#system-timesheets)). An administrator sets the cut-off in [Settings](Settings#system-timesheets):
    - **Allow Backdated Entries** off — every date before today is locked.
    - **Allow Backdated Entries** on — you can go back the number of working days set in **Allow backdated time entry for days limit - Employee**.
    - Roles listed in **Backdated Entry Limit - Exempted Roles** have no cut-off.
    - A day that was rejected opens again for the number of working days set in **Rejected timesheet edit/approval window (working days)**, even when it is before your cut-off. The whole day opens, but its rejected entries stay read-only, so you add new entries to correct it. Other old days stay locked.
- A **Rejected**, **Partially approved**, or **Partially rejected** week can still be changed and sent again; for these the submit control's tooltip reads **Resubmit for approval** rather than **Submit for approval**. The control can only be selected when the week can be submitted or resubmitted.
- Approved weeks are locked. Their entries are read-only, and time cannot be added or edited from this page.
- The current day is highlighted in the grid header so you can find today quickly.
- A week with no entries shows a total of **00:00** and no task rows until you add time.
- A weekday public holiday counts as a full working day: your daily working hours go into the **Time-off** row, that day's total, and the week's **Total**, and the week's expected hours stay at your full configured weekly hours.
  - A holiday marked **Weekly Off** in your Holiday List (such as a weekend) adds nothing; its cell is greyed, with the holiday's name as a tooltip.
  - Leave that falls on a holiday is not counted twice.
- An empty day cell shows a dash (**-**); this means no time was logged that day, and it applies to any day, not only weekends.
- The **Add calendar events** option in **Add time** stays disabled, with an **Enable** link, until calendar import is set up for the site.

## Roles & permissions

- Personal Timesheet is open to every authenticated employee; no special role is needed to see or use it.
- The **Add time-off** button appears only if you have permission to create a **Leave Application**; without that permission the button is hidden, though you can still log and submit your own time.
- A plain employee sees a single **Timesheet** entry in the sidebar that opens straight to their own timesheet. They do not see the Team or Projects timesheets.
- A Projects User, Projects Manager, PMS Leadership, or System Manager sees the section labelled **Personal** alongside **Team** and **Projects**, and can switch between them with the view switcher in the toolbar.
- On this page you only ever see and edit your own time. Other people's timesheets live under the **Team** and **Projects** views.
- Submitting a week routes it to the approver you select in **Send to** (which starts on your reporting manager), who then reviews and signs it off. Anyone other than your reporting manager must be a manager of a project you logged time on that week and hold **Projects User** or **System Manager**, or the submit is refused; see [Submit for approval](#submit-for-approval).
- For the full role matrix, see [Who can see what](Roles-and-Access#who-can-see-what).
