# Manager Dashboard

## Introduction

The Manager Dashboard is a single-screen delivery overview for the people who run projects and plan resourcing. It is for users with the **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager** role. Open it by selecting **Manager** in the sidebar; if you can also open the [Leadership Dashboard](Leadership-Dashboard), **Manager** sits inside a **Dashboards** group. The breadcrumb then reads **Dashboard / Management**.

The dashboard pulls together the things a manager checks at the start of the day: which projects are at risk, which timesheets are waiting to be reviewed, where allocation is missing, and who is about to be away, including leave requests still waiting for your decision. You can act on them without opening each area separately. Team members who only log their own time do not see it.

## What you can do

### Greeting and stat cards

The top of the page greets you by name and shows four summary cards, each a headline number you can scan at a glance.

![Manager Dashboard top with the Hey, Kenji greeting and the At risk projects, Members without allocation, Timesheets to review and Outstanding timesheets stat cards highlighted](public/dashboard-manager/dashboard-manager-top.png)

1. **Hey, Kenji** — greets you by first name.
2. **At risk projects** — open projects with a red or amber [RAG](RAG-Statistics) status; select it to open them in the [Projects](Projects) list.
3. **Members without allocation** — active employees whose confirmed allocations fall short of their working hours on any working day in the last 7 days (**this week**).
4. **Timesheets to review** — timesheets waiting for your review from the last 7 days, including today.
5. **Outstanding timesheets** — direct reports with fewer timesheet days than working days in the 7 days up to yesterday; any timesheet day counts, including weekends and leave.

### Heatmap

The **Heatmap** shows allocation coverage by role across the coming months, so you can spot where the team is over- or under-booked.

![Manager Dashboard heatmap with the Heatmap title, the 13 roles selected filter, the Dec to Mar month columns, the role rows from L1 - Software Engineer to L4 - Senior Project Manager and the colour legend highlighted](public/dashboard-manager/dashboard-manager-heatmap.png)

1. **Heatmap** — the widget title.
2. **13 roles selected** — selects which designations to show; it starts with a default set of delivery designations selected, reads **N roles selected** for a partial selection, and **All roles** when none or all are selected.
3. **Dec / Jan / Feb / Mar** — month columns; each cell is one week, starting with the current week.
4. **L1 - Software Engineer … L4 - Senior Project Manager** — one row per selected designation, coloured by allocation over time.
5. **Fully allocated / Partial allocation / No allocation** — the colour key.

### Notifications

The **Notifications** card lists recent alerts raised for you, most recent first, each with how long ago it arrived. It shows unread alerts only; when there are none it reads **No notifications yet.**

![Manager Dashboard notifications card with the Notifications title, See all and the Timesheets to review alert highlighted, above two more Timesheets to review alerts](public/dashboard-manager/dashboard-manager-notifications.png)

1. **Notifications** — the widget title.
2. **See all** — opens the [notifications tray](Navigation-and-Layout#notifications).
3. **Timesheets to review** — one alert, with its message and how long ago it arrived.

### Calendar

The calendar widget lays out the milestones and touchpoints of the projects you can access across a rolling two-week range, so you can see what is due and move through time. These are the entries from each project's [Calendar tab](Project-Detail#calendar-tab). Below it, the **Managed projects** card lists the projects you manage, with their remaining hours, hours burn and last week's logged hours.

![Manager Dashboard middle with the calendar on Dec 14 – Dec 27, 2026 (one entry, on Dec 24) and the managed projects card](public/dashboard-manager/dashboard-manager-mid.png)

1. **Calendar** — the calendar widget, here showing the **Dec 14 – Dec 27, 2026** range, with its navigation, project filter and day grid.
   - **Dec 14 – Dec 27, 2026** — the range label, which shows the visible date range. Select it to open a date picker and jump the range to another window. The window itself stays a fixed two weeks, always starting on a Monday: picking a date moves where the range starts, it does not change how much time is shown.
   - **‹** (Previous range) — steps to the previous range.
   - **Today** — jumps back to the current range.
   - **›** (Next range) — steps to the next range.
   - **All projects** — filters the calendar to one or more projects, or shows all of them. It lists only the projects that have entries in the current range, and once you pick some it reads **N projects selected**.
   - **Day grid** — lays out the days of the range under their weekday headings (**Mon** to **Sun**), with today's date highlighted. Each milestone or touchpoint appears on its start date (a touchpoint on its scheduled date) as a pill showing its title and project name. One entry falls in the range shown, on Dec 24; today (**14**) is highlighted.
2. **Managed projects** — the widget title of the card that lists the open projects where you are the **Project Manager**, **Engineering Manager** or **Account Manager**. Here it lists **Lumina** projects such as **Analytics Hub**, **Checkout Redesign**, **Care App**, **Learning Platform** and **Loyalty Portal** — with these controls and columns.
   - **All customers** — filters the list by customer, or shows projects across all customers.
   - **Projects** — the project name (with a project icon) for each project you manage.
   - **Remaining** — the hours still remaining on the project against its purchased hours.
   - **Hours Burn** — a progress bar of hours used against total hours purchased; hover over it to see the used and total figures.
   - **Billable (last week)** — the billable hours logged on the project in the last 7 days, including today.
   - **Non-billable (last week)** — the non-billable hours logged on the project in the last 7 days, including today.
   - **No assigned projects.** — what the card reads when you manage no projects.

### Timesheets and upcoming time-offs

The **Timesheets** card summarises logged hours for your team over a chosen period, so you can compare each member's hours against what was expected. Beside it, the **Upcoming time-offs** card lists leave for your direct reports and leave you are notified about, so you can plan and act on requests.

![Manager Dashboard bottom with the timesheets summary table and the upcoming time-offs card, showing three Approved leaves for Omar Siddiqui, with the two cards and an Approved badge highlighted](public/dashboard-manager/dashboard-manager-bottom.png)

1. **Timesheets** — the widget title of the card that shows logged hours per member for the chosen period, with these controls and columns.
   - **Last week / This week** — the period selector. It reads **Last week** by default; select **Last week** or **This week** to set which period the figures cover. **Last week** is the last 7 days, including today; **This week** runs from Monday to today.
   - **Members** — the team member each row belongs to.
   - **Billable h / Non-billable h** — the hours the member logged as billable and non-billable.
   - **Expected h** — the hours the member was expected to log for the period.
   - **Delta** — the gap between expected and logged hours.
   - **Status column** — the final, icon-only column. Its status icon shows the approval status of the member's timesheets for the period: approved, not yet approved, rejected or partly rejected, or processing.
2. **Upcoming time-offs** — **Open** and **Approved** leave ending today or later, **Open** first, for your direct reports and leave naming you under **Notify Users**. Empty state: **No upcoming time-offs.**
3. **Approved** — leave that is already approved.

Not shown in the screenshot:

- **1 pending** — counts the **Open** requests you can act on (**{n} pending**); hidden when there are none.
- **Open** — a request waiting for a decision; pending rows are tinted amber.
- **✓** and **✕** — **✓** opens the **Approve leave request** dialog and **✕** opens the **Reject leave request** dialog for an **Open** request.
- Half-day leave — adds **· First half**, **· Second half** or **· Half day** after the dates.
- Notified leave — an **Open** request you are only notified about shows **✓** and **✕** disabled, with a tooltip; only the reporting manager can act.

#### Approve leave request

The **Approve leave request** dialog asks you to confirm a request before it is approved. Select **✓** on a pending row to open it.

![The Approve leave request dialog for Priya Nair's Open request (Unpaid Time Off, 14–16 Dec, 3 days), with the summary card, the note, and the Cancel and Approve leave buttons highlighted](public/dashboard-manager/dashboard-manager-approve.png)

1. **Summary card** — the employee, leave type and day type (here **Unpaid Time Off · Full day**), dates, length (**3 days**) and, if given, the **Reason**.
2. **Approving submits this leave application. It cannot be undone from Next PMS.** — the approval is final in Next PMS.
3. **Cancel** — closes without approving; disabled while approving.
4. **Approve leave** — approves the request and shows **Leave application approved**; on failure, an error toast appears and the dialog stays open.

#### Reject leave request

The **Reject leave request** dialog is where you record why a request is being turned down before you reject it. Select **✕** on a pending row to open it.

![The Reject leave request dialog for Priya Nair's Open request (Unpaid Time Off, 14–16 Dec, 3 days), with the summary card, the Rejection reason field, and the Cancel and Reject leave buttons highlighted](public/dashboard-manager/dashboard-manager-reject.png)

1. **Summary card** — the request, as in the [Approve leave request](#approve-leave-request) dialog.
2. **Rejection reason** — required; clearing it shows **Rejection reason is required.**
3. **Cancel** — closes without rejecting and discards the reason.
4. **Reject leave** — rejects with your reason and shows **Leave application rejected**; disabled until a reason is entered.

## How to use

### Open the Manager Dashboard

1. Select **Manager** in the sidebar.

The page opens with the breadcrumb **Dashboard / Management**.

### Read the day's headlines

1. Scan the four stat cards: **At risk projects**, **Members without allocation**, **Timesheets to review** and **Outstanding timesheets**.
2. To see which projects are at risk, select **At risk projects**.

The [Projects](Projects) list opens, filtered to open projects with a red or amber RAG status.

### Check allocation coverage by role

1. In the **Heatmap**, open the role filter.
2. Select the designations you plan for.
3. Read the coloured cells against the **Fully allocated** / **Partial allocation** / **No allocation** legend.

### Move through the calendar

1. Use **‹**, **Today** and **›** to move through the range, or select the range label to pick a new start date.
2. To focus on one project, select it in the **All projects** filter.

### Review managed projects and team hours

1. In **Managed projects**, filter by **All customers** if you want a single customer.
2. In the **Timesheets** card, select **Last week** or **This week**.
3. Compare each member's logged hours against **Expected h**.

### Approve a leave request

1. In **Upcoming time-offs**, find the **Open** row (the **{n} pending** badge shows how many are waiting).
2. Select **✓** on the row.
3. In the **Approve leave request** dialog, check the summary card.
4. Select **Approve leave**.

A **Leave application approved** toast appears, and the request stays in the list with a green **Approved** badge.

### Reject a leave request

1. In **Upcoming time-offs**, select **✕** on the **Open** row.
2. In the **Reject leave request** dialog, enter a **Rejection reason**.
3. Select **Reject leave**.

A **Leave application rejected** toast appears, and the request leaves the list.

### Follow up on notifications and reviews

1. In the **Notifications** card, select **See all** to open the notifications tray.
2. When the **Timesheets to review** count is above zero, work through the pending reviews (see [Team Timesheet](Team-Timesheet)).

## Behaviour & states

- Each stat card shows a single count. Most figures are cached on the server for performance, so a recent change can take a while to show. **Members without allocation** and **Timesheets to review** are scoped to the period labelled **this week**.
- **Outstanding timesheets** looks back over the 7 days ending yesterday. Weekends count as working days only when **Allow Weekend Entries** is on in [Settings](Settings#system-timesheets). Days of full-day leave or holidays are skipped, but a half day of leave still needs a timesheet.
- The heatmap cells are colour-coded against the legend: **Fully allocated**, **Partial allocation** and **No allocation**. Changing the role filter changes which designation rows appear; when no roles match the current filter, the grid reads **No allocation data for this period.**
- The **Timesheets** card shows one row per member. A final icon-only status column shows the approval status of the member's timesheets, and the period selector offers **Last week** (the default; the last 7 days, including today) or **This week** (Monday to today).
- Empty states are shown in plain text:
  - **Managed projects** reads **No assigned projects.** when you manage none.
  - **Upcoming time-offs** reads **No upcoming time-offs.** when there is no open or approved leave ahead.
  - **Timesheets** reads **No team timesheets.** when there are no rows to show.
- The notifications list shows unread alerts only and scrolls within its card. **See all** opens the notifications tray, and when there are none the card reads **No notifications yet.**
- The calendar highlights the current day. It keeps its range until you move it with the navigation controls or pick a new start date from the date picker, and the range stays a fixed two-week window. Your **All projects** selection is remembered in this browser and also applies to the [Leadership Dashboard](Leadership-Dashboard) calendar.
- **Upcoming time-offs** lists **Open** requests first, then **Approved** leave, and drops a request once its end date has passed. The **{n} pending** badge counts only the **Open** rows you can act on.
- **✓** never approves on its own; the request is approved only when you select **Approve leave** in the **Approve leave request** dialog. While the approval is in progress, the dialog can't be closed. **✕** never rejects on its own; the request is rejected only when you select **Reject leave** with a **Rejection reason** entered.
- After a successful action the card reloads: an approved request stays in the list with a green **Approved** badge, and a rejected one leaves the list. The rejection reason is stored in the Leave Application's **Rejection Reason** field. Desk shows that field once the application is Rejected.
- Success shows a **Leave application approved** or **Leave application rejected** toast. If the action fails — for example **Only the reporting manager can action this leave application.**, missing permission, or a request that is no longer open — the toast shows the server's error message, the request is left unchanged and the dialog stays open.
- Leave changes made elsewhere, such as in Desk, are picked up the next time the card loads.
- Notified leave appears only on sites that have added a **Notify Users** list to Leave Applications.

## Roles & permissions

- The Manager Dashboard is a management view, gated to the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles. Only users with one of these roles see the **Manager** entry in the sidebar and can open this page; anyone else who opens its address is sent to the not-found page.
- A **Projects User** or **Projects Manager** sees **Manager** as a standalone sidebar link, unless they also hold a role that opens the Leadership Dashboard. A **PMS Leadership** or **System Manager** user can open both dashboards, so both sit inside a **Dashboards** group.
- In global search, the **Dashboard - Manager** entry is shown to the same four roles: **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager**.
- It sits alongside a separate [Leadership Dashboard](Leadership-Dashboard) aimed at a different audience; this page is the delivery-management one.
- Team members who only record their own time do not have access to the Manager Dashboard and will not find it in their sidebar.
- Most figures are scoped to you, so two managers opening the page can see different numbers. **Timesheets to review**, **Outstanding timesheets** and the **Timesheets** card cover your direct reports, **Upcoming time-offs** also covers leave you are notified about, and **Managed projects** lists the projects where you are the **Project Manager**, **Engineering Manager** or **Account Manager**. **At risk projects** counts the whole organisation, so it reads the same for every manager. **Members without allocation** and the **Heatmap** are scoped to you and your direct reports if you are a **Projects User** or **Projects Manager**, and cover the whole organisation for **PMS Leadership** and **System Manager**.
- **Upcoming time-offs** shows leave for your direct reports (active employees whose **Reports To** is your own Employee record) and leave naming you under **Notify Users**.
- Only the employee's reporting manager can approve or reject leave here; on leave you are only notified about, the buttons are disabled.
- Seeing a pending request is not the same as being allowed to decide it. **✓** and **✕** run as you, so you also need HR permission to approve that Leave Application — normally as the employee's Leave Approver, or through an HR role — and HR's self-approval setting still applies.
- If a Leave Application workflow is set up, **✓** and **✕** apply its **Approve** and **Reject** actions and follow its rules. Otherwise the application is set to Approved or Rejected and submitted. When you lack the permission, the action fails with an error toast.

For the full role matrix, see [Who can see what](Roles-and-Access#who-can-see-what).
