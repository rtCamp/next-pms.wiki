# Settings

## Introduction

**Settings** is where you set your own Next PMS preferences and, if you are a **System Manager** or **PMS Leadership**, the organisation-wide defaults for timesheets and resource management. Every user can open it from the **Next PMS** header menu at the top of the sidebar (**Next PMS › Settings**); see [Navigation & Layout](Navigation-and-Layout). Settings is a modal, not a separate page — there is no Settings route in the app — so it opens on top of whatever screen you are on.

The modal is organised into two groups, shown in the left pane:

- **User Configuration** — your own preferences (**Profile** and **Timesheets**). Every user sees this group, and changes here apply only to your account.
- **System Configuration** — organisation-wide defaults (**Timesheets** and **Resource Management**). This group appears only for users who hold the **System Manager** or **PMS Leadership** role, matching the permissions on the underlying **Timesheet Settings** record, which both roles can read and write. Changes here affect everyone.

Each tab except **Profile** shows a **Save** button at the bottom of the modal. Switching tabs does not discard unsaved edits: they stay in the form while the modal is open, but nothing is applied until you select **Save**. The two **System Configuration** tabs share one form, so **Save** on either of them saves your edits on both; **Save** on the user **Timesheets** tab saves only your own preference.

## What you can do

Select a tab in the modal's left pane to open it. Each tab is described below.

### Profile

The **Profile** tab under **User Configuration** is a read-only summary of your account, and Settings opens on this tab. Kenji Ito, for example, sees their avatar, their display name (**Kenji Ito**) and their login email (**kenji.ito@lumina-demo.test**).

![Profile tab with the User Configuration tabs, the identity block, the Account Info and Security section, and the Change Password button highlighted](public/settings/settings-profile.png)

1. **User Configuration tabs** — the modal's left pane, listing the two user tabs, **Profile** and **Timesheets**; the active tab (here Profile) is highlighted. System Managers and PMS Leadership users also see a **System Configuration** group below these, with **Timesheets** and **Resource Management**, as in the screenshot.
2. **Profile identity** — your avatar, display name (**Kenji Ito**) and login email (**kenji.ito@lumina-demo.test**). All three are read-only here and managed on your account record. There are no other editable fields on this tab.
3. **Account Info and Security** — the section that groups account-security actions; it holds the **Change Password** button.
4. **Change Password** — opens the Frappe account password page (`/update-password`) to set a new password; it does not edit anything inline.

### Timesheets

The **Timesheets** tab under **User Configuration** holds your personal timesheet preference: how many recent weeks open expanded in your [Personal Timesheet](Personal-Timesheet).

![User Timesheets tab with the tabs, the Default Expanded Weeks field, the Use system default checkbox, and the Save button highlighted](public/settings/settings-timesheets.png)

1. **User Configuration tabs** — the left pane with **Profile** and **Timesheets**; here **Timesheets** is the active tab.
2. **Default Expanded Weeks in Timesheet View** — how many recent weeks open expanded in your timesheet by default. The value cannot exceed 12. Here it shows **12** and **Use system default** is unticked, so the field can be edited.
3. **Use system default** — a checkbox. When ticked, the field above is disabled and your view follows the organisation-wide default set in System Configuration. Untick it to choose your own number. For instance, Kenji unticks it and sets **6** so their personal timesheet always opens with the last six weeks expanded.
4. **Save** — applies your timesheet preference. It is stored per user, so it never changes anyone else's view.

> **Note:** per-employee **working hours** (daily hours and frequency) are not configured in this modal. They live on the Employee record and are surfaced across the timesheet views. This modal only controls the preferences listed above.

### System Timesheets

The **Timesheets** tab under **System Configuration** sets organisation-wide timesheet defaults. It is shown only to System Managers and PMS Leadership users, and it reads and writes the **Timesheet Settings** record shared by the whole instance.

The tab is grouped into two sections, **Time Entry Rules** and **Reminder Settings**. **Save** is pinned to a footer below the scrolling fields, so it stays in view however far you scroll.

![System Configuration Timesheets tab with the tabs, the Time Entry Rules fields, the first Reminder Settings fields and Save highlighted](public/settings/settings-system-timesheets.png)

1. **System Configuration** — the group in the modal's left pane; here **Timesheets** is the active tab.
2. **Allow Backdated Entries** — lets people log time on past dates, up to a set number of working days before today. When off, past dates are locked. Turning it on reveals the fields in 3 and 4.
3. **Allow backdated time entry for days limit - Employee / Manager** — how many working days back time can be logged. Working days skip holidays, weekly offs and leave. The Employee limit applies to people logging their own time; the Manager limit applies when someone with a Projects or HR role edits another person's time. Desk labels these **Allow Backdated Entries Till (Employee)** and **Allow Backdated Entries Till (Manager)**.
4. **Backdated Entry Limit - Exempted Roles** — roles with no backdated limit (**Ignored Role** in Desk).
5. **Rejected timesheet edit/approval window (working days)** — how many working days after a rejection the employee can correct that day and the reviewer can approve it, even past the backdated limit. The default is 3 and **0** turns it off. See [Personal Timesheet](Personal-Timesheet) and [Team Timesheet](Team-Timesheet).
6. **Allow Future Entries** — permits logging time on dates in the future.
7. **Allow Weekend Entries** — counts Saturdays and Sundays as working days in the dashboards' hours figures, shows the weekend columns in the Team and Project allocations grids, and lets an allocation include weekends. It does not block or allow logging time on a weekend. For example, a System Manager turns this on so Lumina Digital's weekend allocations show on the grid.
8. **Auto Expand Weeks by Default** — the organisation-wide expanded-weeks value that every user's **Use system default** falls back to.
9. **Send Daily Reminder / Daily Reminder Template** — turns on the daily reminder and sets its email template. The reminder goes to anyone who logged less than their daily hours the day before; holidays and full-day leave are skipped.
10. **Save** — applies the changes to the whole instance.

Scroll the tab to reach the rest of **Reminder Settings**:

![System Configuration Timesheets tab scrolled down, with the approval reminder, the approval and rejection templates, the weekly reminder and Allowed Departments highlighted](public/settings/settings-system-timesheets-reminders.png)

1. **Send Reminder On Approval Request** — turns on the reminder for approval requests, with its template, **Approval Request Reminder Template**. Approval request reminders are not limited by department.
2. **Timesheet Approval Template** and **Timesheet Rejection Template** — the email templates for those two events.
3. **Send Weekly Approval Reminder** — with a **Day To Send Weekly Reminder** and its template, **Weekly Approval Reminder Template**. It goes only to Projects Managers in the allowed departments.
4. **Allowed Departments** — when daily or weekly reminders are on, only people in these departments get them. For example, reminders can be scoped to the **Lumina Digital** department.

The **PM Report API Key** used by [Reports](Reports) is set on the **Timesheet Settings** record in Desk, not in this modal. It is a password field in the record's **Report Configuration** section; to open the record, search for **Timesheet Settings** in the Desk search bar.

### AI Staffing Settings

**AI Staffing Settings** is a Desk-only record, not part of the Settings modal; search for it in the Desk search bar. Only a System Manager can change it. It needs the Frappe CRM XT app (`frappe_crm_xt`) to be installed: without it, **Enabled** can't be turned on. It is off by default.

When it is on and a CRM Deal is saved while it qualifies, a background job reads the deal's SOW Google Sheet, creates or reuses the project, and books matching people as Tentative AI allocations for PMS Leadership or a System Manager to review and approve.

- **Enabled** — turns the staffing on or off.
- **Qualifying Sales Stages** — the deal stages that qualify a deal.
- **Start Window (Days)** — a deal qualifies when its expected start date is between today and this many days ahead. It is 30 by default.
- **Minimum Deal Probability** — a deal qualifies only when its probability is at least this much. Leave it at 0 to staff deals of any probability.
- **Service Account Key (JSON)** — the Google service account key. Share every SOW sheet with that service account's email; read-only access is enough.

A deal also needs a handover sheet link. Each deal gets one **AI Staffing Request** record that shows its **Status** (**Pending**, **In Progress**, **Allocated** or **Failed**), the error if it failed, and a summary of the roles, the people picked and the margin. A run that could not fill every role still ends as **Allocated**, with **Partly Staffed** ticked. PMS Leadership and System Manager users can read these records. A deal that is already **Allocated** is not staffed again; a later change to its value only updates the project's estimated cost. Approving the allocations works as described for AI-suggested allocations in [Team Allocations](Team-Allocations).

### System Resource Management

The **Resource Management** tab under **System Configuration** sets organisation-wide resource and allocation defaults. It is shown only to System Managers and PMS Leadership users and writes to the same shared **Timesheet Settings** record.

The tab has two sections, **Rate Display** and **Allocation Notifications**.

![System Configuration Resource Management tab with the tabs, the Default Currency field, the allocation reminder fields and Save highlighted](public/settings/settings-system-resources.png)

1. **System Configuration** — the group in the modal's left pane; here **Resource Management** is the active tab.
2. **Default Currency** — the currency employee hourly rates show in on the Team and Project allocations pages. Rates held in another currency are converted at today's exchange rate; left empty, rates show in USD. It is empty here, so every rate reads in USD.
3. **Send Missing Allocation Reminder** — when on, managers get an email on the **Remind On** day listing direct reports who have unallocated days. On a Monday (the default) it checks the week starting that day; on any other day it checks the coming Monday to Sunday. A weekday counts as unallocated when it has no allocation and no leave; tentative allocations count as allocated. Turning it on reveals the fields in 4 to 6.
4. **Remind On** — the day of the week to send. For example, **Monday** lets managers such as Marcus Reed catch gaps in the week that starts that day.
5. **Email Template** — the reminder's email template.
6. **Designations** — only people with these designations are checked. With none selected, no email is sent.
7. **Save** — applies the changes.

## How to use

### Open Settings

1. In the left sidebar, select the **Next PMS** header at the top (it shows your name) to open the workspace menu.
2. Select **Settings**.

The Settings modal opens on the **Profile** tab. From anywhere in the app you can also press `Ctrl+Shift+Comma` (Windows) or `⌘+Shift+Comma` (Mac) to toggle the modal.

### Change your password

1. [Open Settings](#open-settings). It opens on the **Profile** tab.
2. Under **Account Info and Security**, select **Change Password**.

The Frappe account password page (`/update-password`) opens, where you set a new password. **Profile** has no editable fields, so it needs no **Save**.

### Set how many weeks your timesheet expands

1. [Open Settings](#open-settings).
2. Under **User Configuration**, select **Timesheets**.
3. Untick **Use system default**.
4. In **Default Expanded Weeks in Timesheet View**, enter a number up to 12.
5. Select **Save**.

Your personal timesheet now opens with that many recent weeks expanded. To follow the organisation-wide default again, tick **Use system default** and select **Save**.

### Change the organisation-wide timesheet defaults

1. [Open Settings](#open-settings) as a System Manager or PMS Leadership.
2. Under **System Configuration**, select **Timesheets**.
3. Change the fields you need in **Time Entry Rules** or **Reminder Settings** (see [System Timesheets](#system-timesheets)).
4. Select **Save**.

The changes apply to the whole instance.

### Change the resource-management defaults

1. [Open Settings](#open-settings) as a System Manager or PMS Leadership.
2. Under **System Configuration**, select **Resource Management**.
3. Change the fields you need in **Rate Display** or **Allocation Notifications** (see [System Resource Management](#system-resource-management)).
4. Select **Save**.

## Roles & permissions

User Configuration is per-user and open to everyone: each user sees and changes only their own settings. System Configuration is shown only to users with the **System Manager** or **PMS Leadership** role. See [Who can see what](Roles-and-Access#who-can-see-what).
