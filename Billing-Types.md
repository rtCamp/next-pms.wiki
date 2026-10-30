# Billing Types

This page explains the billing types a project can have and how each one calculates cost and billing. Read it before you create a project, since the billing type decides how the project's cost and billing are calculated.

Every project in Next PMS has a **Billing Type** that tells the system how to calculate its cost and billing automatically. Pick the type that matches how the work is charged. Next PMS then keeps costing and billing figures up to date as employees log time.

Next PMS supports four billing types:

1. [Non-Billable](#non-billable)
2. [Fixed Cost](#fixed-cost)
3. [Retainer](#retainer)
4. [Time and Material](#time-and-material)

## Non-Billable

- For projects marked **Non-Billable**, only costing information is calculated. There is no billing figure.
- By default, every task created under a Non-Billable project is also marked **Non-Billable**.

## Fixed Cost

- Fixed-cost projects are those where the total project cost is agreed up front as a fixed monetary amount.
- Set the **Fixed Cost** so project managers can track the estimated cost of the project.
- You can also track estimated or purchased hours. These update automatically as employees log time against the project.
- Project managers can set a **Default Hourly Billing Rate** on the project. It is used to calculate billing on time entries whose task is marked billable. In the app, it appears as the **Flat rate** row of [Project rates](Project-Detail#project-rates) on the Project Detail **Tracking** tab.

## Retainer

- Retainer projects are ongoing or support-based engagements that recur over time.
- They behave like fixed-cost projects for cost tracking and time logging, so the same fields apply.
- One difference: hours are measured against **Total Hours Purchased** for Retainer projects. Every other billing type, Fixed Cost included, uses **Target Hours** instead. This applies to **Total hours remaining** in the Project Detail [Top metrics](Project-Detail#top-metrics) and to **Progress (hours)** in the [About sidebar](Project-Detail#project-summary-details-and-team).

## Time and Material

- Billing is calculated from the number of hours invested in the project. Different employees can bill at different rates based on experience.
- Capture these rates in the **Project Billing Team** table of the Desk Project form. Each row assigns an **Hourly Billing Rate** to a team member. The same rows appear as the member rates in [Project rates](Project-Detail#project-rates) on the Project Detail **Tracking** tab, where you can also add, edit and delete them.
- Rates can change as a project progresses, so every row has a **Valid From** date. A member's rate applies from that date until a later row for the same member takes over. This keeps historical billing accurate: when billing is recalculated, past hours keep the rate that applied at the time and are not affected by later rate changes.

## Creating a project

The **Add project** form in the Next PMS app is the quickest path and covers what most projects need to get started. It asks only for **Project**, **Phase**, **Company** and **Customer**, and has no **Billing Type** field: every project it creates starts as **Non-Billable**. You set or change the billing type, and any other advanced fields the app does not expose, in the full Project form in Desk (the Frappe admin interface; select **Switch To Desk** in the Next PMS header menu — see [Navigation & Layout](Navigation-and-Layout#header-menu)). The jump-to-field shortcut speeds up navigating that long form.

### In the Next PMS app

1. Open [Projects](Projects) in the Next PMS app.
2. Select **Add project**.
3. Fill in the project details: type the **Project** name, then choose the **Phase**, the **Company** and the **Customer**.
4. Select **Add Project**. The project is created as **Non-Billable**.
5. To use another billing type, open the project in the Desk full form and set its **Billing Type**, as described below.

The form itself is described in [Add Project](Projects#add-project).

### In the Desk full form

Use the Desk full form to set the **Billing Type**, and for advanced fields that the app does not expose.

1. Open the **Project** list in Desk.
2. Select **Add Project**. The **New Project** dialog opens. To change an existing project instead, select it in the list and go to step 4.
3. Select **Edit Full Form**.
4. In the full form, press `Ctrl+J` (Windows) or `⌘+J` (Mac) to open **Jump to field**, then choose any field to jump straight to it.
5. Find **Billing Type** and set it to the type that matches how the work is charged.
6. For a new billable project, or when changing to a billable type, fill **Tech Stack** (just after **Host**). Otherwise saving fails with **Tech Stack is required for billable projects.**
7. Select **Save**.

![The Project list in Desk, with the Add Project button at the top right](public/project-list-desk.png)

![The New Project dialog in Desk, with Edit Full Form at the bottom left and Save at the bottom right](public/new-project-modal.png)

![The Jump to field dialog open over the full Project form, listing fields you can jump to](public/jump-to-field-modal.png)

> **Note:** Before anyone can log time to a project, it first has to be shared with them. See [Share projects before people can log time](First-Run-Setup#share-projects-before-people-can-log-time).
