# Project Detail

## Introduction

Project Detail is the workspace for a single project: one page with a tab for each part of it, from schedule and finances to risks, growth initiatives, notes and email. Users with the Projects User, Projects Manager, PMS Leadership or System Manager role can open it (see [Roles & Access](Roles-and-Access)); what each role can change is listed under [Roles & permissions](#roles--permissions). To open it, select **Projects** in the sidebar, then select a project in the [Projects](Projects) list.

The page has two parts that work together. A row of tabs across the top switches between different views of the project. The **About this project** sidebar on the right stays in place as a quick reference while you move between tabs.

Which tabs appear depends on how the project and your site are configured. The tab bar may include Overview, Calendar, Tracking, Reports, Risks, Growth, Notes, Email, ToDos, Feedback and RAG stats, in that order. The Reports tab, for example, appears only when report generation is enabled for the project and the site is set up for reports. This page documents the Overview, Calendar, Tracking, Risks, Growth, Notes, Email and ToDos tabs and the About sidebar, one section at a time below. The [Reports](Reports), [RAG Statistics](RAG-Statistics) and [Feedback](Feedback) tabs each have their own page and appear here only as a short summary with a link.

### Tabs on this page

- [Overview](#overview-tab) — the project brief, goals, attributes and GitHub repository connections.
- [Calendar](#calendar-tab) — milestones and touchpoints on a calendar, Gantt or list.
- [Tracking](#tracking-tab) — financial and delivery health, contracts and project rates.
- [Reports](#reports-tab) — generated project-manager reports. Appears only when report generation is enabled for the project and the site has the report service set up.
- [Risks](#risks) — the project's risk register.
- [Growth](#growth-tab) — the project's growth initiatives, from idea to outcome.
- [Notes](#notes-tab) — the project's shared notebook.
- [Email](#email-tab) — emails linked to the project, read-only.
- [ToDos](#todos-tab) — quick, assignable action items.
- [Feedback](#feedback-tab) — client and team feedback ratings.
- [RAG stats](#rag-stats-tab) — rtCamp-only; the project's Red / Amber / Green health.
- [About sidebar](#about-sidebar) — the **About this project** panel shown beside every tab.

## Overview tab

The **Overview** tab is the read-only summary of the project: its brief, its goals and its grouped attributes. Select **Edit** to switch it into edit mode, change the text and attribute fields (every field in the attribute sections becomes editable), then **Save** your changes or **Cancel** to discard them.

### What you can do

#### Read mode

Select **Overview** in the tab bar to see the project brief under **Details**, the **Key goals of the project**, and the grouped attribute sections **Specifics**, **Sourcing**, **Communication** and **Marketing**.

![Project Overview tab in read mode with the tab bar, breadcrumb, Edit button, Details and Key goals highlighted](public/project-detail/project-detail-overview.png)

1. **Overview / Calendar / Tracking / Risks / Growth / Notes / Email / ToDos / Feedback / RAG stats** — the tab bar; select a tab to switch view. RAG stats and Reports appear only when enabled (see [Tabs on this page](#tabs-on-this-page)).
2. **Projects / Lumina — Checkout Redesign** — breadcrumb showing the current project; the **Projects** link returns to the project list.
3. **Edit** — at the top right; switches the Overview tab into edit mode so its fields can be changed.
4. **Details** — the project brief or description.
5. **Key goals of the project** — the goals defined for the project (none are set here).

#### Attribute sections

Scroll down the Overview tab to reach the grouped attribute sections below the goals. They are read-only here; select **Edit** to change any of their fields.

![Overview attribute sections Specifics, Sourcing, Communication and Marketing below the goals, with Tech stack and Delivery accelerators in Specifics](public/project-detail/project-detail-overview-fields.png)

1. **Specifics** — **Priority**, **Complexity**, **Key account**, **Host**, **Tech stack** and **Delivery accelerators** (comma-separated, or — when none is set).
2. **Sourcing** — **Source**, **Primary location** and **Previous CMS**; the section and each field appear only when enabled for your site.
3. **Communication** — **Point of contact** and **Time report frequency**.
4. **Marketing** — **Testimonial contact**, plus NDA signed, Case study approved and Testimonial approval when enabled for your site.

#### Edit mode

Select **Edit** at the top right of the Overview tab to make its fields editable.

![Overview tab in edit mode with Cancel, Save, the editable Details and Key goals fields and the Tech stack selector highlighted](public/project-detail/project-detail-overview-edit.png)

1. **Cancel** — leaves edit mode and discards any unsaved changes.
2. **Save** — saves the edited fields; it stays disabled until you make a change.
3. **Details** — editable rich-text field for the project brief.
4. **Key goals of the project** — editable rich-text field for the project goals.
5. **Tech stack** — in **Specifics**, a searchable list; select one or more technologies.
   - **Delivery accelerators** — also in **Specifics**: the AI-assisted or scripted workflows the project uses. It is editable only for the Projects Manager, PMS Leadership and System Manager roles; others see it read-only.

Also in this view:

- **Attribute sections** — every attribute field becomes editable; **Save** stores them with the text fields.

#### Project repository connections

This section links the project to the GitHub repositories it lives in. When repository connections are enabled for your site, it appears at the end of the Overview tab as a small table with a **Connect repository** (+) button in its header. Changes here save straight away; they are not part of the **Edit** mode above.

Before you can connect a repository, GitHub must be connected to your site through a separate GitHub integration app, which adds the site's **GitHub Repository** records. Next PMS does not ship that app; when it isn't installed, this section is hidden. The dialog lists the GitHub repositories that app has brought into the site.

![Overview tab Project repository connections section with the connections table](public/project-detail-repos/project-detail-repos-section.png)

1. **Connect repository (+)** — the plus button in the section header; it opens the **Connect a GitHub repository** dialog.
2. **Repository name / Created on** — the column headers of the connections table, with one row per connected repository; the last column, which holds each row's menu, has no visible header.
3. **Connected repository** — one row per repository the project is linked to, showing its name and the date it was connected (here **lumina/checkout-web**, connected Sep 27, 2024). When no repositories are connected, the table shows **No repositories connected** instead.
4. **Row actions** — the per-row menu (⋯) at the end of the row. It holds one item, **Unlink repository**, which disconnects the repository from the project straight away, without asking you to confirm.

#### Connect a GitHub repository dialog

Select **Connect repository** (+) in the **Project repository connections** header to open this dialog.

![Connect a GitHub repository dialog listing repositories to add](public/project-detail-repos/project-detail-repos-dialog.png)

1. **Connect a GitHub repository** — the dialog title; search your repositories and select one to connect.
2. **Search repositories** — filters your GitHub repositories by name.
3. **Add** — connects an available repository to the project (here **analytics-dashboard**).

Not shown in the screenshot:

- **Connected** — a repository that is already connected shows a disabled **Connected** button instead of **Add**.

### How to use

#### Edit the project overview

1. Select **Edit** at the top right of the Overview tab.
2. Update the text and attribute fields.
3. Select **Save** to keep your changes, or **Cancel** to discard them.

#### Set the project's tech stack

1. Select **Edit** at the top right of the Overview tab.
2. In **Specifics**, open **Tech stack**.
3. Select each technology the project uses.
4. Select **Save**.

#### Set the project's delivery accelerators

1. Select **Edit** at the top right of the Overview tab.
2. In **Specifics**, open **Delivery accelerators**.
3. Select each accelerator the project uses.
4. Select **Save**.

![The Overview tab in edit mode with the Delivery accelerators list open, showing FE pipeline, Figma-to-FSE pipeline, Garuda and Training Videos](public/project-detail/project-detail-delivery-accelerators.png)

1. **Specifics** — the section that holds the field, next to **Host** and **Tech stack**.
2. **Delivery accelerators** — the multi-select; each choice has a checkbox.
3. **Accelerator choices** — the four starter accelerators; a disabled one no longer appears.
4. **Select All** — ticks every accelerator in the list.
5. **Cancel** and **Save** — discard or keep the changes.

#### Connect a GitHub repository

1. In the **Project repository connections** section, select **Connect repository** (+).
2. Type in **Search repositories** to find the repository.
3. Select **Add** next to the repository.

#### Disconnect a repository

1. In the **Project repository connections** section, select the row menu (⋯) at the end of the repository's row.
2. Select **Unlink repository**.

### Behaviour & states

Some Overview sections and fields are optional and appear only when your site is configured for them. Next PMS does not ship these fields itself; they come from other apps installed alongside it:

- **Sourcing** — the section (Source, Primary location, Previous CMS) is governed by site configuration, so a project may show only some of its fields, or hide the section entirely.
- **Marketing** — the NDA-signed, case-study and testimonial-approval fields are governed by site configuration.
- **Project repository connections** — the section appears only when repository connections are enabled for your site, that is, when the GitHub integration app described above is installed.

**Tech stack** is part of Next PMS:

- **Tech stack** choices come from the **Technology** list; a technology that has been disabled no longer appears.
- **Tech stack** is required for billable projects: saving a project with any billing type other than Non-Billable without one fails with **Tech Stack is required for billable projects.** Projects created with **Add project** start as Non-Billable (see [Billing Types](Billing-Types#creating-a-project)).
- A project created from a Frappe CRM deal without its own tech stack takes the deal's **Tech Stack**.

**Delivery accelerators** are also part of Next PMS:

- Choices come from the **Delivery Accelerator** list in Desk; a disabled accelerator no longer appears. The list starts with Figma-to-FSE pipeline, FE pipeline, Garuda and Training Videos.
- Projects Manager, PMS Leadership and System Manager users can add, disable and delete accelerators; a Projects User can only read them.
- It is optional, and empty by default.

## Calendar tab

The **Calendar** tab is the project's timeline of **milestones** and **touchpoints**: the dated checkpoints (a phase completion, a delivery, a client review) that mark how a project moves forward. It is the place a project manager goes to see what is due, when, and who owns it. You can view the same entries three ways (a month **Calendar** grid, a **Gantt** timeline and a plain **List**), narrow them with a type filter to milestones only, touchpoints only or both, and add new entries straight from this tab.

### What you can do

#### Calendar view

Select **Calendar** in the view toggle to see entries on a month grid, with the toolbar above it (the toolbar is shared by the Calendar and Gantt views).

![Project Calendar tab month grid with the month picker, Today controls, view toggle, type filter and the calendar grid highlighted](public/project-detail-calendar/project-detail-calendar-calendar.png)

1. **December 2026** — the month picker; selecting it opens a calendar to jump to any month.
2. **‹ Today ›** — step one month back or forward with the chevron arrows (Previous / Next), or jump the view back to the current month with **Today**.
3. **Calendar / Gantt / List** — the view toggle that switches between the three ways of viewing the same milestones and touchpoints; **Calendar** is selected here.
4. **All** — the type filter: select **All**, **Milestones** or **Touchpoints** to control which entries are shown; it is set to show **All** milestones and touchpoints here.
5. **Calendar grid** — each milestone or touchpoint on its date, with today highlighted; completed entries are struck through.

Also in this view:

- **Milestones / Touchpoints** and **Create** — below the grid (and below the Gantt timeline), the same switch and **Create** button as in the [List view](#milestones-and-touchpoints-list) sit above a table of the entries.

#### Hover card

Hover over an entry on the calendar, Gantt or list to see its summary.

![December 2026 calendar with the hover card open on the internal Internal delivery retro touchpoint, showing its title, type and the Internal label](public/project-detail-calendar/project-detail-calendar-hover.png)

1. **Internal delivery retro** — an internal touchpoint, marked with a lock icon.
2. **Hover card** — the entry's title, its type (here **Internal Meeting**) and, for internal entries, **Internal**.

Not shown in the screenshot:

- **ToDos count** — shown when ToDos are linked, for example **2 ToDos**.

#### Gantt view

Select **Gantt** in the view toggle to see the same entries plotted on a timeline.

![Project Calendar tab Gantt timeline with the view toggle, the timeline scale and a milestone bar highlighted](public/project-detail-calendar/project-detail-calendar-gantt.png)

1. **Calendar / Gantt / List** — the view toggle; **Gantt** is selected here.
2. **Timeline scale** — the days of the selected month, with today highlighted.
3. **Beta release** — a milestone, shown as a bar from its start date.

Not shown in the screenshot:

- **Touchpoint** — shown as a lightning-bolt marker on its date; this project has none in the month shown.

#### Milestones and touchpoints list

Select **List** in the view toggle to see the entries as a table you can search and add to.

![Project Calendar tab List view on the Touchpoints sub-tab with search, view toggle, sub-toggle, Create, the columns, an internal touchpoint and its actions menu highlighted](public/project-detail-calendar/project-detail-calendar-list.png)

1. **Search touchpoint** — filters the list by title (**Search milestone** on the Milestones sub-tab).
2. **Calendar / Gantt / List** — the view toggle; **List** is selected here.
3. **Milestones / Touchpoints** — switches the list between milestones and touchpoints.
4. **Create** — adds a new milestone or touchpoint, depending on which sub-tab is selected.
5. **Title / Type / Planned date / Actual date / ToDos / Owners / Watchers** — the touchpoint columns; milestones have **Start date / Planned end / Actual end** instead of the two dates. **ToDos** counts the linked ToDos (see [ToDos on milestones, touchpoints and growth initiatives](#todos-on-milestones-touchpoints-and-growth-initiatives)).
6. **Internal delivery retro** — an internal entry, marked with a lock icon.
7. **Actions menu** — **Edit**, **Mark as completed** / **Mark as incomplete**, **Follow Document** / **Unfollow Document** (to get notifications about the entry) and **Delete** (asks you to confirm; linked ToDos are kept).

#### Create or edit a milestone / touchpoint

Select **Create** in the List view to add an entry, or **Edit** in a row's actions menu to change one. The **Create milestone**, **Edit milestone**, **Create touchpoint** and **Edit touchpoint** dialogs share these fields.

![Create milestone dialog with the name, type, start date, completion date, owner and Mark as internal fields and the Create button highlighted](public/project-detail-calendar/project-detail-calendar-create.png)

1. **Milestone name** — the title (required); a touchpoint has **Touchpoint name**.
2. **Type** — the kind of entry (required, defaults to **Other**).
   - **Milestones** — offer **Contract**, **Delivery**, **Client-Requested**, **CSM**, **Invoice** and **Other**.
   - **Touchpoints** — offer **External Meeting**, **Internal Meeting**, **Follow-up**, **Check-in** and **Other**.
3. **Start date** — when the milestone begins (required; defaults to today).
4. **Completion date** — when it is due (required; defaults to today). A touchpoint has a single **Scheduled date** (required) instead.
5. **Owner** — the person responsible (required).
6. **Mark as internal** — marks the entry as internal; it then shows a lock icon.
7. **Create** — saves the entry; the edit dialogs show **Save** instead.

### How to use

#### Add a milestone or touchpoint

1. Select **List** in the view toggle.
2. Select **Milestones** or **Touchpoints**.
3. Select **Create**.
4. Enter the name, the date or dates, the **Owner** and the **Type**, and select **Mark as internal** if the entry is internal.
5. Select **Create**.

#### Mark a milestone or touchpoint as complete

1. Select **List** in the view toggle.
2. Open the actions menu at the end of the entry's row.
3. Select **Mark as completed**.

The entry's title is then struck through. Select **Mark as incomplete** in the same menu to undo it.

### Behaviour & states

- **Entry types** — the two kinds of entry are told apart by icon and colour throughout the tab: a **milestone** carries a sparkle icon on a blue pill, and a **touchpoint** carries a lightning-bolt icon on a violet pill.
- **Completed entries** — a completed entry's title is struck through.
- **Internal entries** — an entry marked as internal shows a lock icon on its calendar pill, Gantt bar and list title.
- **Type options** — the types offered in the **Type** field are managed by your administrator. Projects Manager, PMS Leadership and System Manager users can add, edit and delete them; other roles can only pick from the list (see [Roles & permissions](#roles--permissions)).
- **Who can change entries** — **Create**, **Edit**, **Mark as completed** and **Delete** are available to every role that can open the tab (**Projects User** and above).
- **Following an entry** — **Follow Document** needs your own **Send Notifications For Documents Followed By Me** setting in your user settings to be on (it is off by default). Otherwise the action shows **Turn on Send Notifications For Documents Followed By Me in your user settings in Desk, then try again.** The Administrator account can't follow entries.
- **View in the address** — the view, sub-tab and search are kept in the page link, so reloading or sharing it opens the same view.

## Tracking tab

The **Tracking** tab is the financial and delivery health view for a project, so a project manager can see at a glance whether the project is on track and on budget. At the top it gathers the project's value, projected profit and margin, task and issue progress, and hours usage, then breaks down how the project is burning through its invoices, budget and cost. Below the summary it lists the project's contracts (blocks of bought hours) and the hourly rates that apply to the work.

### What you can do

#### Top metrics

Select **Tracking** in the tab bar to see the summary cards at the top of the tab.

![Tracking tab top metrics with the profit card figures, Task completion, Hours usage and the three lifetime value cards highlighted](public/project-detail-tracking/project-detail-tracking-metrics.png)

1. **Total project value** — the project's total booked value (₹0.00 on this project), taken from its submitted sales orders, before taxes (drafts don't count). On a Time and Material project, like this one, it sits in the profit card; on other billable projects it is a card of its own, and selecting it opens those sales orders.
2. **Projected profit** — the forecast profit for the project, shown as a currency amount (₹0.00 here).
3. **Projected profit margin** — the same forecast profit shown as a percentage (**N/A** here, because the project's total value is 0).
4. **Task completion** — the share of tasks completed (0% completed here), with **Total issues created** (0), **Open issues** (0) and **Completed issues** (0).
5. **Hours usage** — **Billable hours utilised**, **Non-billable hours utilised**, **Total hours utilised** and **Total hours remaining**, logged against the project; all four read 0 h here.
   - **Total hours utilised** — the billable plus non-billable hours on the project's draft and submitted timesheets.
   - **Total hours remaining** — the project's contracted hours minus **Total hours utilised**, so it goes negative once more hours are logged than contracted. For Retainer projects the contracted hours are the hours bought across all contracts (**Total Hours Purchased**); for every other billing type, Fixed Cost included, they are the project's **Target Hours**.
6. **Lifetime value to date** — the long-term value the account has generated so far (₹0.00).
7. **Expected lifetime value** — the value the account is expected to generate (₹0.00).
8. **Lifetime value vs billed amount** — the lifetime value compared with the amount billed (₹0.00).

Also in this view:

- **Switch financial figures** — the ⋯ button at the top right of the profit card (here, next to **Total project value**). It opens a menu with **Current** and **Projected**, and a tick marks the one in use; **Projected** is the default.
  - **Projected** — the figures include the forecast cost of the remaining work.
  - **Current** — the figures use only what has been logged so far; the labels change to **Current profit** and **Current profit margin**, and on a Time and Material project **Total project value** shows the billable hours logged so far, priced at each member's rate.
- **Edit** — at the top right of the tab, shown only to **Projects Manager** and above. It customises which cards the Tracking tab shows for this project, for everyone on the project.
  - In edit mode the button reads **Done**, and **Add widgets** appears beside it.
  - The **Task completion**, **Budget burn** and **Cost burn** cards each show a remove (×) button. Removing one asks you to confirm in the **Remove widget** dialog.
  - **Add widgets** opens a dialog listing those three cards, each with **Add** or **Remove**; select **Save** to apply.

#### Burn cards

The burn cards sit below the top metrics and show how the project is using its invoices, budget and cost.

![Tracking tab burn cards Invoice burn, Budget burn and Cost burn, with the All invoices and All Timesheets links highlighted](public/project-detail-tracking/project-detail-tracking-burns.png)

1. **Invoice burn (to date)** — how much of the project value has been invoiced and paid versus invoiced but not paid, against the total project value: **Invoiced and paid**, **Invoiced but not paid** and **Total project value**, which all read **₹0.00** here.
2. **Budget burn (to date)** — the actual and forecasted budget spent against the total project budget: **Actual budget burn**, **Forecasted budget burn** and **Total project budget**, which all read **₹0.00** here.
3. **Cost burn (to date)** — the actual cost incurred and the forecasted cost to completion against the target cost: **Actual cost incurred** (₹0.00), **Forecasted cost to completion** (₹0.00) and **Target cost** (₹0.00), all ₹0.00 here.
4. **All invoices** — opens the project's sales invoices.
5. **All Timesheets** — opens the timesheets that feed the cost figures.

#### Contracts

The **Contracts** table, below the burn cards, lists the project's contracts: the blocks of hours bought for it.

![Tracking tab Contracts table with the Add contract button, the column headers, a contract row and its actions menu highlighted](public/project-detail-tracking/project-detail-tracking-contracts.png)

1. **Add contract** — the plus button opens the **Add contract** form to record a new block of bought hours.
2. **Start date / End date / Hours bought / Hours used / Hours left / Sales order / Sales invoice** — the columns of the contracts table.
3. **Contract row** — one contract (here 640 hours, Aug 3 to Dec 18, 2026); **Sales order** and **Sales invoice** stay empty when none is linked.
   - **Hours used / Hours left** — filled in only on Fixed Cost and Retainer projects, which use up the contracts' hours in table order; the last contract's **Hours left** goes negative once every contract is used up. On other billing types, such as this Time and Material project, they aren't calculated and show 0.
4. **Row actions** — the ⋯ menu with **Edit** and **Delete** (asks you to confirm).

#### Add contract form

Select the **Add contract** plus button in the Contracts table to open this form.

![Add contract form with start and end dates, hours bought, sales order, sales invoice and the Add contract button highlighted](public/project-detail-tracking/project-detail-tracking-contract-modal.png)

1. **Start date** — the contract's start date (required); it defaults to today.
2. **End date** — the contract's end date (required); it defaults to today.
3. **Hours bought** — the number of hours the contract covers (required).
4. **Sales order** — links the contract to a sales order.
5. **Sales invoice** — links the contract to a sales invoice.
6. **Add contract** — saves the contract.

#### Project rates

The **Project rates** table lists the hourly rates that apply to the work on the project.

![Tracking tab Project rates table with the Add rate button, the column headers, the flat rate and a member rate highlighted](public/project-detail-tracking/project-detail-tracking-rates.png)

1. **Add rate** — the plus button opens the **Add project rate** form to set an hourly rate.
2. **Members / Hourly rates / Valid from** — the columns of the project rates table: the flat rate that applies across the project and any member-specific hourly rates, each member rate with the date it is valid from.
3. **Flat rate** — the rate that applies across the project (₹2,500.00/h).
4. **Kenji Ito** — a member-specific rate (₹2,000.00/h, valid from Sep 7, 2026); its ⋯ menu has **Edit** and **Delete** (asks you to confirm).

#### Add project rate form

Select the **Add rate** plus button in the Project rates table to open this form.

![Add project rate form with member, hourly rate, valid-from fields and the Add rate button highlighted](public/project-detail-tracking/project-detail-tracking-rate-modal.png)

1. **Member** — the person the rate applies to (required).
2. **Hourly rate** — the rate per hour (required).
3. **Valid from** — the date the rate takes effect (required; defaults to today).
4. **Add rate** — saves the rate.

### How to use

#### Add a contract

1. In the Contracts table, select the **Add contract** plus button.
2. Enter the **Start date**, **End date** and **Hours bought**.
3. Optionally, link a **Sales order** and a **Sales invoice**.
4. Select **Add contract**.

#### Add a project rate

1. In the Project rates table, select the **Add rate** plus button.
2. Select the **Member**, then enter the **Hourly rate** and the **Valid from** date.
3. Select **Add rate**.

#### Hide or restore a Tracking card

1. Select **Edit** at the top right of the Tracking tab (Projects Manager and above).
2. To hide a card, select its remove (×) button, then select **Remove** in the **Remove widget** dialog.
3. To restore a hidden card, select **Add widgets**, select **Add** next to the card, then select **Save**.
4. Select **Done**.

The change applies to everyone who opens this project's Tracking tab.

### Behaviour & states

- On a Non-Billable project, or one with no billing type set, the profit card (**Total project value**, **Projected profit** and **Projected profit margin**) is not shown.
- A figure that doesn't apply or hasn't been set reads **N/A** rather than 0:
   - **Projected profit margin** reads **N/A** when the project's total value is 0, for example when nothing has been sold yet. **Current profit margin** reads **N/A** when the current project value is 0, for example a Time and Material project with no billable hours logged.
   - In **Invoice burn (to date)** and **Budget burn (to date)**, every figure reads **N/A** on a Non-Billable project or one with no billing type. The About sidebar's **Budget burn** still uses the project's **Estimated Cost** (see [About sidebar](#about-sidebar)).
   - **Lifetime value to date**, **Expected lifetime value** and **Lifetime value vs billed amount** read **N/A** when the value hasn't been set on the project, and always on a Non-Billable project or one with no billing type.
- **Invoice burn (to date)** shows its amounts in the project's currency, totalled from the project's submitted sales invoices.

## Reports tab

> **Note:** The Reports tab ships with Next PMS and shows only when **Enable Project Report Generation** is ticked on the project in Desk and your site is set up for reports: the Slack app installed, the report service's addresses in the site configuration, and the **PM Report API Key** in **Timesheet Settings**. Without that setup the tab is hidden.

The **Reports** tab generates a written project-manager report for this project (a compiled summary of its recent activity over a date range you choose) and keeps a list of every report generated so far, each linking to the finished document. It appears only when report generation is enabled for the project and the site is set up for reports.

See [Reports](Reports) for the full reference.

## Risks

The **Risks** tab is the project's risk register: a running log of the things that could derail delivery, each recorded with a category, a plain-language summary, an owner, a severity level and a status. Risks are grouped by whether they are still open or have already been mitigated, and you can filter the register by owner, status and level and re-sort it. Anyone who can open the tab can read the register and open a risk to see its full detail and its history of updates. What you can change depends on your role (see Behaviour & states below).

### What you can do

#### Toolbar and register

Select **Risks** in the tab bar to see the register with its toolbar above it.

![Risks tab register with the Create button, the four filters, Filter and Sort, the Open Risk group header, its columns and a risk row highlighted](public/project-detail-risks/project-detail-risks-list.png)

1. **Create** — opens the **Create risk** form to log a new risk.
2. **Risk owner / Owner / Status / Risk level** — the register filters, one per field.
   - **Risk owner** — filters by the member assigned as the risk's owner.
   - **Owner** — filters by the person who logged the risk.
   - **Status** — filters by status (To-do, In Progress, Escalated, Blocked or Mitigated).
   - **Risk level** — filters by severity (Low, Medium or High).
3. **Filter / Sort** — open advanced filters to narrow the register further, or change the order in which risks are listed. Sort by **Last updated on**, **Created on**, **Status**, **Risk category** or **Risk level**.
4. **Open Risk** — the group of risks that are still open, with a count; a **Mitigated Risk** group sits below it. The register is split into these two groups, and each shows a count and can be collapsed.
5. **Risk category / Risk Summary / Risk owner / Risk level / Status / Created on** — the columns of the register; the **Mitigated Risk** group shows **Mitigated on** as well.
   - **Risk category** — the kind of risk (for example Client, Design, Technical or Internal Team).
   - **Risk Summary** — a short description of the risk.
   - **Risk owner** — the project member who owns it.
   - **Risk level** — its severity (Low, Medium or High).
   - **Status** — its current state (To-do, In Progress, Escalated, Blocked or Mitigated).
   - **Created on** — when the risk was logged; shown in both groups. The system sets it.
   - **Mitigated on** — when the risk was mitigated; shown only in the **Mitigated Risk** group. The system sets it.
6. **Risk row** — one risk; its ⋯ menu holds **Edit** and **Delete** when you're allowed to use them. Follow a risk from its detail view.

The dates show most clearly with one open and one mitigated risk:

![The Risks tab with one open risk and one mitigated risk, showing the Created on column in both groups and the Mitigated on column in the Mitigated Risk group](public/project-detail-risks/project-detail-risks-dates.png)

1. **Created on** — in the **Open Risk** group, the day the risk was logged.
2. **Created on** and **Mitigated on** — in the **Mitigated Risk** group, the day it was logged and the day it was mitigated.

#### Create risk

Select **Create** in the Risks toolbar to open this form.

![Create risk dialog with category, level, status, owner, summary and mitigation fields and the Create button highlighted](public/project-detail-risks/project-detail-risks-create.png)

1. **Risk category** — the kind of risk being logged (Select category).
2. **Risk level** — **Low risk**, **Medium risk** or **High risk** (required).
3. **Status** — the starting status: To-do, In Progress, Escalated, Blocked or Mitigated (required).
4. **Risk owner** — the person who will own the risk (Select risk owner); for a new risk it defaults to the project's Project Manager.
5. **Summary** — a description of what the risk is (Describe the risk...).
6. **Mitigation plan** — how the risk will be reduced or handled (Describe the mitigation plan...).
7. **Create** — saves the new risk.

#### Edit risk

Select **Edit** in a risk's actions menu to open this form. It is the Create risk form re-titled **Edit risk** with a **Save** button, but **Risk level** and **Status** are locked: you move those forward over time by posting risk updates, not by editing the risk directly.

![Edit risk modal with the title, the disabled Risk level and Status fields, the update banner and Save highlighted](public/project-detail-risk-edit/project-detail-risk-edit-modal.png)

1. **Edit risk** — the form title; **Risk category**, **Risk owner**, **Summary** and **Mitigation plan** stay editable.
2. **Risk level** — shown disabled; the current level (**Low risk**) is displayed but cannot be changed from this form.
3. **Status** — shown disabled; the current status (**To-do**) is displayed but cannot be changed from this form.
4. **To change status or risk level, add a new risk update instead.** — the banner explaining that Risk level and Status are moved forward by posting risk updates, not by editing the risk directly.
5. **Save** — saves the edited fields.

#### Add update / Edit update

Select the plus beside **Updates** in the risk detail to open the **Add update** form, or **Edit** in an update's actions menu to open the same form titled **Edit update**.

| Control | Description |
| --- | --- |
| **Status** | The status recorded on this update (defaults to the risk's current status). |
| **Risk level** | The severity recorded on this update (defaults to the risk's current level). |
| **Note** | What the update says (required). |
| **Add update / Save update** | Saves the update. Editing an existing update opens the same form titled **Edit update** with a **Save update** button. |

#### Risk detail

Select a risk in the register to open its detail view, with its documents and its log of updates.

![Risk detail view with the header, the summary and mitigation plan, the documents section, the Updates heading and an update entry highlighted](public/project-detail-risks/project-detail-risks-detail.png)

1. **Risk header** — the back arrow, title, level, risk owner, owner (who logged the risk), status, a **Created** date chip, a **Mitigated** date chip once the risk is mitigated, and the actions menu (⋯). Hover over a chip to see the full date and time.
   - **Actions menu** — **Edit** / **Delete** / **Follow** / **Unfollow**, each shown according to your permissions. Its **Edit** opens the **Edit risk** form (see [Edit risk](#edit-risk) above), where Risk level and Status are locked; a banner explains that to change them you add a risk update instead.
2. **Mitigation plan** — the risk's summary, then its mitigation plan.
3. **Additional documents** — attached files, or **No documents attached.** The plus to attach one appears only if you may edit the risk. Files are private and open in a new tab.
4. **Updates** — the risk's running log; each update records the status and level at that point in time and its author. The plus at the right posts a new update, and appears only if you may edit the risk.
5. **Update entry** — the author, time, recorded status and level, and the note. Its ⋯ menu (**Edit** / **Delete**) appears only on your own updates (any update for a System Manager), and only if you may edit the risk.

A mitigated risk shows both dates in its header:

![A mitigated risk's detail view with the Created and Mitigated date chips highlighted](public/project-detail-risks/project-detail-risk-detail-dates.png)

1. **Created** — the date chip for when the risk was logged.
2. **Mitigated** — the date chip for when it was mitigated; hover over either chip to see the full date and time.

Not shown in the screenshot:

- **Followers** — a header badge that appears once someone follows the risk.

### How to use

#### Log a new risk

1. Select **Create** in the Risks toolbar.
2. Select the **Risk level** and **Status**, and fill in the **Risk category**, **Risk owner**, **Summary** and **Mitigation plan**.
3. Select **Create**.

#### Change a risk's status or level

1. Select the risk in the register to open its detail view.
2. Select the plus beside **Updates**.
3. Select the new **Status** and **Risk level**, and type a **Note**.
4. Select **Add update**.

### Behaviour & states

What you can change depends on your role:

- **Create** and editing any risk need **Projects User** or above; deleting a risk needs **Projects Manager**, **PMS Leadership** or **System Manager**.
- Attaching documents and posting updates need permission to edit the risk. Only an update's author or a System Manager can edit or delete it.
- **Status and level follow the newest update** — the risk shows the status and risk level set by its newest update that has one; a note-only update changes neither. If you delete that update, the risk reads its status and level from the newest remaining update; when that update is note-only, the deleted update's status and level stay.
- **Created and Mitigated dates** — both are read-only and set by the system. The mitigated date is the time of the update that set the status to **Mitigated**; later **Mitigated** updates don't move it. If the risk is reopened with another status, the date is cleared, and mitigating it again sets a new date.

## Growth tab

The **Growth** tab tracks the project's growth initiatives, such as an upsell or a renewal, from idea to outcome.

### What you can do

#### Growth toolbar and register

Select **Growth** in the tab bar to see the register.

![Growth tab register with the Create button, the owner, status and category filters, Sort, the open group header, its columns and an initiative row highlighted](public/project-detail-growth/project-detail-growth-list.png)

1. **Create** — opens the **Create growth initiative** form.
2. **Activity owner / Ideation owner** — filter by the person in that role.
3. **Status / Category** — filter by status or category.
4. **Sort** — changes the order; the most recently updated initiatives come first by default.
5. **Open Growth Initiatives** — open initiatives, with a count; **Closed Growth Initiatives** sits below.
6. **Activity / Category / Priority for Client / Status / Owner / Last Updated Date** — the columns; **Owner** is the activity owner.
7. **Growth initiative row** — select it to open the initiative; its ⋯ menu holds **Edit** and **Delete** when you're allowed to use them.

Also in this view:

- **Closed Growth Initiatives** — shows each initiative's **Closed Status**, such as **Won**, **Lost** or **Not Pursued**.

#### Create growth initiative

Select **Create** in the Growth toolbar to open this form.

![Create growth initiative form with Status set to Closed, so the Closed status field is shown, and the fields down to Desired outcome and the Save buttons highlighted](public/project-detail-growth/project-detail-growth-create.png)

1. **Activity** — the initiative's name (required).
2. **Category** — the kind of initiative, such as Upsell.
3. **Description** — what the initiative is about.
4. **Priority for Client** — **Low**, **Medium** or **High**.
5. **Status** — the starting status (required).
6. **Closed status** — **Won**, **Lost** or **Not Pursued**; appears, and is required, when the status closes the initiative (by default **Closed**).
7. **Desired outcome / ROI** — what the initiative should achieve.
8. **Save and create another / Save** — **Save** creates the initiative; **Save and create another** also clears the form for the next one.

Not shown in the screenshot (further down the form):

- **Ideation date** — when the idea came up (required; defaults to today).
- **Activity owner** — who drives the initiative; they are notified when assigned.
- **Ideation owner** — who had the idea.
- **Billable outcome** — the expected billable value in the project's currency (zero or more).

#### Edit growth initiative

Select **Edit** in an initiative's actions menu to open this form.

![Edit growth initiative form with the title, the disabled Priority for Client, Status and Billable outcome fields, the update banner and Save highlighted](public/project-detail-growth/project-detail-growth-edit.png)

1. **Edit growth initiative** — the form title; the other fields stay editable.
2. **Priority for Client / Status / Closed status / Billable outcome** — locked; change them by posting an update.
3. **To change status, priority or billable outcome, add a new update instead.** — the banner explaining the locked fields.
4. **Save** — saves your changes.

#### Growth initiative detail

Select an initiative in the register to open its detail view.

![Upper part of a growth initiative's detail view with the header pills, description, desired outcome, additional documents and action items highlighted](public/project-detail-growth/project-detail-growth-detail.png)

1. **Initiative header** — the activity, priority, owners, status and actions menu (**Follow** / **Unfollow**, **Edit**, **Delete**).
2. **Description** — the description, or **No description provided.**
3. **Desired outcome / ROI** — the intended outcome, or **No desired outcome provided.**
4. **Additional documents** — attached files, or **No documents attached.** The plus attaches one if you may edit the initiative.
5. **Action items** — linked ToDos, or **No action items yet.** The plus opens the [Add ToDo dialog](#add-todo-dialog) linked to the initiative.

Not shown in the screenshot:

- **Followers** — a header badge that appears once someone follows the initiative.

Further down the detail view:

![Lower part of a growth initiative's detail view with Details, the Updates heading, an update entry with its actions menu and the Activity history highlighted](public/project-detail-growth/project-detail-growth-detail-log.png)

1. **Details** — **Category**, **Ideation date**, **Billable outcome** and **Last updated**.
2. **Updates** — the update log, newest first, or **No updates yet.** The plus posts an update.
3. **Update entry** — the author, time, recorded values and note; its ⋯ menu (**Edit** / **Delete**) appears on your own updates (any update for a System Manager).
4. **Activity** — the change history: **No activity yet.** when empty, or **Could not load activity.** if it fails.

#### Add or edit a growth update

Select the plus beside **Updates**, or **Edit** in an update's actions menu.

![Add update form for a growth initiative with Status, Priority for Client, Billable outcome, Note and the Add update button highlighted](public/project-detail-growth/project-detail-growth-add-update.png)

1. **Status** — the new status; defaults to the current one.
2. **Priority for Client** — the new priority; defaults to the current one.
3. **Billable outcome** — the new billable value (zero or more).
4. **Note** — what the update says (required).
5. **Add update / Save update** — saves the update (**Save update** when editing).

Not shown in the screenshot:

- **Closed status** — appears, and is required, when the status closes the initiative.

### How to use

#### Log a growth initiative

1. Select **Create** in the Growth toolbar.
2. Type the **Activity** and select a **Status**.
3. If the status closes the initiative, such as **Closed**, select a **Closed status**.
4. Fill in any other fields you need.
5. Select **Save**.

#### Move an initiative forward or close it

1. Select the initiative in the register.
2. Select the plus beside **Updates**.
3. Change the **Status**, **Priority for Client** or **Billable outcome**. To close it, select **Closed** and a **Closed status**.
4. Type a **Note**.
5. Select **Add update**.

A closed initiative moves to **Closed Growth Initiatives**.

### Behaviour & states

- **Updates drive the initiative** — it shows the status, closed status, priority and billable outcome of its newest update.
- **Validation** — saving is refused with **Please enter an activity.**, **Please select a status.**, **Please select a closed status.**, **Please pick an ideation date.** or **Billable outcome must be zero or greater.**; an update without a note shows **Note is required.**
- **Following** — needs **Send Notifications For Documents Followed By Me** on in your user settings, or it shows **Document follow is not enabled for current user.**
- **Notifications** — a status change alerts the followers, and a new activity owner gets an alert and an email (see [Notifications](Navigation-and-Layout#notifications)).
- **Deleting** — asks you to confirm and can't be undone; linked ToDos are kept.
- **Empty and error states** — **No growth initiatives found**, **Could not load growth initiatives.**, **Growth initiative not found.** and **Could not load growth initiative.**
- **Statuses and categories** — managed in Desk by the System Manager, Projects Manager and PMS Leadership roles.

## Notes tab

The **Notes** tab is a shared notebook attached to the project, where the team keeps meeting minutes, status updates, checklists and reference material alongside the work itself. Every note is shown as a card in a grid, stamped with its author and how long ago it was written. Users with the Projects User, Projects Manager, PMS Leadership or System Manager role can read the notes and add their own: writing from scratch, starting from a saved template, or saving a note as a new template for others to reuse. Notes support rich text (headings, bullet and numbered lists, code blocks and tick-box checklists), and important notes can be pinned so they stay at the top of the grid.

### What you can do

#### Notes grid and toolbar

Select **Notes** in the tab bar to see the project's notes as a grid of cards, with search and filter controls above it.

![Notes tab grid on the project detail page with the Create button, search fields, author filter, a note card and the Subscribe button](public/project-detail-notes/project-detail-notes-grid.png)

1. **Create** — opens the create menu, which offers three ways to start.
   - **New from template** — starts a note pre-filled from a saved template.
   - **New blank note** — opens an empty note editor.
   - **Create template** — builds a reusable template.
2. **Search title** — filters the grid by words in a note's title.
3. **Search description** — filters the grid by words in a note's body.
4. **Select Author** — shows only notes written by the chosen author.
5. **Note card** — a note shown with its title, body or checklist preview, the author's avatar, and how long ago it was written. Select a card to open it.
   - **Card menu** — the three-dots button; holds **Edit**, **Pin** / **Unpin**, **Export** and (on your own notes) **Delete**.
6. **Subscribe** — to the left of **Create**; alerts you to new notes on this project; see [Subscribe to new notes](#subscribe-to-new-notes).

Not shown in the screenshot:

- **Unpin note** — shown on pinned cards; none of the notes here is pinned.
- **Empty state** — when the project has no notes (or none match your filters), the grid shows **No notes found**.

#### Subscribe to new notes

Select **Subscribe**, to the left of **Create**, to get an alert and an email for each new note on this project.

![Notes tab header with the Subscribe button and its bell icon to the left of Create, not yet subscribed](public/project-detail-notes/project-detail-notes-subscribe.png)

1. **Subscribe** — turns on the alerts; **Subscribed to project notes** confirms it and the button changes to **Unsubscribe**.

Not shown in the screenshot:

- **Unsubscribe** — stops the alerts; **Unsubscribed from project notes** confirms it.
- **Subscribed** — shown greyed out to the project's Account Manager, who is alerted about every new note anyway.

#### Blank note editor

Select **Create**, then **New blank note**, to open this full-page editor.

![Blank note editor opened from Create then New blank note, with Save note, the title field and the body highlighted](public/project-detail-notes/project-detail-notes-editor.png)

1. **Save note** — saves the note to the project; disabled until the note has content.
2. **Add note title** — the note's title.
3. **Type a note description...** — the rich-text body, supporting headings, lists, code blocks and checklists.

#### Add Template dialog

Select **Create**, then **New from template**, to open this dialog and pick a template to start from.

![Add Template dialog opened from Create then New from template, with the search, the category filter, a template, its edit and delete buttons and Use template highlighted](public/project-detail-notes/project-detail-notes-template.png)

1. **Search template** — filters the template list by name.
2. **All categories** — the category filter; it reads **All categories** until you pick one.
3. **Lumina weekly delivery u…** — a saved template (its name is cut short here) with its description and its **Delivery updates** category; select it to use it.
4. **Edit / Delete** — edit or delete that template.
5. **Use template** — opens a new note pre-filled from the selected template; disabled until a template is selected.

Not shown in the screenshot:

- **No templates found** — shown when no template matches or none has been saved.

#### Template editor

Select **Create**, then **Create template**, to open the same full-page editor as a blank note, but in template mode. The title field reads **Add template title** and the primary button is **Save template** instead of **Save note**. The button stays disabled until the template has both a title and a body. Saving opens a small **Save template** dialog where you give the template a name and category before it is stored for others to reuse.

#### Note detail

Select a note card to open the note's read view. It has a header with a back arrow, the author's avatar and name, a "last updated" timestamp and the same per-note menu (**Edit** / **Pin** / **Export** / **Delete**) described above. Below the header is the note's rendered content, and below that a **Comments** panel.

![Note read view with the back arrow, the note header, the note actions, the note content, the Comments heading and the comment box highlighted](public/project-detail-note-detail/project-detail-note-detail-read.png)

1. **Back** — returns to the notes grid.
2. **Note header** — the author's avatar and the last-updated time (**last updated 2 months ago** here).
3. **Note actions** — the ⋯ menu: **Edit**, **Pin** / **Unpin**, **Export** and, on your own notes, **Delete**.
4. **Note content** — the note's title and rich-text content.
5. **Comments** — the threaded discussion panel attached to the note, where the team posts comments, replies and @-mentions each other.
6. **Type a comment** — the comment box; **Post** appears once you select it, and **@** mentions a teammate.

Not shown in the screenshot:

- **Unpin note** — on a pinned note, a button beside the ⋯ menu that unpins it.
- **Comment** — a comment with its author, time and **Reply**; replies are threaded. You can edit or delete only your own comments; an Administrator can edit or delete any.

### How to use

#### Write a note

1. Select **Create**.
2. Select **New blank note**, or select **New from template**, select a template, then select **Use template**.
3. Type a title in **Add note title** and the body in **Type a note description...**.
4. Select **Save note**.

#### Create a template

1. Select **Create**, then **Create template**.
2. Type the template's title and body.
3. Select **Save template**.
4. In the **Save template** dialog, give the template a name and category, and save it.

#### Get alerts for new notes

1. Open the project's **Notes** tab.
2. Select **Subscribe**.

### Behaviour & states

- **Who can use the tab** — the Projects User, Projects Manager, PMS Leadership and System Manager roles. Adding a note also needs permission to change the project, and subscribing needs read access to it.
- **Edit and Pin** — work on any note, not just your own.
- **Delete** — only the note's author (or an Administrator) can delete a note.
- **Templates** — any Projects User, Projects Manager, PMS Leadership or System Manager can edit or delete a saved template.
- **New-note alerts** — publishing a note sends a **New project note** alert and an email with a **View note** link to everyone subscribed and to the project's Account Manager; the author isn't alerted.
- **Only new notes** — **Save note** publishes straight away. Editing a published note doesn't alert again, and subscribing doesn't bring alerts for earlier notes.
- **Where alerts appear** — in the [notifications tray](Navigation-and-Layout#notifications).

## Email tab

The **Email** tab is a read-only view of the emails linked to the project: the emails logged against the project in Frappe, plus its linked Gmail threads when the Frappe Gmail Thread app is installed (see [Integrations](Integrations)). It gives everyone on the project a shared record of the client and team correspondence without leaving Next PMS. Each email shows who sent it, its subject, the recipient and when it was sent.

### What you can do

#### Email list

Select **Email** in the tab bar to see the emails linked to the project.

![Email tab empty state showing the "No emails found." message, with the Email tab highlighted](public/project-detail-email/project-detail-email-list.png)

1. **Email** — the tab, selected in the tab bar.
2. **No emails found.** — the empty state shown when no emails are linked to the project; emails logged against the project appear here, along with its Gmail threads when the Frappe Gmail Thread app is installed.

Not shown in the screenshot:

- **Email card** — once emails are linked, each message is a card with the parts below; select a collapsed card to expand it and read the full email.
- **Sender and address** — the name and email address of the person who sent the message.
- **Subject** — the email's subject line.
- **To:** — the recipient of the message.
- **CC: / BCC:** — the carbon-copy and blind-carbon-copy recipients, shown beside the **To:** line when the message has any.
- **Sent** — a badge marking a message sent from the project, with the date shown beside it.
- **Message body** — the rendered content of the opened email, including inline items such as calendar invites and any attachments.

### Behaviour & states

- **Read-only** — nothing here can be composed, edited or sent; the tab only displays messages that have already been exchanged.
- **Opened message** — the most recent message is opened by default so its full content is visible; the rest are listed below and expand when selected.
- **Empty state** — when no emails are linked to the project, the tab shows a **No emails found.** message in place of the list.

## ToDos tab

The **ToDos** tab is a lightweight checklist for the project: quick, assignable action items that sit next to the work without needing a full task. Each ToDo has an assignee, a status and a priority, and can be linked to a milestone, touchpoint or growth initiative. Anyone who can open the project sees all of its ToDos and can add, edit, close and delete them.

### What you can do

#### ToDo list

Select **ToDos** in the tab bar to see the project's ToDos, including those created by or assigned to other people. The list shows the 500 newest.

![ToDos tab list with the New ToDo button, a ToDo row, a linked milestone, the status tooltip on a status circle and the actions menu highlighted](public/project-detail-todos/project-detail-todos-list.png)

1. **New ToDo** — opens the **Add ToDo** dialog.
2. **ToDo row** — the heading (the title, or the first line of the description when the optional ToDo fields are off), assignee, priority, and start and due dates (shown only when those optional fields are enabled, as here).
3. **Beta release** — the linked milestone, touchpoint or growth initiative; select it to open that record.
4. **Status: Open. Select to close it.** — the tooltip on the status circle; select the circle to close the ToDo, or **Reopen** to set it back to **Open**. The circle is empty for **Open**, dashed for **Backlog**, half-filled for **In Progress** and ticked for **Closed**.
5. **ToDo actions** — the ⋯ menu.
   - **Edit** — opens the **Edit ToDo** dialog.
   - **Unlink** — removes the link after you confirm, keeping the ToDo; enabled only if you can edit the linked record, otherwise shown disabled with a tooltip.
   - **Delete** — deletes the ToDo after you confirm.

#### Add ToDo dialog

Select **New ToDo** to open this dialog.

![Add ToDo dialog opened from the New ToDo button, with the title, Description, Status, Assignee, Start, End, Priority, the link field and Create highlighted](public/project-detail-todos/project-detail-todos-create.png)

1. **Add ToDo** — the dialog title; **Edit ToDo** when editing.
2. **Description** — the ToDo's text.
3. **Open** — the status: **Open** (default), **Backlog**, **In Progress**, **Closed** or **Cancelled**.
4. **Assignee** — who the ToDo is for; defaults to you.
5. **Medium** — the priority: **Low**, **Medium** (default) or **High**.
6. **Link to milestone, touchpoint or growth initiative** — links the ToDo to a project record you can edit; clear it to unlink. Prefilled when opened from a record, locked if you can't edit the linked record, and hidden when there are no records.
7. **Create** — saves the ToDo; **Edit ToDo** shows **Save** instead.
8. **Title** — the ToDo's title (required); shown only when the optional ToDo date fields are enabled.
9. **Start** — the start date-time; shown only when the optional ToDo date fields are enabled.
10. **End** — the due date-time; shown only when the optional ToDo date fields are enabled, and it must be on or after **Start**.

#### ToDos on milestones, touchpoints and growth initiatives

ToDos linked to a milestone or touchpoint also appear in the Calendar tab's list, and those linked to a growth initiative appear in its detail view.

![Calendar tab List view of milestones with the ToDos count and the ToDos panel open on Checkout beta highlighted](public/project-detail-todos/project-detail-todos-calendar.png)

1. **ToDos** — the count of linked ToDos (1 here) in the [Milestones and touchpoints list](#milestones-and-touchpoints-list); hover over it to open the ToDos panel.
2. **ToDos · Checkout beta** — the panel title.
3. **+** — adds another ToDo linked to the entry, if you can edit it.
4. **ToDo row** — a linked ToDo with its assignee, priority, status circle and actions menu.

Not shown in the screenshot:

- **+** in the **ToDos** column — adds a ToDo to an entry that has none; shown only if you can edit the entry, otherwise the cell shows **—**.
- **Action items** — a [growth initiative's detail view](#growth-initiative-detail) lists its linked ToDos the same way.

### How to use

#### Add a ToDo

1. Select **New ToDo**.
2. Fill in the ToDo's fields, and change the **Assignee**, **Status** or **Priority** if the defaults don't fit.
3. Select **Create**.

#### Link a ToDo to a milestone, touchpoint or growth initiative

1. Select **Edit** in the ToDo's **ToDo actions** menu.
2. Select the record in **Link to milestone, touchpoint or growth initiative**.
3. Select **Save**.

#### Close or reopen a ToDo

1. Find the ToDo in the list.
2. Select the status circle at the end of its row: it closes an open ToDo, and **Reopen** reopens it.

### Behaviour & states

- **Date fields on** — when your site has optional ToDo date fields enabled, a ToDo also carries a **Title** and **Start** and **End** dates.
- **Date fields off** — a ToDo has no title or dates of its own, and its heading is taken from the first line of its description.
- **Empty state** — when a project has no ToDos yet, the tab shows the message **No ToDos yet for this project.**
- **Everyone's ToDos** — the list holds the project's ToDos, up to the 500 newest, whoever created them or is assigned to them. ToDo access in Desk is unchanged.
- **One link per ToDo** — a ToDo links to one record in its own project; linking it elsewhere moves it. Closing a ToDo doesn't complete its milestone or touchpoint.
- **Deleting a linked record** — keeps its ToDos; the confirmation says **Its linked ToDos will not be deleted.**
- **Counts** — the Calendar tab's ToDo counts and panels include every ToDo linked to that entry, whoever it is assigned to.

## Feedback tab

The **Feedback** tab shows how the client rates the engagement over time and how they have rated the individual team members on their account, split across a **Client feedback** view and a **Team feedback** view. The ratings are read-only. The tab is always shown.

See [Feedback](Feedback) for the full reference.

## RAG stats tab

> **Note:** RAG stats is an internal, rtCamp-only tab. It is not part of the standard Next PMS install.

The **RAG stats** tab surfaces the project's **Red / Amber / Green** health, together with the status triggers behind it, the history of triggers that have since cleared, and a team comment thread. The status isn't set by hand: the rtCamp RAG integration computes it from those triggers (the worst trigger wins) and refreshes it weekly and when related records change. The tab is provided by the rtCamp RAG integration and appears only when that integration is installed on your site.

See [RAG Statistics](RAG-Statistics) for the full reference.

## About sidebar

The **About this project** sidebar is a fixed reference panel shown on the right of every tab. It gives you the project's summary, core details, links, budget and hours progress, and its people at a glance, and lets you manage who works on the project. Each part is a collapsible section.

### What you can do

#### Project summary, details and team

The upper sections of the sidebar hold the project's summary, details, links, progress and members. The screenshot shows a project with no budget or target hours set.

![About this project sidebar with Summary, Project details, Links, Budget burn reading Budget not set, Progress reading Target not set, and Members highlighted](public/project-detail/project-detail-about.png)

1. **Summary** — a short, one-line description of the project (empty on this project).
2. **Project details** — the core fields: Financial company, Project name, Customer, Project status and Current phase; the arrow button (**Open in Desk**) opens the full project record in Desk.
   - **Financial company** — the project's billing company; blank when the project has none set.
   - **Project name** — the coloured dot after the name shows the project's health status.
3. **Links** — shortcut icons to the project's external links, such as Project website, Drive folder, Slack channel and GitHub repository (none are set on this project).
4. **Budget burn** — amount spent so far against the total project budget.
   - On a billable project the budget is its sales order value; on a Non-Billable project, or one with no billing type, it is the project's **Estimated Cost**.
   - When no budget is set, the budget figure reads **Budget not set**. Hover over it to see why: **No submitted Sales Order is linked to this project** or **Estimated Cost is not set on this project**.
5. **Progress (hours)** — hours logged against the project's target: its **Total Hours Purchased** on a Retainer project, or its **Target Hours** on any other billing type.
   - When that target isn't set, the target figure reads **Target not set**. Hover over it to see which field is missing: **Total Hours Purchased is not set on this project** or **Target Hours is not set on this project**.
6. **Members** — the project manager, lead engineer and team.
   - **Project Manager** and **Lead Engineer** — selectors that set those two roles on the project (both read **N/A** here).
     - Under a selector, an amber line reads **Needs the {role} role to approve this project's timesheets.** when the manager already saved in that field lacks the role that qualifies them. The line reflects the saved manager, not the person you are picking now; picking someone without the role is refused when you save.
   - **Team members** — the list of the project's team; when the project is shared with the whole organisation, its heading shows an **Everyone** badge.
   - **Add member** (+) — opens the **Add members** dialog, which also removes members.

#### Customers

The **Customers** section, at the bottom of the sidebar, lists the client-side contacts for the project.

![Customers section of the About sidebar with a contact row and the Add customer button highlighted](public/project-detail/project-detail-about-customers.png)

1. **Customers** — one row per client-side contact; the ↗ arrow opens the contact record.
2. **Add customer** — adds a customer contact to the project; the + button opens the **Add customers** dialog, which also lets you remove an existing customer.

### How to use

#### Set the Project Manager or Lead Engineer

1. In the **Members** section, select the **Project Manager** or **Lead Engineer** selector.
2. Select the person.

#### Add or remove members or customers

1. Select **Add member** (+) in **Members**, or **Add customer** (+) in **Customers**.
2. In the **Add members** or **Add customers** dialog, add a person, or remove an existing member or customer.

### Behaviour & states

- **Protected members** — the Project Manager, Lead Engineer and billing-team members cannot be removed from the **Add members** dialog (a tooltip explains why), and those people cannot be assigned as an ordinary member. Billing-team members are the people with a member-specific rate in the [Project rates](#project-rates) table of a Time and Material project.
- **Everyone badge** — when the project is shared with the whole organisation, the **Team members** heading carries an **Everyone** badge, with the tooltip **Shared with everyone in the organization**.

## Roles & permissions

Users with the Projects User, Projects Manager, PMS Leadership or System Manager role can open Project Detail. Tabs are not filtered by role, but some tabs depend on your site's setup (see [Tabs on this page](#tabs-on-this-page)). What you can do inside each tab depends on your role:

- **Overview and About sidebar** — editing the Overview, connecting or unlinking repositories, the Project Manager and Lead Engineer selectors, and adding or removing members and customers work for the Projects User, Projects Manager, PMS Leadership and System Manager roles; the selectors list only people who hold Projects User or System Manager. Managing the **Technology** list, and editing **Delivery accelerators** and the project currency in **Overview → Specifics**, is limited to the Projects Manager, PMS Leadership and System Manager roles.
- **Calendar** — everyone who can open the page can view it. Creating, editing, completing and deleting entries work for the Projects User, Projects Manager, PMS Leadership and System Manager roles. Following an entry needs your own document-follow setting turned on (see [Calendar tab](#calendar-tab)). Projects Manager, PMS Leadership and System Manager users can manage the entry types.
- **Tracking** — Projects User, Projects Manager, PMS Leadership and System Manager users can view it; the **Cost burn** and **Invoice burn** cards are shown to Projects Manager and above only. Adding, editing or deleting contracts and project rates, and customising the cards with **Edit**, need Projects Manager or above.
- **Reports** — generating a report needs Projects Manager or above.
- **Risks** — Projects User and above can create and edit any risk; deleting a risk needs Projects Manager, PMS Leadership or System Manager. See [Risks tab](#risks) for the full rules on risks and updates.
- **Growth** — everyone who can open the page can view it. A **Projects User** can create an initiative but can edit it only when they are its **Activity owner**, and can't reassign it; **Projects Manager**, **PMS Leadership** and **System Manager** can edit or delete any initiative. See [Growth tab](#growth-tab).
- **Notes** — Projects User, Projects Manager, PMS Leadership and System Manager; deleting a note is limited to its author. The same roles can subscribe to new notes on any project they can read.
- **Email** — read-only for the Projects User, Projects Manager, PMS Leadership and System Manager roles.
- **ToDos** — everyone who can open the project sees all of its ToDos (the 500 newest) and can add, edit, close and delete them. Linking a ToDo to a milestone, touchpoint or growth initiative, or unlinking it, needs permission to edit that record.
- **Feedback** — Projects User, Projects Manager, PMS Leadership and System Manager users can view it; you can edit or delete only your own comments, and the Administrator can edit or delete any.
- **RAG stats** — anyone who can read the project can view it; commenting needs permission to change the project.

For the role model across Next PMS, see [Who can see what](Roles-and-Access#who-can-see-what).
