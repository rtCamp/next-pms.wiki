# Roles & Access

## Introduction

Next PMS shows each person only what their roles allow. Two people can open the same site and see very different apps: a team member who only logs their own time sees a small sidebar with their timesheet and tasks, while a project manager sees projects, team timesheets, dashboards, and more. Nothing is hidden to be secretive — the app simply removes the areas a role does not grant, so the menu stays short and relevant to the work you actually do.

Access always starts from one requirement: your login must be linked to an **Employee** record. Without that link the app cannot open at all, and shows an **Access Restricted** page instead. Once you are linked, your Frappe roles decide which areas appear and whether you can only view them or also make changes. This page maps those roles to what they unlock, and contrasts the plain-employee view with the manager view side by side.

## Who can see what

This is the permission model Next PMS enforces. It is the canonical map of role → area access; the notes below the table list the one place the code still differs.

Read the table by row: your access to an area is the **best cell across every role you hold** — holding Employee plus Projects Manager gives you the Projects Manager cell everywhere. **Employee** is the baseline everyone with a linked Employee record gets; every named role is an employee too, so they keep that baseline on top of what their role adds.

Cells read *Full access* (open and change), *View only* (open, no edit controls), *Own data only* / *Own settings only* (limited to yourself), or *No access*. ⭐ marks access that was added when this permission model was introduced.

| Area (route) | Employee | Projects Manager | Timesheet Manager | Timesheet User | Delivery Manager | System Manager |
| --- | --- | --- | --- | --- | --- | --- |
| Personal Timesheet (`/timesheet`) | Own data only | Own data only | Own data only | Own data only | Own data only | Own data only |
| Tasks (`/tasks`) | All — filtered by project | All — filtered by project | All — filtered by project | All — filtered by project | All — filtered by project | All — filtered by project |
| Team Timesheet (`/timesheet/team`) | No access | Full access | Full access | Full access | ⭐ Full access | ⭐ Full access |
| Project Timesheet (`/timesheet/project`) | No access | Full access | Full access | Full access | ⭐ Full access | ⭐ Full access |
| Projects list (`/projects`) | No access | Full access | Full access | No access | ⭐ Full access | ⭐ Full access |
| Project detail (`/projects/<id>`) | No access | Full access | Full access | No access | ⭐ Full access | ⭐ Full access |
| Team Allocations (`/allocations/team`) | View only | Full access | ⭐ View only | ⭐ View only | ⭐ Full access | ⭐ Full access |
| Project Allocations (`/allocations/project`) | View only | Full access | ⭐ View only | ⭐ View only | ⭐ Full access | ⭐ Full access |
| Manager Dashboard (`/dashboard/manager`) | No access | Full access | ⭐ Full access | No access | ⭐ Full access | ⭐ Full access |
| Leadership Dashboard (`/dashboard/leadership`) | No access | No access | ⭐ Full access | No access | Full access | ⭐ Full access |
| Notifications | No access | Full access | No access | No access | Full access | ⭐ Full access |
| Settings — System Configuration | No access | No access | No access | No access | ⭐ Full access | Full access |
| Settings — User Configuration | Own settings only | Own settings only | Own settings only | Own settings only | Own settings only | Own settings only |

Notes on the table:

- **Allocations** (Team and Projects) open for everyone as *View only*; creating or editing an allocation is limited to **Projects Manager**, **Delivery Manager**, and **System Manager** (and the legacy **Projects User**).
- **Tasks** is the one row the code does not fully match yet: the list shows only tasks of projects you can read. **Projects Manager**, **Timesheet Manager**, **Timesheet User**, **Delivery Manager**, and **System Manager** can read every project, but a plain **Employee** sees only tasks of projects they own or that have been shared with them.
- **Delivery Manager** and **System Manager** have read and write access to every project, including the Projects list and project details.
- Project **Risks** and **Growth** initiatives are managed on the project's detail page (see [Risks](Project-Detail#risks) and [Growth](Project-Detail#growth-tab)). **Projects Manager**, **Timesheet Manager**, **Delivery Manager**, **System Manager** and the legacy **Delivery User** can create, edit, and delete any of them; the legacy **Projects User** can only edit risks they own and growth initiatives where they are the Activity owner.
- **Contractor** and **Projects User** are being retired (and the earlier **Delivery User** role is not part of the target model), so none of them appear above. All three still exist and keep their own access: **Projects User** opens the Projects list, project details, and the **Manager** dashboard, can create and edit allocations, and gets **Notifications**; **Delivery User** gets the **Leadership** dashboard and **Notifications**, and can create, edit, and delete risks and growth initiatives. Contractor is the only subtractive role — it still *removes* Allocations access rather than adding any. Move affected people to **Employee** plus whichever remaining role matches their work.

## What you can do

This section describes the same information from the other direction — what each role holder can reach.

### Employee (everyone)

The baseline everyone with a linked Employee record gets: your own **Personal** timesheet (recording and submitting your time), the **Tasks** list (tasks of projects you own or that are shared with you, filtered by project), view-only access to the **Allocations** group (Team and Projects), and your own **user settings**. You do not see the Projects list, project details, dashboards, notifications, or anyone else's timesheets, and you cannot create or edit allocations.

#### What a plain employee sees versus a manager

The employee sidebar below and the manager sidebar under [Projects Manager](#projects-manager) are the same sidebar for two different people. The manager view is rich with projects, dashboards, and team areas; the employee view is trimmed to the essentials. The employee here, **Diego Alvarez**, also holds the **Timesheet User** role, so his sidebar keeps the **Timesheet** group (Personal / Team / Projects) and the view-only **Allocations** group. He still has no standalone **Projects** list, no **Manager** dashboard link, and no **Notifications**, because those need roles he does not hold — a Projects Manager, by contrast, gets a standalone **Manager** link, and a plain employee gets no manager or dashboard link at all.

**Employee view**

![The Next PMS sidebar for Diego Alvarez, an employee, showing search, tasks, the timesheet group, and allocations](public/roles-access/roles-access-emp-sidebar.png)

1. Account header — the **Next PMS** name, logo, and the person's name (here **Diego Alvarez**, an employee); opens the account menu.
2. **Search** — opens global search.
3. **Tasks** — opens the tasks list.
4. **Timesheet** — a group holding **Personal**, **Team**, and **Projects**. Diego holds the **Timesheet User** role, so his timesheet is split into these views with a selector, rather than the single link a plain employee gets.
5. **Allocations** — the group holding **Team** and **Projects**, shown to everyone for viewing. There is no standalone **Projects** list, no **Manager** dashboard link, and no **Notifications** entry.
6. **Collapse** — narrows the sidebar to an icon rail.

A plain employee — one without the **Timesheet User** role — sees even less here: **Timesheet** is a single link that opens the **Personal** view, with no **Team** or **Projects** views. The view-only **Allocations** group still appears, but only **Projects Manager**, **Delivery Manager**, and **System Manager** (and the legacy **Projects User**) can create or edit an allocation.

#### Employee's Personal timesheet

Diego's Personal timesheet page, with the same minimal chrome. Because Diego holds the **Timesheet User** role, the header's **Personal** control is a view selector, not just a label.

![Diego Alvarez's Personal timesheet](public/roles-access/roles-access-emp-timesheet.png)

1. **Timesheets / Personal** — the page title and view selector. Because Diego holds the **Timesheet User** role, the **Personal** label is a dropdown that switches between the **Personal**, **Team**, and **Projects** timesheet views. A plain employee, without that role, sees only **Personal** here, with no selector.
2. **Add time-off** — records time off.
3. **Add time** — records time against a task.
4. A week card — one of Diego's own weeks (here **This week**, marked **Not submitted**), showing its approval status and the hours logged per day.

#### Employee's Tasks

The Tasks list as seen by Diego, an employee. It is not limited to his own tasks — it lists **all** tasks, narrowed here by a project filter to **Lumina — Storefront Revamp**, with the same trimmed sidebar alongside.

![Diego Alvarez's Tasks list, filtered to Lumina — Storefront Revamp](public/roles-access/roles-access-emp-tasks.png)

1. The trimmed sidebar — **Search**, **Tasks**, the **Timesheet** group, and the **Allocations** group (both groups collapsed here), and nothing more.
2. **Add Task** — creates a new task.
3. A task row — the list shows **all** tasks, scoped only by the **Project** filter (set to **Lumina — Storefront Revamp** here), not just your own. Each row shows its project, status, expected time, priority, and due date.

### Timesheet User

Adds the wider timesheet views on top of the baseline: the single **Timesheet** entry becomes a group with **Personal**, **Team**, and **Projects**, so you can review your team's time and time logged across a project, not just your own. You can approve or reject any employee's timesheet except your own, and log time on anyone's behalf. Like everyone, you have view-only access to the **Allocations** views. You still don't get the Projects list, project details, dashboards, or notifications.

### Timesheet Manager

Everything Timesheet User has, plus full access to the **Projects** list and each **Project detail** page, and the **Manager** and **Leadership** dashboards, with full control of risks and growth initiatives. **Allocations** stay view-only, and Notifications and System Configuration stay off.

### Projects Manager

Opens the full delivery side: the **Projects** list and every **Project detail** page, the **Team** and **Project** timesheet views, the **Manager** dashboard, and **Notifications** (such as timesheets waiting for your review). You can approve or reject anyone's timesheet except your own, but you can log time only for yourself and your direct reports unless you also hold Timesheet Manager, Timesheet User, Delivery Manager, or System Manager. Projects Manager can also **create and edit allocations**, a right it shares only with Delivery Manager and System Manager (and the legacy Projects User) — every other role sees Allocations as view-only. It does not include the **Leadership** dashboard or **System Configuration**.

**Manager view**

![The Next PMS sidebar for a manager, with dashboards, projects, and team areas](public/nav-layout/nav-layout-sidebar.png)

1. Account header — the **Next PMS** name, logo, and the person's name (here **Marcus Reed**, a Projects Manager); opens the account menu.
2. **Search** — opens global search.
3. **Notifications** — opens the notifications tray.
4. **Projects** — opens the projects list.
5. **Tasks** — opens the tasks list.
6. **Manager** — opens the Manager dashboard.
7. **Timesheet** — the group holding **Personal**, **Team**, and **Projects**.
8. **Allocations** — the group holding **Team** and **Projects**.
9. **Collapse** — narrows the sidebar to an icon rail.

### Delivery Manager

Aimed at people who track delivery across many projects rather than managing a single one. It always has the organisation-wide **Leadership** dashboard and **Notifications**. It also opens the **Team** and **Project** timesheet views (where it can approve or reject anyone's timesheet except its own, and log time for anyone), the **Projects** list and project details, the **Manager** dashboard, full **Allocations** access (create and edit), and **System Configuration** settings.

### System Manager

The Frappe administrator role, which has always held **System Configuration** (the app-wide settings). It also opens the rest of Next PMS: the **Team** and **Project** timesheet views (where it can approve or reject anyone's timesheet except its own, and log time for anyone), the **Projects** list and project details, both the **Manager** and **Leadership** dashboards, full **Allocations** access (create and edit), and **Notifications** — so an administrator can reach every area without a separate app role.

The legacy **Contractor** and **Projects User** roles (and the earlier **Delivery User**) are not covered here — see the note under the table above for the access they still grant and for migration guidance.

## Behaviour & states

- **Access Restricted.** If your login is not linked to an Employee record, Next PMS does not open — it shows an **Access Restricted** page instead of the timesheet. This is an account setup issue, not a role issue: an administrator needs to link your User to an Employee record (or create one) before any part of the app will load. See [FAQ & Troubleshooting](FAQ-and-Troubleshooting) for the fix.
- **The sidebar adapts to your roles.** Areas you cannot reach are removed from the sidebar entirely, so a plain employee sees a short menu and a manager sees a longer one. If you expect an area and it is missing, you are probably missing the role that grants it — ask an administrator to add it.
- **Areas you lack the role for redirect, they are not just hidden.** Removing an area from the sidebar is only half of the gate. If you type or follow a link straight to an area your roles do not grant — a dashboard, the Projects list, a project's detail page — Next PMS does not open it; it sends you to a **Page Not Found** screen instead. The same screen appears for any address that does not match a real page. From there you can return to a part of the app you can reach.

  ![The Page Not Found screen shown when you open an address your roles do not grant](public/roles-access/roles-access-404.png)

  1. **404** — the heading shown in place of the page; the address did not match anything you can open.
  2. **Sorry, we couldn't find the page you're looking for.** — the message beneath the heading explaining why the page is empty.
  3. **Return to Home** — the button that takes you back to a part of the app you can reach.

- **Role changes take effect on your next sign-in.** When an administrator grants or removes a role, sign out and back in (or reload the app) to see the sidebar and pages update to match.
- **View versus edit.** Some areas are visible to everyone but only editable by certain roles — the clearest example is Allocations, which anyone can open but only **Projects Manager**, **Delivery Manager**, and **System Manager** (and the legacy **Projects User**) can change. Where you have view-only access, the create and edit controls — and the designation and department filters — are simply not shown.
- **Areas still enforce their own permissions.** Reaching a page is only the first gate. Individual records apply their own rules on top — for example, you can only find and log time against tasks of projects you can read. **Projects Manager**, **Timesheet Manager**, **Timesheet User**, **Delivery Manager**, and **System Manager** (and the legacy **Projects User**) can read every project while a plain employee can read only projects they own or that have been shared with them.
