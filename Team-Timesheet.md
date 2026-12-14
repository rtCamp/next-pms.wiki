# Team Timesheet

## Introduction

Team Timesheet is where you review your team's weekly timesheets (it opens filtered to the people who report to you), and sign each week off or send it back. It is available to the **Projects User**, **Projects Manager**, **PMS Leadership**, and **System Manager** roles; a Projects User sees only their direct reports and the members of projects they manage. Find it in the sidebar under **Timesheet › Team**, alongside **Personal** and **Projects**.

From here you approve or reject submitted weeks, see the exact entries behind a week's total, and log time or leave on a team member's behalf (within your role's limits; see [Roles & permissions](#roles--permissions)). Team members keep editing their own time on their [Personal Timesheet](Personal-Timesheet); for time rolled up by project instead of by person, use the [Project Timesheet](Project-Timesheet).

## What you can do

### Toolbar

The bar across the top of the page holds the view switcher, the actions that apply to a team member, and the controls that narrow the members list.

![Team Timesheet with the toolbar and members grid, filtered to approved and approval-pending weeks](public/timesheet-team/timesheet-team-overview.png)

1. **Add time-off** — opens the **Add time off** dialog to record leave for a team member. It appears only if you have permission to create leave applications.
2. **Add time** — opens the **Add time** dialog to log hours for a team member against a project and task.
3. **Search members** — filters the list to members whose name matches your text.
4. **Reports to** — scopes the list to the people who report to a chosen manager. Opening the page from the sidebar, global search or the view switcher pre-sets it to you, so the list starts with your direct reports. Select **All** to clear it.
   - Here it reads the placeholder **Reports to** because no manager is chosen. A chosen manager's name replaces it; if the chosen manager isn't among its choices, it still reads the placeholder and the **Filter** count shows it is set.
   - Its other choices are the active employees that at least one other active employee reports to.
5. **Approval status** — filters the list by approval state. It is a multi-select, so you can select several states at once; **Clear All** / **Select All** reset the choice.
6. **Filter** — opens a condition builder for additional list filters. Its count (here **1**) also includes **Search members**, **Reports to** and **Approval status** when they are set, and the **×** next to it clears everything. Its fields are **Project**, **Task**, **Date**, **Member**, **Member Status** (Active / Inactive / Suspended / Left), and **Business Unit**.
7. **Week / Member / Project / Task** — the members grid header, with the day columns **Mon–Sun** and the week **Total**. Its label sits over the first column, which shows the member (and, when a row is expanded, the projects and tasks behind their time).

Also in this view:

- **Team** — the timesheet view switcher, shown after the **Timesheets** breadcrumb; use it to switch between the **Personal**, **Team**, and **Project** timesheets.

### The members grid

The members grid below the toolbar lists members one row each, grouped by week. Each row shows who the member is, the state of their week, the hours logged per day, and the week's total. A week group can carry a note such as **1 pending approval** to show how many of its members are still waiting on you.

| Element | Description |
| --- | --- |
| Week group | A dated range such as **Nov 23 - 29, 2026**, or **This week**, gathering the members whose week falls in that range. |
| Member row | One row per member, with their avatar, name, and a status badge; expand it with the arrow to see the entries inside the week. |
| Status badge | The member's approval state for that week, such as **Not submitted**, **Approval pending**, or **Approved**. |
| Day columns (**Mon–Sun**) | Hours logged on each day; a dash (**-**) means nothing was logged. Each day cell is also an **Add time** target for **Projects Manager**, **PMS Leadership** and **System Manager**: selecting one opens the **Add time** dialog prefilled with that member (and, on an expanded project row, that project). For a **Projects User** every day cell is locked, including their own row. The cell is locked when the member's week is **Approved**, or when the day is before the backdating cut-off, unless the day was rejected within the **Rejected timesheet edit/approval window (working days)** set in [System Timesheets](Settings#system-timesheets), when you can still correct and approve it. When someone with **Projects User** or above, or **HR User** or **HR Manager**, works on someone else's week, the manager limit (**Allow backdated time entry for days limit - Manager**) applies instead of the employee one; see [System Timesheets](Settings#system-timesheets). |
| **Total** | The total hours for the member's week. |
| Status icon | The icon at the end of a member row, right of **Total**. Selecting it opens the [Weekly approval](#weekly-approval) panel for that member's week. It is a check button while the week is **Approval pending**, a green check once it is **Approved** or **Partially approved**, a cross when it is **Rejected** or **Partially rejected**, and a spinner while it is **Processing timesheet**; hovering it shows the status. It is not shown for a **Not submitted** week. |
| **Time-off** | Inside an expanded member row, the member's leave and public holidays for each day. A weekday public holiday counts as a full working day in the day's total and the member's **Total**; a holiday marked **Weekly Off** adds nothing. See [Personal Timesheet](Personal-Timesheet) for details. |

### Weekly approval

Select the status icon at the end of a member's week row in the members grid to slide in this review panel. Its header shows the member, the week range, and the total being reviewed, and each day can be included in or left out of your decision.

![The weekly approval panel for Freya Lindgren's week, with a day row, an entry row, and the Reject and Approve buttons highlighted](public/timesheet-team/timesheet-team-approve.png)

1. **Day row** — one row per logged day, such as **Tue, Dec 8**, showing its total and a checkbox to include or exclude the day from your decision. A day on leave also shows its leave label next to the date.
2. **Entry row** — a single time entry inside a day, showing the task with its approval-status icon, its project, the duration, and the member's comment. It can also carry the following.
   - **Edit time entry** — the pencil shown on hover, except on approved or rejected entries or a read-only week; edits the entry in place (next screenshot).
   - **Rejection reason** — a note shown on a rejected entry.
   - **Amber dot** — a small dot marking a non-billable entry.
3. **Reject** — sends the week back to the member; it opens a dialog that asks for a reason first.
4. **Approve** — signs the ticked days off as approved. The week reads **Approved** once every working day in it is approved; until then it reads **Partially approved**, or **Partially rejected** if any day was rejected.

Not shown in the screenshot:

- **Read-only panel** — a day whose entries have all been decided (approved, rejected, or still processing) has a disabled checkbox, and its entries cannot be edited. When every day is decided, as in a fully **Approved** or **Rejected** week, the whole panel is read-only: the day checkboxes, the entry edits, and the **Approve** and **Reject** actions are all disabled.
  - While the week is **Processing timesheet**, a new decision is refused until processing finishes.
- **Weekly Rejection Reason** — a banner at the top of the panel listing the reasons given, shown only while the week's overall status is **Rejected**. It is cleared as soon as the week's status changes.

Hover an entry row and select **Edit time entry** to switch that entry to edit mode.

![The weekly approval panel with one entry row in edit mode, showing the Duration control, the comment editor, and the save and cancel controls](public/timesheet-team-approve-edit/timesheet-team-approve-edit-main.png)

1. **Duration** — the entry's duration in edit mode; drag the slider or type an **HH:MM** value into the field at its right end.
2. **Comment** — the entry's comment, edited in place in the text box.
3. **✓ / ✕** — **✓** saves the edited entry and **✕** cancels the edit and restores the original values.

### Reason for timesheet rejection

Select **Reject** in the review panel to open this dialog. Its header repeats the member, the week range, and the total, and the week is not sent back until you give a reason.

![The Reason for timesheet rejection dialog for Freya Lindgren's week, with the Reason field and Reject timesheet highlighted](public/timesheet-team/timesheet-team-reject.png)

1. **Reason** — why the week is being sent back (required); you type it into the **Enter reason for rejection** field.
2. **Reject timesheet** — sends the week back to the member with your reason attached.

### Add time

The **Add time** dialog on this page logs a single entry for a team member, so it starts with an **Employee** selector before the usual entry fields. Select **Add time** in the toolbar, or a day cell in the members grid, to open it.

![The Add time dialog for a team member with its fields and both save buttons highlighted](public/timesheet-team/timesheet-team-addemptime.png)

1. **Employee** — the team member the time is logged for (required).
2. **Project** — the project to log time against (required).
3. **Task** — the task within that project (required).
4. **Date** — the day the time is logged to (required).
5. **Duration** — how long the member worked (required). Type an HH:MM value into the field (here **04:00**); the field also works as a slider, so you can drag across it instead. The readout above it shows the hours still expected that day, here **8h left**, and turns red with an **over** value (such as **1h over**) once they are exceeded.
6. **Comment** — a short note describing the work (required).
7. **Save and add another** — saves this entry and keeps the dialog open for the next one.
8. **Save and close** — saves this entry and returns to the grid.

### Add time-off

The **Add time off** dialog records leave for a team member, so like **Add time** it starts with an **Employee** selector. Select **Add time-off** in the toolbar to open it; the button only appears if you have permission to create leave applications.

![The Add time off dialog for a team member, for two days with First Half selected, with its fields highlighted](public/timesheet-team-addleave/timesheet-team-addleave-main.png)

1. **Employee** — the team member the leave is recorded for (required).
2. **From** — the first day of the leave (required).
3. **To** — the last day of the leave (required).
4. **Leave duration** — whether the leave is a full day or a half day: **Full Day**, **First Half**, or **Second Half** (required).
5. **Half Day Date** — which day is taken as the half day; shown and required only for a half-day leave that spans more than one day.
6. **Leave type** — the kind of leave to book, chosen from the types allocated to the selected employee (required).
7. **Reason** — a short note explaining the leave (required).

Also in this view:

- **Add time-off** — creates the leave application and closes the dialog.

## How to use

### Find the weeks to review

1. Select **Timesheet › Team** in the sidebar, or select **Team** in the view switcher in the toolbar. The list starts scoped to your direct reports; to see everyone you can review, select **All** in **Reports to**.
2. Set **Approval status** to **Approval pending** to see only the weeks that are waiting on you. Each pending week group shows how many approvals it holds.
3. To narrow the list to the week you want, type a name in **Search members**, scope it with **Reports to**, select other states in **Approval status**, or open **Filter** for more options.

### Approve a week

1. Select the status icon at the end of the member's week row (a check button while the week is **Approval pending**). The review panel slides in.
2. Read the entries behind each day.
3. Untick any day you want to leave out of your decision.
4. Select **Approve** to sign off the ticked days.

The member's status badge updates in the grid and the week moves out of the pending list.

### Reject a week

1. Select the status icon at the end of the member's week row to open the review panel.
2. Leave ticked only the days you want to send back.
3. Select **Reject**.
4. Type a reason in the **Enter reason for rejection** field.
5. Select **Reject timesheet**.

To approve some days and reject others, see [Behaviour & states](#behaviour--states).

### Log time for a team member

1. Select **Add time** in the toolbar.
2. Select the **Employee**, **Project**, and **Task**.
3. Set the **Date** and **Duration**.
4. Type a **Comment**.
5. Select **Save and close**.

### Record leave for a team member

1. Select **Add time-off** in the toolbar.
2. Select the **Employee**.
3. Set the **From** and **To** dates.
4. Select the **Leave duration**. For a half-day leave that spans more than one day, also select the **Half Day Date**.
5. Select the **Leave type**.
6. Type a **Reason**.
7. Select **Add time-off**.

## Behaviour & states

- Members are grouped by week, and each week group can show a count such as **1 pending approval** so you can see how much is left to review.
- Status badges tell you where each week stands: **Not submitted**, **Approval pending**, **Approved**, **Processing timesheet**, **Rejected**, **Partially approved**, or **Partially rejected**.
- **Approval status** is a multi-select filter; **Clear All** removes every choice and **Select All** adds them all, and the **Filter** control shows a count when filters are active, including **Search members**, **Reports to** and **Approval status**.
- In the review panel every day still awaiting a decision starts ticked; unticking a day leaves it out. **Approve** and **Reject** are two separate actions, each acting only on the days that are ticked at the time, and both stay disabled while no day is ticked.
  - To approve some days and reject others, tick the days to approve and select **Approve**, then reopen the panel, tick the days to reject and select **Reject**.
  - There is no single mixed action.
- Inside the review panel each entry can be corrected in place with **Edit time entry** unless the week is read-only, a rejected entry shows its own **Rejection reason**, and non-billable entries carry a small amber dot. A week whose days have all been decided opens read-only, and a week that is currently **Rejected** shows a **Weekly Rejection Reason** banner; see [Weekly approval](#weekly-approval).
- A rejection needs a reason: the **Reject timesheet** action only sends the week back once the **Reason** field is filled in.
- A member with no logged time shows a total of **00:00**, and days without time show a dash (**-**).
- Approving or rejecting updates the member's status badge in the grid and moves the week out of the pending list. The week shows **Processing timesheet** while the decision is being applied.

## Roles & permissions

- Team Timesheet is available to the **Projects User**, **Projects Manager**, **PMS Leadership**, and **System Manager** roles.
- A plain employee never sees this page. They get a single **Timesheet** entry that opens straight to their own **Personal** timesheet, with no **Team** or **Projects** views.
- Users with one of these roles see **Personal**, **Team**, and **Projects** under **Timesheet** and can switch between them with the view switcher.
- The list opens filtered to your direct reports, and the **Reports to** filter scopes it to a chosen manager's reports. With **Reports to** cleared, a **Projects Manager**, **PMS Leadership** or **System Manager** sees all active employees, while a **Projects User** sees only their direct reports and the members of projects they manage.
- A **Projects Manager**, **PMS Leadership**, or **System Manager** can approve or reject any member's week except their own. A **Projects User** can approve or reject only weeks of their direct reports, and entries on projects they manage. The members' own editing still happens on their **Personal** timesheet.
- Logging time for someone else with **Add time** depends on your role:
  - **Projects Manager**, **PMS Leadership**, or **System Manager** — for anyone.
  - **Projects User** — not available here: there is no **Add time** button and every day cell is locked. They log their own time on the **Personal** timesheet.
- **Add time-off** appears only if you have permission to create leave applications; without it the button is hidden, though you can still log hours with **Add time**.
- For the full role matrix, see [Who can see what](Roles-and-Access#who-can-see-what).
