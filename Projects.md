# Projects

## Introduction

The Projects page is where you browse, search and manage every project you have access to. Delivery and account leads use it to keep an eye on scope, budget and phase, and to add new projects; it is available to the Projects User, Projects Manager, PMS Leadership and System Manager roles (see [Roles & permissions](#roles--permissions)). Open it from **Projects** in the sidebar.

The page offers two interchangeable views of the same set of projects. **List view** is a wide table for scanning many details side by side; in it you can choose, reorder and pin the columns. **Kanban view** is a board that groups projects by their delivery phase. Selecting any project opens its [project detail page](Project-Detail).

## What you can do

### View switcher and toolbar

The controls at the top of the page let you change how projects are shown, filter them and add a new one. They sit above the list or board. The breadcrumb row holds the view switcher and **Add project**. Below it, the filter row narrows the list or board to the projects you want to see, and the view and layout controls sit at its right end.

![Projects List view with the sidebar collapsed, with the view switcher, toolbar, filter row, Columns button and column headers highlighted](public/projects/projects-list.png)

1. **List view** — the view switcher; the current view is shown in the dropdown. Select it to change between **List view** and **Kanban view**, or to choose one of your [saved views](Saved-Views).
2. **Add project** — opens the Add Project form to create a new project (see [Add Project](#add-project)).
3. **Search project** — filters the list as you type part of a project's name.
4. **RAG Status** — filters projects by their RAG status (Red / Amber / Green health; see [RAG Statistics](RAG-Statistics)), shown as the coloured dot next to each project. You can select more than one status at once.
5. **Currency** — sets the currency the monetary columns are shown in.
   - It defaults to your default currency.
   - Clearing it removes any active sort on a monetary column.
6. **Phases** — filters projects by a single delivery phase.
7. **Status** — the project-status filter (Open, Completed, Cancelled or All).
   - Opening Projects from **Projects** in the sidebar sets it to **Open**, as in the screenshot, so only open projects are shown at first.
   - Select **All** to show projects in every status. It also shows All when nothing has set it, for example after **Clear all filters**.
8. **Project name** — column header for the project's name.
9. **Phase** — column header for the project's current phase.
10. **Burn rate/week** — column header for the weekly spend rate.
11. **Cost burn** — column header for budget consumed, shown as a bar.
12. **Total budget** — column header for the project's total budget.
13. **Profit margin** — column header for the profit margin percentage.
14. **Start date** — column header for the project's start date.
15. **Next milestone** — column header for the next milestone date.
16. **End date** — column header for the project's end date.
17. **Columns** — opens the column list (List view only) to reorder, pin, remove and add columns (see [Columns](#columns)).

Also in this view:

- **Cancel / Save changes** — shown on one of your [saved views](Saved-Views) when its filters, sort or columns differ from what was saved. They sit first among the controls on the right, before **Columns**.
  - **Cancel** — puts the filters, sort and columns back as saved.
  - **Save changes** — opens the Edit View dialog, where **Update** saves the current setup into the view.
- **Create view** — shown instead, in the same place, on the built-in **List view** or **Kanban view** whenever the current filters, sort or columns differ from the built-in view's. The built-in views have no filters, so this is already the case when the page loads: a **Currency** is always applied, and opening Projects from the sidebar also applies the **Open** status filter. It opens the Create View dialog to save the current setup as a new [saved view](Saved-Views).
- **Column header chevron** — beside each column header; offers **Pin column** or **Unpin column** (see [Columns](#columns)).
- **Sort** — shows the current order (here **Last Updated On**) and changes the order of the projects; the default order is Last Updated On.
  - Sort is available in List view only — Kanban is always grouped by phase.
  - Sorting by **Burn rate/week** or **Total budget** needs a **Currency** selected first.
- **Filter** — opens the advanced filter to match projects on additional fields (see [Filter](#filter)).
- **Clear all filters** — the × joined to the right of **Filter**, shown once any filter is active. It removes every active filter at once.
  - It clears the search, **RAG Status**, **Phases**, **Status** and the advanced rules.
  - It also clears **Currency** and puts **Sort** back to Last Updated On.

Changing the filters, sort or columns of a saved view shows **Cancel** and **Save changes** in the toolbar.

![A saved view with a changed RAG Status filter, showing the view switcher, the changed filter, and the Cancel and Save changes buttons highlighted](public/projects/projects-dirty.png)

1. **At-risk projects** — the [saved view](Saved-Views) that is open.
2. **RAG Status** — a filter changed from the saved view; here it shows **2 selected** statuses.
3. **Cancel** — puts the filters, sort and columns back as saved.
4. **Save changes** — opens the **Edit View** dialog; **Update** saves the current setup into the view.

### List view

List view is the table of projects; select **List view** in the view switcher to show it. Each row is a project and each column a project attribute. The table scrolls sideways to reveal the columns that do not fit on screen; on wide screens, any pinned columns stay fixed at the left while the rest scroll. The columns below are shown by default, in this order; use [Columns](#columns) to change them.

| Column | Description |
| --- | --- |
| **Project name** | The project's name, with a coloured status dot; select it to open the project. |
| **Phase** | The project's current delivery phase, for example Delivery Prep. |
| **Burn rate/week** | The project's weekly spend rate. |
| **Cost burn** | How much of the budget has been consumed, shown as a bar. |
| **Total budget** | The project's total budget. |
| **Profit margin** | The project's profit margin, as a percentage. |
| **Start date** | The date the project started. |
| **Next milestone** | The next milestone date, or N/A when none is set. |
| **End date** | The project's end date, or N/A when none is set. |
| **Project manager** | The person managing the project. |
| **Lead engineer** | The engineer leading the project. |
| **Client name** | The client the project is for. |
| **Contract end date** | The date the project's contract ends. |

These optional columns are hidden by default; add them with **Add Column** in [Columns](#columns).

| Column | Description |
| --- | --- |
| **Project type** | The project's type, for example Retainer or Fixed Cost. |
| **Lifetime value to date** | The project's lifetime value so far, in the selected **Currency**; N/A when it has not been set. |
| **Client POC** | The full name of the client's point of contact for the project; N/A when none is set. |

### Columns

The column list is where you choose which columns the List view shows, in what order, and which stay pinned. Select **Columns** in the toolbar (List view only) to open it. It shows the columns currently in the table, with pinned columns listed first above a divider.

![The Columns list open below the Columns button, with a column's drag handle, pin and remove controls, Add Column, and a column header with its chevron highlighted](public/projects/projects-columns.png)

1. **Drag handle** — drag to reorder; pinned and unpinned columns each move only within their own group.
2. **Pin** — keeps the column in view when you scroll sideways; select again to unpin. Up to 3 can be pinned; then the other pins are disabled, with the tooltip "You can pin up to 3 columns".
3. **Remove (X)** — removes the column; hidden when only one is left.
4. **Add Column** — search the hidden columns and add one to the end of the table; hidden when all are shown.
5. **Column header chevron** — offers **Pin column** or **Unpin column**; **Pin column** is disabled at the 3-column limit.
6. **Column header** — drag sideways to move the column within its pinned or unpinned group.

Not shown in the screenshot:

- **Reset to Default** — restores the default columns and order and unpins all columns; shown only when the layout differs from the default.

### Kanban view

Kanban view shows the same projects as a board, so you can see and change where each one is in delivery; select **Kanban view** in the view switcher to open it. It has one column per delivery phase: Delivery Prep, Kick Off, Discovery, Development, Launch and Close Out. Each project is a card that shows the project's key details, and you can drag it from one phase column to another to move it through its phases. The plus icon on a column header adds a new project directly into that phase.

![Projects Kanban view with the sidebar collapsed, with the view switcher, a phase column header and one project card highlighted](public/projects/projects-kanban.png)

1. **Kanban view** — the view switcher, now showing the Kanban board of projects grouped by phase.
2. **Delivery Prep** — a phase column header; each column is one delivery phase, and its header shows the phase name. The plus icon beside it adds a project into that phase.
3. **Project card** — a single project; drag it to another phase column to change its phase, or select it to open the project.

### Add Project

The Add Project form creates a new project. Select **Add project** in the toolbar to open it in a dialog. Fields marked (required) must be filled before the project can be created.

![The Add Project form filled in for a new Lumina project, with its Project, Phase, Company and Customer fields and the Add Project button highlighted](public/projects/projects-addproject.png)

1. **Project** — the name of the new project (required).
2. **Phase** — the delivery phase the project starts in (required); defaults to Delivery Prep.
3. **Company** — the company the project belongs to (required).
4. **Customer** — the client the project is for (required); type to search customers that aren't disabled. Shown as **Client name** in List view.
5. **Add Project** — creates the project.

Also in this view:

- **Cancel** — closes the form without saving.

### Filter

The advanced filter matches projects on more fields than the filter row offers. Select **Filter** in the toolbar to open it. It builds one or more rules, each read as Where [field] [operator] [value].

![The advanced filter on the List view, with the Field list open and its first six project attributes highlighted](public/projects/projects-filter.png)

1. **Project** — filters on the project name.
2. **Project Manager** — filters on the project manager.
3. **Business Unit** — filters on the business unit.
4. **Project Type** — filters on the project type.
5. **Billing type** — filters on the billing type.
6. **Industry** — filters on the industry.

The **Field** list also offers Customer, Engineering Manager, Account Manager, Host, Tags and Delivery Accelerator. **Delivery Accelerator** offers only the Equals operator.

Also in this view:

- **Field** — the project attribute to match: items 1–6 above, plus the extra fields listed after them.
- **Operator** — how the field is compared; the only choices are Equals and Not Equals (Delivery Accelerator offers only Equals).
- **Value** — the value to match against. It stays disabled until a field and operator are chosen.
  - For most fields you pick a matching record.
  - **Billing type** offers a fixed list of [billing types](Billing-Types): Non-Billable, Fixed Cost, Retainer, Time and Material.
- **Add filter** — adds another rule to narrow the results further.
- **Remove filter** — removes a single rule.

The count on the toolbar **Filter** button reflects every active filter, not only the advanced rules. On top of the number of advanced rules, it adds:

- one for an active search;
- one when any **RAG Status** is selected;
- one for an active **Phases** filter;
- one for an active **Status** filter.

**Currency** and **Sort** don't add to the count. For example, **Status** set to **Open** plus one advanced rule shows **Filter 2**.

## How to use

### Switch between List and Kanban

1. Select the view switcher in the breadcrumb (it shows **List view** or **Kanban view**).
2. Select **List view** to see the wide table, or **Kanban view** to see the phase board.

### Find a project

1. Type part of the name in **Search project**, or narrow the set with **RAG Status**, **Phases** or the **Status** filter.
2. Optionally change the order with **Sort**, or select a display **Currency**.
3. Select the project's name (List view) or card (Kanban view) to open it.

### Filter on more fields

1. Select **Filter** in the toolbar.
2. In the Where row, open **Field** and select an attribute such as **Project Manager**, **Business Unit** or **Project Type**.
3. Select an **Operator**.
4. Set the **Value**.
5. Optionally select **Add filter** to add more rules.

The results update as you refine the rules.

### Customise columns

1. Open List view (**Columns** is not shown in Kanban view).
2. Select **Columns** in the toolbar.
3. Select **Add Column**, search for a hidden column such as **Client POC** or **Lifetime value to date**, and select it to add it to the end of the table.
4. Select the **X** beside any column you don't need to remove it.
5. Drag columns by their handle into the order you want; you can also drag a column header sideways in the table.
6. Select the pin beside up to 3 columns, such as **Project name**, to keep them in view while you scroll sideways; the chevron on a column header offers **Pin column** and **Unpin column** too.
7. To start over, select **Reset to Default** for the default layout, or **Cancel** on a saved view to return to its saved setup.
8. To keep the layout, select **Save changes** and then **Update** on a saved view, or **Create view** on the built-in List view.

### Add a project

1. Select **Add project**.
2. Enter the project name in **Project**.
3. Select the **Phase** (it defaults to Delivery Prep).
4. Select the **Company**.
5. Select the **Customer**.
6. Select **Add Project** to create it.

## Behaviour & states

- List and Kanban are two views of the same projects, so any filter or search you apply carries across when you switch views.
- The List view has more columns than fit on screen; scroll the table sideways to reach columns such as **Project manager**, **Lead engineer**, **Client name** and **Contract end date**. **Project type** isn't shown by default; add it from **Columns** if you need it.
- Pinned columns stay fixed at the left only on wide screens; on narrower screens they scroll with the rest of the table.
- In List view, projects load as you scroll, so scroll down to bring in more of them; Kanban loads every project at once.
- In List view the column headers are click-sortable: select a header to sort by that column, and select it again to switch between ascending and descending. The **Burn rate/week** and **Total budget** headers stay disabled — with the tooltip "Select a currency to enable this sort" — until a **Currency** is chosen. **Lifetime value to date** and **Client POC** can't be sorted.
- Every column header also has a chevron with **Pin column** / **Unpin column**, and you can drag a header sideways to move its column; a plain click on the header still sorts.
- The column layout follows the view: switching to a saved view applies its saved columns, and the built-in List view uses the default columns. The layout is also kept in the page address, so a bookmarked or shared link reopens with the same columns.
- **Cancel** and **Save changes** appear only on a saved view whose filters, sort or columns differ from what was saved; on the built-in views, **Create view** appears instead whenever the filters, sort or columns differ from the built-in view's, which is already the case when the page loads because a **Currency** is always applied.
- When nothing matches the current filters, the List view shows "No projects found."
- The coloured dot beside a project name is its RAG status indicator; you can filter by it with **RAG Status**.
- Opening Projects from the sidebar applies the **Open** status filter; choose **All** in **Status** to include completed and cancelled projects.
- Monetary columns follow the selected **Currency**, so the same amounts can appear in different currencies as you change it. If no exchange rate is found for a project's currency, its **Burn rate/week**, **Total budget** and **Lifetime value to date** show as 0, and a sort on the first two treats them as 0; unset values still read N/A. **Lifetime value to date** cannot be sorted.
- Dates and other values show N/A when they have not been set.
- In Kanban view, dragging a card to another phase column changes that project's phase.
- The advanced **Filter** can hold several rules at once; the count on the **Filter** button includes them along with the other active filters, and **Clear all filters** removes them.
- **Add Project** will not submit until **Project**, **Phase**, **Company** and **Customer** are filled; an empty field shows its own message, such as **Select Customer**. If the project can't be created, the reason appears in red below the fields and the form stays open. **Cancel** closes the form without saving.

## Roles & permissions

- The Projects page is available to the Projects User, Projects Manager, PMS Leadership and System Manager roles; users without one of these roles do not see it in the sidebar, and opening its address sends them to the not-found page.
- In global search, the **Projects** entry is shown to the same four roles (**Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager**), so everyone who sees it can open the page.
- What each person sees is scoped to their project access: the list shows only projects you can read. Projects User, Projects Manager, PMS Leadership and System Manager can read all projects. The **Cost burn** column is shown to Projects Manager and above only.
- **Add project** and dragging a Kanban card to another phase aren't restricted on the page itself. Saving needs permission to create or change a project, which Projects User, Projects Manager, PMS Leadership and System Manager all have.
- Opening a project's [detail page](Project-Detail) needs the same four roles.
- See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown.
