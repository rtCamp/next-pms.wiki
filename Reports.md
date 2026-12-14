# Reports

> **Needs a report service.** The Reports tab ships with Next PMS and shows on a project only when **Enable Project Report Generation** is ticked in Desk and your site is set up for reports: the Slack app installed, the report service's addresses in the site configuration, and the **PM Report API Key** in **Timesheet Settings**. Without that setup the tab is hidden.

## Introduction

**Reports** is a per-project tab on the [Project Detail](Project-Detail) page that generates a written project-manager report for that single project: a compiled summary of the project's recent activity over a date range you choose. The tab appears only on projects where report generation has been turned on (see [Turn on report generation for a project](#turn-on-report-generation-for-a-project)); anyone who can see the tab can view the project's report history, and generating a report requires the **Projects Manager**, **PMS Leadership** or **System Manager** role (see [Roles & permissions](#roles--permissions)). To find it, open a project from [Projects](Projects) and select the **Reports** tab; it also keeps a list of every report generated so far, each linking out to the finished document.

Generating a report does not build the document inside Next PMS. The app gathers a set of inputs about the project and hands them to an external report service, which produces the report as a Google Docs document and returns a link. Because that service produces the document's internal layout, its exact headings and structure are not defined in the app and are not documented here. What this page describes is the inputs the report is compiled from and how you trigger and retrieve it.

## What you can do

The tab has two parts: a **Report Configuration** form at the top, where you set the report's inputs, and a **Project Reports** table below it, which lists the reports generated so far.

![Reports tab with the configuration form fields, the Generate button, and the Project Reports history table highlighted](public/reports/reports-overview.png)

1. **Report Duration** — the date range the report covers, set with a date-range picker. Presets cover **Last Week**, **Last 15 Days** and **Last Month**, and you cannot pick a range that ends after today.
2. **Slack Channel** — the project's Slack channel. Select the pencil to edit, search for a channel, then confirm or cancel. It reads **Not set** until one is chosen (here **lumina-fleet**), and a channel must be set before you can generate.
3. **GitHub Repository** — the repository the report draws from, chosen from those linked to the project in its [repository connections](Project-Detail#project-repository-connections); the first is selected automatically (here **lumina/fleet-dashboard**).
4. **Project Board** — the GitHub project board for the selected repository. When the repository has boards, the first is selected automatically. When it has none, the field is disabled and shows **Select project board…**, as in the screenshot.
5. **Report Drive Link** — the destination drive link for reports, shown read-only here. It is configured on the project itself, not from this form: it is the **Google Drive Folder Link** field on the project's **Project Report** tab in Desk. It must be set to a valid link before you can generate.
6. **Include previous report as reference** — a checkbox that feeds the most recent existing report in as context for the new one.
7. **Generate Project Report** — sends these inputs to the report service, together with the project's RAG status and a per-task breakdown of the billable hours logged against the project's billable tasks during the chosen date range.
   - It is disabled while a report is already being generated; a tooltip explains why.
   - After you trigger one, a message confirms the report is being generated and that you will be notified when it is ready.
   - When the report finishes, you receive an in-app notification with a link to the document.
8. **Resync** — at the top of the table; re-fetches the project so the table shows the latest statuses and links.
9. **Project Reports** — the history table listing every report for the project, most recent first, with each report's number, **Date Range**, **Generated On** time and **Status**. See [Behaviour & states](#behaviour--states) for what each status means.
10. **View Report** — on a **Done** row, opens the generated document in a new tab.

## How to use

### Generate a project report

1. Open the project from the [Projects](Projects) list and select the **Reports** tab. (If the tab is not present, report generation is not enabled for that project, or your site is not set up for reports.)
2. In **Report Duration**, select a preset — for example **Last Week** — or select a custom start and end date.
3. Check the **Slack Channel**. If it shows **Not set**, select the pencil, search for the channel and confirm it.
4. Confirm the **GitHub Repository** and **Project Board**.
5. Make sure the **Report Drive Link** is set. If it isn't, set **Google Drive Folder Link** on the project in Desk (see [Turn on report generation for a project](#turn-on-report-generation-for-a-project)).
6. Optionally, tick **Include previous report as reference** to carry over context from the last report.
7. Select **Generate Project Report**.

A confirmation message appears and a new row is added to **Project Reports** with the status **Generating…**.

### Open a finished report

1. Wait for the report to finish — you will be notified when it is ready. Select **Resync** if you want to refresh the table manually.
2. When the row shows **Done**, select **View Report** to open the generated document.

For example, on **Lumina — Fleet Dashboard** the table in the screenshot lists reports **1** to **6**. Reports **3** to **6** are **Done**, for example report **6**, covering **2026-08-06 to 2026-08-27**; **View Report** opens that document. Reports **1** and **2** show **Failed**, with a trace ID under the status. You might also generate a **Last Week** report covering the team's recent time against tasks such as "Checkout flow QA" and "Payment integration". Once it is **Done**, **View Report** opens the compiled document for that week.

### Turn on report generation for a project

Report generation is switched on per project, in Desk.

1. Open the project's form in Desk.
2. Select the **Enable Project Report Generation** checkbox. A **Project Report** tab appears on the form.
3. In the **Project Report** tab, enter the **Google Drive Folder Link** (shown as **Report Drive Link** on the Reports tab). You can also set the **Slack Channel Slug** here, or later from the Reports tab's **Slack Channel** field.
4. Select **Save**.

The **Reports** tab then appears on the project in Next PMS for everyone who can open the project, as long as the site is set up for reports (below).

The **Enable Project Report Generation** checkbox is a restricted field, so only the Administrator, PMS Leadership and System Manager users can change it. The tab also needs site-wide setup by a system administrator: the Slack app installed, the **PM Report API Key** in **Timesheet Settings** (in Desk), and the report service's addresses in the site configuration. Without them the Reports tab is hidden on every project.

## Behaviour & states

- The tab appears only when report generation has been enabled for the project and the site is set up for reports (everyone who can open the project then sees it). Otherwise the Reports tab is hidden entirely.
- A report's **Status** moves from **Generating…** (shown with a spinner) to **Done** once the document is ready, or **Failed** if it did not complete.
- While a report is generating, the list also refreshes on its own periodically.
- Before any report exists, the **Project Reports** table shows **No reports generated yet.**

## Roles & permissions

Generating a report needs the **Projects Manager**, **PMS Leadership** or **System Manager** role. Setting the **Slack Channel** from this tab needs the same access.

The tab itself is shown only when the project's **Enable Project Report Generation** setting is on and the site is set up for reports; anyone who can open the project can see it, and past reports are listed for them. See [Who can see what](Roles-and-Access#who-can-see-what).
