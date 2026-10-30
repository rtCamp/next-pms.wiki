# Settings

## Introduction

**Settings** is where you set your own Next PMS preferences and, if you are a **System Manager** or **Delivery Manager**, the organisation-wide defaults for timesheets and resource management. Every user can open it from the **Next PMS** header menu at the top of the sidebar (**Next PMS › Settings**); see [Navigation & Layout](Navigation-and-Layout). Settings is a modal, not a separate page — there is no Settings route in the app — so it opens on top of whatever screen you are on.

The modal is organised into two groups, shown in the left pane:

- **User Configuration** — your own preferences (**Profile** and **Timesheets**). Every user sees this group, and changes here apply only to your account.
- **System Configuration** — organisation-wide defaults (**Timesheets** and **Resource Management**). This group appears only for users who hold the **System Manager** or **Delivery Manager** role, matching the permissions on the underlying **Timesheet Settings** record, which both roles can read and write. Changes here affect everyone.

Each tab except **Profile** shows a **Save** button at the bottom of the modal. Switching tabs does not discard unsaved edits: they stay in the form while the modal is open, but nothing is applied until you select **Save**. The two **System Configuration** tabs share one form, so **Save** on either of them saves your edits on both; **Save** on the user **Timesheets** tab saves only your own preference.

## What you can do

Select a tab in the modal's left pane to open it. Each tab is described below.

### Profile

The **Profile** tab under **User Configuration** is a read-only summary of your account, and Settings opens on this tab. Elena Fischer, for example, sees her avatar, her display name (**Elena Fischer**) and her login email (**elena.fischer@lumina-demo.test**).

![Profile tab with the User Configuration tabs, the identity block, the Account Info and Security section, and the Change Password button highlighted](public/settings/settings-profile.png)

1. **User Configuration tabs** — the modal's left pane, listing the two user tabs, **Profile** and **Timesheets**; the active tab (here Profile) is highlighted. System Managers and Delivery Managers also see a **System Configuration** group below these.
2. **Profile identity** — your avatar, display name (**Elena Fischer**) and login email (**elena.fischer@lumina-demo.test**). All three are read-only here and managed on your account record. There are no other editable fields on this tab.
3. **Account Info and Security** — the section that groups account-security actions; it holds the **Change Password** button.
4. **Change Password** — opens the Frappe account password page (`/update-password`) to set a new password; it does not edit anything inline.

### Timesheets

The **Timesheets** tab under **User Configuration** holds your personal timesheet preference: how many recent weeks open expanded in your [Personal Timesheet](Personal-Timesheet).

![User Timesheets tab with the tabs, the Default Expanded Weeks field, the Use system default checkbox, and the Save button highlighted](public/settings/settings-timesheets.png)

1. **User Configuration tabs** — the left pane with **Profile** and **Timesheets**; here **Timesheets** is the active tab.
2. **Default Expanded Weeks in Timesheet View** — how many recent weeks open expanded in your timesheet by default. The value cannot exceed 12. Here it shows **4** and is disabled because **Use system default** is ticked.
3. **Use system default** — a checkbox. When ticked, the field above is disabled and your view follows the organisation-wide default set in System Configuration. Untick it to choose your own number. For instance, Diego unticks it and sets **6** so his personal timesheet always opens with the last six weeks expanded.
4. **Save** — applies your timesheet preference. It is stored per user, so it never changes anyone else's view.

> **Note:** per-employee **working hours** (daily hours and frequency) are not configured in this modal. They live on the Employee record and are surfaced across the timesheet views. This modal only controls the preferences listed above.

### System Timesheets

The **Timesheets** tab under **System Configuration** sets organisation-wide timesheet defaults. It is shown only to System Managers and Delivery Managers, and it reads and writes the **Timesheet Settings** record shared by the whole instance.

_Screenshots omitted — System Configuration (System Timesheets, System Resource Management) is available to System Managers and Delivery Managers._

The tab is grouped into two sections:

- **Time Entry Rules**:
  - **Allow Backdated Entries** — when on, reveals three more fields:
    - **Allow backdated time entry for days limit - Employee** and **Allow backdated time entry for days limit - Manager** — day limits before which past entries are blocked. Desk labels these **Allow Backdated Entries Till (Employee)** and **Allow Backdated Entries Till (Manager)**.
    - **Backdated Entry Limit - Exempted Roles** — roles exempt from the backdated limit (**Ignored Role** in Desk).
  - **Allow Future Entries** — permits logging time on dates in the future.
  - **Allow Weekend Entries** — permits logging time on Saturdays and Sundays. For example, a System Manager turns this on so Lumina Digital staff can record occasional weekend work.
  - **Auto Expand Weeks by Default** — the organisation-wide expanded-weeks value that every user's **Use system default** falls back to.
- **Reminder Settings** — toggles and email templates for automated reminders:
  - **Send Daily Reminder** — with a **Daily Reminder Template**.
  - **Send Reminder On Approval Request** — with its template, **Approval Request Reminder Template**.
  - **Timesheet Approval Template** and **Timesheet Rejection Template** — email templates.
  - **Send Weekly Approval Reminder** — with a **Day To Send Weekly Reminder** and its template, **Weekly Approval Reminder Template**.
  - **Allowed Departments** — when daily or weekly reminders are on, restricts which departments receive them. For example, reminders can be scoped to the **Lumina Digital** department.

Select **Save** to apply changes to the whole instance.

The **PM Report API Key** used by [Reports](Reports) is set on the **Timesheet Settings** record in Desk, not in this modal. It is a password field in the record's **Report Configuration** section; to open the record, search for **Timesheet Settings** in the Desk search bar.

### System Resource Management

The **Resource Management** tab under **System Configuration** sets organisation-wide resource and allocation defaults. It is shown only to System Managers and Delivery Managers and writes to the same shared **Timesheet Settings** record.

_Screenshots omitted — System Configuration (System Timesheets, System Resource Management) is available to System Managers and Delivery Managers._

The tab has two sections:

- **Rate Display**:
  - **Default Currency** — the currency used to display employee hourly rates across the resource-management views. Rates held in another currency are converted at the current exchange rate. Lumina Digital keeps this on **USD** so every rate reads in one currency.
- **Allocation Notifications**:
  - **Send Missing Allocation Reminder** — when on, reminds reporting managers when an employee has no allocation for the upcoming week. Enabling it reveals three more fields:
    - **Remind On** — the day of the week to send.
    - **Email Template** — the reminder's email template.
    - **Designations** — only employees with these designations are checked.
  - For example, setting **Remind On** to **Monday** lets managers such as Marcus Reed catch gaps before the week starts.

Select **Save** to apply.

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

1. [Open Settings](#open-settings) as a System Manager or Delivery Manager.
2. Under **System Configuration**, select **Timesheets**.
3. Change the fields you need in **Time Entry Rules** or **Reminder Settings** (see [System Timesheets](#system-timesheets)).
4. Select **Save**.

The changes apply to the whole instance.

### Change the resource-management defaults

1. [Open Settings](#open-settings) as a System Manager or Delivery Manager.
2. Under **System Configuration**, select **Resource Management**.
3. Change the fields you need in **Rate Display** or **Allocation Notifications** (see [System Resource Management](#system-resource-management)).
4. Select **Save**.

## Roles & permissions

User Configuration is per-user and open to everyone: each user sees and changes only their own settings. System Configuration is shown only to users with the **System Manager** or **Delivery Manager** role. See [Who can see what](Roles-and-Access#who-can-see-what).
