# Tasks

## Introduction

The Tasks page lists every task you have access to across your projects in one scrollable table. It is available to all signed-in users, and each person sees only the tasks their project access allows. Open it from **Tasks** in the sidebar.

Use it to scan work at a glance, and to search, filter and sort to find a specific task. From the same table you can log time against a task, open a task's activity log, and create, edit or delete tasks.

## What you can do

### Toolbar

The toolbar above the table is where you find, sort and add tasks.

![Tasks list showing tasks from all projects, with the toolbar, Columns button, column headers, and one row's Add time, Star task and Task actions icons highlighted](public/tasks/tasks-overview.png)

1. **Search task** — filters the list as you type part of a task's subject.
2. **Project** — narrows the list to a single project; set it to All to show tasks from every project.
3. **Status** — shows only tasks in the statuses you select; more than one status can be chosen at once. The statuses are Open, Working, Pending Review, Overdue, Completed and Cancelled.
4. **Sort** — changes the list order; the default is Last updated. You can sort by Subject, Project, Status, Expected time, Priority, Due date or Last updated.
5. **Filter** — opens the advanced filter to match tasks on Priority, Is Billable or Due date (see [Filter](#filter)).
6. **Subject** — column header for the task name; select a column header to sort by it, and select it again to reverse the direction.
7. **Project** — column header for the task's project.
8. **Status** — column header for the task's current status.
9. **Expected time** — column header for the estimated time, in hours.
10. **Priority** — column header for the task's priority.
11. **Due date** — column header for the task's due date.
12. **Add time** — the clock icon on each row; opens the timesheet [Add time](Personal-Timesheet#add-time) dialog already filled in with that row's project and task, and with today's date.
13. **Star task** — the star icon, a toggle that stars the task.
    - Once a task is starred, the icon becomes a solid amber star and its tooltip reads **Unstar task**.
    - Selecting it again unstars the task.
14. **Columns** — chooses which task columns are shown and in what order, as on [Projects](Projects#columns); task columns can't be pinned.
15. **Task actions** — the ⋯ row menu: **Edit** opens the Edit Task dialog, and **Delete** (red) appears only if you can delete the task (see [Roles & permissions](#roles--permissions)).

Also in this view:

- **Add Task** — at the top right of the page, in the header row with the **Tasks** title. Opens the Add Task form to create a new task (see [Add Task](#add-task)).
- **Clear all filters** — the × joined to the right of **Filter**, shown once any filter is active. It clears the search, **Project**, **Status** and every advanced rule at once; **Sort** is left as it is.

### Task list

The task list is the table of tasks below the toolbar, where you scan each task's details and act on it. Each row is a task, with these columns and per-row actions. **Subject**, **Project**, **Status**, **Expected time**, **Priority** and **Due date** can be hidden or reordered with the **Columns** button; **Add time**, **Star task** and **Task actions** are always shown at the end of the row.

| Column | Description |
| --- | --- |
| **Subject** | The task name; select it to open the task's activity log in a dialog. Projects User and above see the team task log; everyone else sees their personal task log. For a Projects User the team log shows only themselves and their direct reports; **Projects Manager** and above, and a Projects User who also has **HR User** or **HR Manager**, see everyone. |
| **Project** | The project the task belongs to. |
| **Status** | The task's current status: Open, Working, Pending Review, Overdue, Completed or Cancelled. |
| **Expected time** | The time estimated for the task, shown in hours. |
| **Priority** | The task's priority, for example Low. |
| **Due date** | The date the task is due, or N/A when none is set. |

Column headers are click-sortable: select a header to sort by that column, and select it again to reverse the direction between ascending and descending. **Last updated** has no column, so you sort by it only from **Sort** in the toolbar.

#### Task log dialog

The task log dialog shows how much time has been logged on a task, and by whom. Select a task's **Subject** in the list to open it in a modal dialog over the list.

![The task-log dialog for Analytics events, showing the task header, actual versus estimated time, the Time entries date range, a per-member chip for Diego Alvarez and one dated entry](public/tasks/tasks-tasklog.png)

1. **Analytics events** — the task's subject, with its status icon and project (Lumina — Newsroom Migration).
2. **04:30 Actual / 1000:00 Est.** — all time ever logged against the estimate, with the percentage used (0%) and a progress bar; the totals and entries below cover only the selected date range.
3. **Time entries** — the activity-log section, with a date-range selector (Last 15 days) that sets which period's entries are shown.
4. **Diego Alvarez 03:00** — per-member totals: one chip for each team member who has logged time on the task in the selected range, with their name and total hours. Here there is one chip.
   - A Projects User or above sees this team task log. A Projects User sees the chips for every contributor, but the dated entries only for themselves and their direct reports; a Projects Manager or above, or a Projects User who also has HR User or HR Manager, sees every entry.
   - Other users see only their own entries.
5. **Content migration checks** — a single log entry, showing the contributor's avatar, the hours logged (03:00), the date (Dec 03) and the note.

#### Delete confirmation

The delete confirmation stops a task being removed by mistake. Select **Delete** in a task's **Task actions** menu to open it.

![The "Delete task" confirmation dialog with its warning message and the Cancel and Delete buttons highlighted](public/tasks/tasks-delete.png)

1. **Are you sure you want to delete this task? This action cannot be undone.** — the confirmation message, warning that a delete is permanent.
2. **Cancel** — closes the dialog and keeps the task.
3. **Delete** — confirms and permanently removes the task.

### Add Task

The Add Task form creates a new task. Select **Add Task** in the toolbar to open it in a dialog. Fields marked (required) must be filled before the task can be created.

![The Add Task form with its fields and submit button highlighted](public/tasks/tasks-addtask.png)

1. **Project** — the project the new task belongs to (required).
2. **Subject** — the task name (required).
3. **Priority** — the task's priority; defaults to Low.
4. **Expected Time** — the estimated time for the task, entered in hours (required).
5. **Due Date** — the date the task is due.
6. **Description** — details of the task (required).
7. **Add Task** — creates the task.

Also in this view:

- **Cancel** — closes the form without saving.

### Edit Task

The Edit Task dialog changes an existing task. Select **Edit** in a task's **Task actions** menu to open it: it is the same dialog used to add a task, pre-filled with the task's current values. In this mode the dialog is titled **Edit Task** and its submit button reads **Save**. The fields are the same as [Add Task](#add-task), with one difference: **Description** is not required, so you can save an edit that leaves the description empty. **Cancel** closes the dialog without saving.

![The Edit Task dialog for the Profile page task, with its pre-filled fields and the Save and Cancel buttons highlighted](public/tasks/tasks-edit.png)

1. **Project** — required; pre-filled with the task's current project (here Lumina — Fleet Dashboard). Select another to move the task.
2. **Subject** — required; pre-filled with the task's name, ready to change.
3. **Priority** — the task's priority, pre-filled with its current value.
4. **Expected Time** — required; the estimated time in hours, pre-filled.
5. **Due Date** — the task's due date; can be left blank.
6. **Description** — optional in this dialog: unlike **Add Task**, an edit can be saved with the description left empty.
7. **Save** — applies your changes; here the submit button reads **Save** rather than **Add Task**.
8. **Cancel** — closes the dialog without saving.

### Filter

The advanced filter narrows the list by Priority, Is Billable or Due date. Select **Filter** in the toolbar to open it. It builds one or more rules, each read as Where [field] [operator] [value].

![The advanced filter with the field options open, showing Priority, Is Billable, and Due date](public/tasks/tasks-filter.png)

1. **Priority** — filters tasks by their priority.
2. **Is Billable** — filters tasks by whether they are billable (Yes or No).
3. **Due date** — filters tasks by their due date.
4. **Operator** — chooses how the selected field is compared; the choices depend on the field.
5. **Value** — the value to match against; for **Is Billable** this is Yes or No. It stays disabled until a field and operator are chosen.

Also in this view:

- **Field** — the task attribute to match: Priority, Is Billable or Due date (items 1–3 are its options).
- **Add filter** — adds another rule to narrow the list further.
- **Remove filter** — the × at the end of a rule; removes that rule.
- **Clear all filters** — the × to the right of the toolbar **Filter** button, outside the filter panel; it removes every rule at once (see [Toolbar](#toolbar)).

The count on the toolbar **Filter** button reflects every active filter, not only the advanced rules. On top of the number of advanced rules, it adds:

- one for an active Search;
- one for an active Project;
- one when any Status is selected.

For example, a text search plus a selected status with no advanced rules still shows **Filter 2**.

## How to use

### Find a task

1. Type part of the subject in **Search task**, or select a project in **Project**.
2. Optionally select one or more statuses in **Status**.
3. Optionally change the order with **Sort**.
4. Select the task's **Subject** to open its activity log.

### Filter by priority, billable, or due date

1. Select **Filter** in the toolbar.
2. In the Where row, open the field selector and select **Priority**, **Is Billable** or **Due date**.
3. Select an **Operator**.
4. Set the **Value** (for **Is Billable**, select Yes or No).
5. Optionally select **Add filter** to add more rules.

The list updates as you refine the rules.

### Add a task

1. Select **Add Task**.
2. Select the **Project**.
3. Enter the **Subject**.
4. Set the **Priority**.
5. Enter the **Expected Time** in hours.
6. Optionally select a **Due Date**.
7. Enter a **Description**.
8. Select **Add Task** to create it.

### Choose and arrange columns

1. Select **Columns** in the toolbar.
2. Drag a column by its handle to move it up or down the list; the table follows the new order.
3. Select the remove icon on a column to hide it.
4. To show a hidden column again, select **Add Column** and select it in the list.
5. To go back to the standard layout, select **Reset to Default**.

### Log time on a task

1. Find the task's row in the list.
2. Select the **Add time** (clock) icon on that row. The [Add time](Personal-Timesheet#add-time) dialog opens with the project and task already filled in.
3. Set the **Duration** (your hours) and type a **Comment**; both are required.
4. Select **Save and close**, or **Save and add another** to save and keep the dialog open for the next entry.

### Edit a task

1. Find the task's row in the list.
2. Open the **Task actions** (three-dot) menu at the end of the row.
3. Select **Edit**.
4. Update the fields in the **Edit Task** dialog; the **Description** can be left empty here.
5. Select **Save** to apply your changes, or **Cancel** to discard them.

### Delete a task

1. Open the **Task actions** (three-dot) menu on the task's row. **Delete** appears only if you are allowed to delete the task.
2. Select **Delete** (shown in red).
3. In the confirmation dialog, select **Delete** to confirm; this cannot be undone.

## Behaviour & states

- The list is scoped to your access, so you see only the tasks in projects you can access; two users may see different tasks in the same view.
- The column layout is kept only in the page address, so a bookmarked or shared link keeps it. It is not saved to your account: opening Tasks fresh shows the default columns.
- At least one column must stay in the list. **Add Column** appears only when a column has been removed, and **Reset to Default** appears only when the layout differs from the default.
- Rows load as you scroll, so scroll down to bring in more tasks.
- **Due date** shows N/A when a task has no due date set.
- The advanced **Filter** can hold several rules at once; the count on the **Filter** button reflects how many are active, and **Clear all filters** removes them.
- In the Filter row, **Value** stays disabled until you have chosen both a field and an operator.
- **Add Task** will not submit until **Project**, **Subject**, **Expected Time** and **Description** are filled; **Cancel** closes the form without saving. When you edit an existing task the same dialog is titled **Edit Task**, its button reads **Save**, and **Description** is not required.
- Selecting a column header sorts the list by that column; selecting the same header again reverses the direction between ascending and descending. Subject, Project, Status, Expected time, Priority and Due date can all be sorted this way. Last updated isn't a column, so it is available only in **Sort**.
- The star icon is a toggle: it shows a solid amber star for tasks you have starred, and selecting it again removes the star.
- Deleting a task asks you to confirm first, because a delete cannot be undone.

## Roles & permissions

- The Tasks page is open to all signed-in users; there is no role gate on the page itself, and **Tasks** shows in everyone's sidebar and global search. Some per-row actions are restricted (see below).
- What each person sees is scoped to their task access, so the same list can differ from one user to the next. The list shows the tasks of projects you can read:
  - Projects User, Projects Manager, PMS Leadership and System Manager can read all projects, so they see all tasks.
  - A user with only the Employee role sees tasks only in projects shared with them (including projects shared with everyone); a project they own that isn't shared with them is not included.
- **Add Task** and **Edit** (always offered in a task's row menu) are shown to everyone. Saving a new or edited task needs permission to create or change tasks, which the Employee, Projects User, Projects Manager, PMS Leadership and System Manager roles have. Logging time against a task follows the same access rules as elsewhere in Next PMS.
- Who can delete: the **Delete** action in a task's row menu is shown only to users with the Projects Manager, PMS Leadership, or System Manager role, or to the person who owns (created) the task. Everyone else sees only **Edit** in that menu.
  - Everyone who sees **Delete** can complete it: Projects Manager, PMS Leadership and System Manager can delete any task they can see, and an employee can delete tasks they created. The delete is still refused if the task has child tasks or time logged against it.
- The task log dialog that opens from a **Subject** is role-aware: Projects User and above see the team task log (a Projects User sees only themselves and their direct reports in it), and everyone else sees their personal task log.
- See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown.
