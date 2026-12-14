# FAQ & Troubleshooting

This page answers the questions that come up most often when using and setting up Next PMS. It is for everyone who uses the app; some fixes need an administrator. Each answer says what is happening and how to fix it, then links to the page with the full details or setup steps.

## Access & roles

### Why do I see "Access Restricted" instead of the app?

Your login is not linked to an Employee record. Next PMS only opens for a user who is linked to one. If your login has no Employee attached, the app sends you to an **Access Restricted** page instead of the timesheet.

Ask an administrator to open your User in Frappe and link it to your Employee record, or create one for you. Once the link is in place, sign in again and the app loads normally. See [Roles & Access](Roles-and-Access) for how access works.

### Why don't I see Projects, Team timesheet or Dashboards in the sidebar?

Your roles don't include those areas. The sidebar only shows the areas your roles allow, so different people see different menus. This is expected, not a bug. The minimum view is your own **Personal** timesheet plus **Tasks**, **Allocations** and **Notifications**. **Projects**, the **Team** and **Project** timesheets, and the **Dashboards** each need specific roles.

If you need one of these and don't have it, ask an administrator to grant the matching role. See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown of which roles unlock each area.

### Why can't I open the Leadership Dashboard?

The [Leadership Dashboard](Leadership-Dashboard) opens only for users with the **PMS Leadership** or **System Manager** role. Anyone else who goes to it is sent to the not-found page.

The **Dashboard - Leadership** entry in [global search](Navigation-and-Layout#global-search) is shown only to **PMS Leadership** and **System Manager**, so it never leads to the not-found page. If you need the dashboard, ask an administrator for one of those roles.

### Why don't I see the Reports, Feedback or RAG stats tab?

The **Feedback** tab is always shown. The other two [Project Detail](Project-Detail) tabs each have their own condition:

- **Reports** — appears only when report generation is enabled for the project and the site is set up for reports: the Slack app installed, the report service's addresses in the site configuration, and the **PM Report API Key** in **Timesheet Settings**. The setting ships with Next PMS, so other sites can show this tab too once they have that setup; without it the tab is hidden.
- **RAG stats** — appears only when rtCamp's internal app, which provides the RAG integration, is installed on your site. Other sites never show this tab.

See [Reports](Reports), [Feedback](Feedback) and [RAG Statistics](RAG-Statistics) for details.

### Why can't I approve a leave request in Upcoming time-offs?

Only the employee's reporting manager can approve or reject leave in the **Upcoming time-offs** card on the [Manager Dashboard](Manager-Dashboard#timesheets-and-upcoming-time-offs). Leave that only names you under **Notify Users** is read-only: no **✓** / **✕** buttons, and it isn't counted in **{n} pending**.

If an action fails with **Only the reporting manager can action this leave application.**, the employee's **Reports To** isn't your Employee record.

### Which login do I use?

Sign in with your email address and password on the Next PMS sign-in page. Depending on how your site is configured, the page may also offer:

- **Login with Email Link** — a one-time link sent to your email.
- **Login with Google**.
- **Login with Office 365**.

Use whichever your organisation has set up. If none of these work, ask an administrator which sign-in method is enabled for your account.

## Logging time

### Why does my time entry fail, or show a time-overlap error?

Next PMS records time by date, not by a start-and-end clock: you enter how many hours you spent on a task on a given day. The system's default overlap check can reject these valid same-day entries, which shows up as a failed save or an overlap error. An administrator can turn the check off with a one-time setting.

To fix it, an administrator opens **Projects Settings** and enables both **Ignore User Time Overlap** and **Ignore Employee Time Overlap**. See [Projects Settings — allow time overlap](First-Run-Setup#projects-settings--allow-time-overlap) for the exact steps.

### Why is "Add calendar events" greyed out in Add time?

Importing events from your calendar is optional and works only once Google Calendar integration has been set up on your site. Until an administrator enables it, the **Add calendar events** option in the **Add time** dialog stays disabled. You can still add time entries by hand as usual.

If you'd like to use it, ask your administrator to enable the calendar integration. See [Add time](Personal-Timesheet#add-time) for the rest of the dialog.

### Why is a week locked so that I can't edit it?

Approved weeks are locked. Once a week has been approved, its entries become read-only and the **Add time** buttons are disabled, so approved time cannot be changed from the timesheet. If an approved week genuinely needs a correction, ask your approver to reopen it.

A week that was rejected or only partially approved is still editable. Make your changes and send it again with **Resubmit for approval**. A rejected day also stays open for a few working days even when it is past your backdating cut-off, as set by **Rejected timesheet edit/approval window (working days)** in [System Timesheets](Settings#system-timesheets); its rejected entries stay read-only, so add new entries to correct it. See [Personal Timesheet](Personal-Timesheet#submit-for-approval) and [Team Timesheet](Team-Timesheet#weekly-approval) for how the approval flow works.

### Why does my week's total include hours I didn't log?

Those hours are usually a public holiday. A holiday on a weekday counts as a full working day, so your daily working hours appear in the **Time-off** row and are added to that day's total and the week's **Total**. Leave that falls on a holiday is not counted twice.

Holidays that fall on a weekend must be marked **Weekly Off** in the Holiday List, or they count as a full working day too. A holiday marked **Weekly Off** adds nothing and shows as a greyed cell. Marking holidays is an administrator task, so if a weekend holiday is being counted, ask your administrator to tick **Weekly Off** for it. See [The weeks grid](Personal-Timesheet#the-weeks-grid) for how the **Time-off** row works.

## Projects & sharing

### Why can't employees log time against a project's tasks?

Employees can only record time against a task whose project has been shared with them. After creating a project, a **Projects User** (or a **Projects Manager**, **PMS Leadership** or **System Manager**) must share it with the people who will work on it; **Read** access is enough. People with the **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager** role can already read every project, so this affects everyone else. Until a project is shared, those employees won't see the project or be able to log time against its tasks, no matter which billing type it uses.

See [Share projects before people can log time](First-Run-Setup#share-projects-before-people-can-log-time) for the sharing step, and [Creating a project](Billing-Types#creating-a-project) for how projects are created.

### Why is the Burn rate/week or Total budget sort disabled?

These two sorts need a display currency. On [Projects](Projects), the **Burn rate/week** and **Total budget** options in **Sort**, and the matching column headers in List view, stay disabled until a **Currency** is selected. Hovering over them shows "Select a currency to enable this sort".

Select a **Currency** in the Projects toolbar, and both sorts become available.

## Setup gotchas

### Why do the working hours or expected capacity look wrong?

Expected hours and utilisation are driven by each person's working-hours settings. If the numbers look off for someone, check their Employee record:

- **Work schedule** — sets whether hours are counted **Per Day** or **Per Week**. Blank means **Per Day**.
- **Working Hours** — the number of hours expected for that schedule. A **Per Week** value is divided by 5 to get daily hours.

To change the default for everyone, set **Standard Working Hours** in **HR Settings** (8 hours a day if blank). To change it for one person, set these fields on that employee's record so they override the default. See [Work Schedule and Standard Working Hours](First-Run-Setup#work-schedule-and-standard-working-hours) for details.

## Still stuck?

### How do I report a security vulnerability?

Email the details to sys@rtcamp.com, as described in the project's [SECURITY.md](https://github.com/rtCamp/next-pms/blob/develop/SECURITY.md). Please do not open a public GitHub issue.

### How do I report a bug or ask a question?

Raise an issue on the [Next PMS GitHub repository](https://github.com/rtCamp/next-pms) with the steps to reproduce. An administrator or maintainer can pick it up from there.
