# Roles & Access

## Introduction

Next PMS shows each person only what their roles allow. Two people can open the same site and see very different apps: a team member who only logs their own time sees a small sidebar with their timesheet and tasks, while a project manager sees projects, team timesheets, dashboards, and more. Nothing is hidden to be secretive — the app simply removes the areas a role does not grant, so the menu stays short and relevant to the work you actually do.

Access always starts from one requirement: your login must be linked to an **Employee** record. Without that link the app cannot open at all, and shows an **Access Restricted** page instead. Once you are linked, your Frappe roles decide which areas appear and whether you can only view them or also make changes. This page maps those roles to what they unlock, and contrasts the plain-employee view with the manager view side by side.

## Who can see what

This is the permission model Next PMS enforces. It is the canonical map of role → area access.

Next PMS has four role levels, and each one includes the one below it: **Employee**, **Projects User**, **Projects Manager** and **PMS Leadership**. Give someone a higher level and the lower ones come with it. **System Manager** is the Frappe administrator role and opens every area.

Read the table by row: your access to an area is the **best cell across every role you hold**. **Employee** is the baseline everyone with a linked Employee record gets; every other role is an employee too, so they keep that baseline on top of what their role adds.

Cells read *Full access* (open and change), *Scoped access* (open and act, but only on your direct reports and the projects you manage), *View only* (open, no edit controls), *Own data only* / *Own settings only* (limited to yourself), or *No access*.

| Area (route) | Employee | Projects User | Projects Manager | PMS Leadership | System Manager |
| --- | --- | --- | --- | --- | --- |
| Personal Timesheet (`/timesheet`) | Own data only | Own data only | Own data only | Own data only | Own data only |
| Tasks (`/tasks`) | All — filtered by project | All — filtered by project | All — filtered by project | All — filtered by project | All — filtered by project |
| Team Timesheet (`/timesheet/team`) | No access | Scoped access | Full access | Full access | Full access |
| Project Timesheet (`/timesheet/project`) | No access | Scoped access | Full access | Full access | Full access |
| Projects list (`/projects`) | No access | Full access | Full access | Full access | Full access |
| Project detail (`/projects/<id>`) | No access | Full access | Full access | Full access | Full access |
| Team Allocations (`/allocations/team`) | View only | Full access | Full access | Full access | Full access |
| Project Allocations (`/allocations/project`) | View only | Full access | Full access | Full access | Full access |
| Manager Dashboard (`/dashboard/manager`) | No access | Full access | Full access | Full access | Full access |
| Leadership Dashboard (`/dashboard/leadership`) | No access | No access | No access | Full access | Full access |
| Notifications | Full access | Full access | Full access | Full access | Full access |
| Settings — System Configuration | No access | No access | No access | Full access | Full access |
| Settings — User Configuration | Own settings only | Own settings only | Own settings only | Own settings only | Own settings only |

Notes on the table:

- **Scoped access.** A **Projects User** sees the **Team** and **Project** timesheet views for their direct reports and for the projects they manage (as Project Manager, Engineering Manager or Account Manager), and can approve or reject whole weeks only for their direct reports, and individual entries for their direct reports plus the members of projects they manage. **Projects Manager** and above see and approve everyone's. On the **Manager** dashboard, **At risk projects** counts the whole organisation for every role, while **Members without allocation** and the **Heatmap** cover the person and their direct reports for a **Projects User** or **Projects Manager**, and the calendar covers the projects they manage plus the projects those people are allocated to. All three cover the whole organisation for **PMS Leadership** and **System Manager**.
- **Logging or editing someone else's time** is limited to **Projects Manager**, **PMS Leadership** and **System Manager**. **Projects User** and **Employee** can change only their own time.
- **Allocations** (Team and Projects) open for everyone as *View only*; creating, editing or deleting an allocation starts at **Projects User**. Cost per resource is shown to **Projects Manager**, **PMS Leadership** and **System Manager**, and also to **HR User**, **HR Manager** and **Accounts Manager**. Allocations created by AI can be approved, edited, dragged or deleted only by **PMS Leadership** and **System Manager**.
- **Tasks:** the list shows only tasks of projects you can read. **Projects User** and above can read every project, but a plain **Employee** sees only tasks of projects shared with them (including projects shared with everyone); a project they own but that isn't shared with them is not included. A **Contractor**, even with **Projects User**, sees only projects shared with them individually.
- **Project detail:** a **Projects User** can edit project details and sees project financials read-only. Cost burn, invoice burn, and editing billing rates, contracts, target cost and billing type need **Projects Manager** or above. Project **Risks** and **Growth** initiatives are managed on the project's detail page (see [Risks](Project-Detail#risks) and [Growth](Project-Detail#growth-tab)).
- **Project managers need a role.** The **Project Manager**, **Engineering Manager** and **Account Manager** of a project must hold **Projects User** (or be a System Manager). The check runs only when that field is changed, so an existing project still saves; a System Manager is exempt, and the **Account Manager** field is checked only when your site has it.
- **Retired roles.** **Timesheet User** and **Timesheet Manager** no longer exist; people who held **Timesheet Manager** now hold **Projects User**, and people who held **Delivery Manager** now hold **PMS Leadership**. People who held only **Timesheet User** are not moved to a new role: until an administrator gives them **Projects User**, they lose the **Team** and **Project** timesheet views and keep only their own **Personal** timesheet. **Delivery User** no longer gives access to Next PMS: give anyone who only had it a role from the table. **Contractor** still *removes* Allocations access rather than adding any.

## What you can do

This section describes the same information from the other direction — what each role holder can reach.

### Employee (everyone)

The baseline everyone with a linked Employee record gets: your own **Personal** timesheet (recording and submitting your time), the **Tasks** list (tasks of projects shared with you, filtered by project), view-only access to the **Allocations** group (Team and Projects), **Notifications**, and your own **user settings**. You do not see the Projects list, project details, dashboards, or anyone else's timesheets, and you cannot create or edit allocations.

#### What a plain employee sees versus a manager

The employee sidebar below and the manager sidebar under [Projects Manager](#projects-manager) are the same sidebar for two different people. The manager view is rich with projects, dashboards, and team areas; the employee view is trimmed to the essentials. The capture of **Diego Alvarez** below shows a single **Timesheet** link, **Notifications**, **Tasks** and the view-only **Allocations** group (opened here to show **Team** and **Projects**), with no standalone **Projects** list or **Manager** dashboard link. The **Timesheet** group (Personal / Team / Projects) needs **Projects User** or above; a Projects Manager, by contrast, gets a standalone **Manager** link, and a plain employee gets no manager or dashboard link at all.

**Employee view**

![The Next PMS sidebar for Diego Alvarez, an employee, showing search, timesheet, notifications, tasks, and allocations](public/roles-access/roles-access-emp-sidebar.png)

1. Account header — the **Next PMS** name, logo, and the person's name (here **Diego Alvarez**, an employee); opens the account menu.
2. **Search** — opens global search.
3. **Timesheet** — a single link that opens the **Personal** view. A group holding **Personal**, **Team**, and **Projects** replaces it only for **Projects User** and above.
4. **Notifications** — opens the notifications tray, shown to everyone.
5. **Tasks** — opens the tasks list.
6. **Allocations** — the group holding **Team** and **Projects**, shown to everyone for viewing (opened here). There is no standalone **Projects** list and no **Manager** dashboard link.
7. **Collapse** — narrows the sidebar to an icon rail.

A plain employee sees even less here: **Timesheet** is a single link that opens the **Personal** view, with no **Team** or **Projects** views. The view-only **Allocations** group still appears, but only **Projects User** and above can create or edit an allocation.

#### Employee's Personal timesheet

Diego's Personal timesheet page, with the same minimal chrome. The header's **Personal** is a plain label: there is no view selector for a plain employee.

![Diego Alvarez's Personal timesheet](public/roles-access/roles-access-emp-timesheet.png)

1. **Timesheets / Personal** — the page title. **Personal** is a plain label. **Projects User** and above get a selector here that switches between the **Personal**, **Team**, and **Projects** timesheet views.
2. **Add time-off** — records time off.
3. **Add time** — records time against a task.
4. A week card — one of Diego's own weeks (here **This week**, marked **Not submitted**), showing its approval status and the hours logged per day.

#### Employee's Tasks

The Tasks list as seen by Diego, an employee. It lists the tasks of the projects shared with them (here all from **Lumina — Storefront Revamp**), with the same trimmed sidebar alongside.

![Diego Alvarez's Tasks list, showing tasks of Lumina — Storefront Revamp](public/roles-access/roles-access-emp-tasks.png)

1. The trimmed sidebar — **Search**, **Timesheet**, **Notifications**, **Tasks**, and the **Allocations** group (collapsed here), and nothing more.
2. **Add Task** — creates a new task.
3. A task row — the list shows the tasks of projects shared with you; the **Project** filter narrows it to one project. Each row shows its project, status, expected time, priority, and due date.

### Projects User

Adds the wider timesheet views on top of the baseline: the single **Timesheet** entry becomes a group with **Personal**, **Team**, and **Projects**, but limited to your direct reports and the projects you manage. You can approve or reject whole weeks only for your direct reports and, for members of projects you manage, only their entries on those projects. You can open the **Projects** list and every **Project detail** page, edit project details, see the **Manager** dashboard, and create, edit and delete allocations. You cannot log or edit someone else's time, edit billing, or see cost burn, invoice burn or cost per resource. You don't get the **Leadership** dashboard or **System Configuration**.

### Projects Manager

Everything Projects User has, without the limits: the **Team** and **Project** timesheet views show everyone, and you can approve or reject anyone's timesheet except your own. Projects Manager is also the first role that can log or edit time for someone else, see cost burn, invoice burn and cost per resource, edit billing rates, contracts, target cost and billing type, and run project-admin actions such as customising the tracking layout and generating a PM report. The **Manager** dashboard and **Notifications** (such as timesheets waiting for your review) stay on. It does not include the **Leadership** dashboard or **System Configuration**.

**Manager view**

![The Next PMS sidebar for a manager, with dashboards, projects, and team areas](public/nav-layout/nav-layout-sidebar.png)

1. Account header — the **Next PMS** name, logo, and the person's name (here **Kenji Ito**, whose account also has PMS Leadership, so it shows the **Dashboards** group); opens the account menu.
2. **Search** — opens global search.
3. **Notifications** — opens the notifications tray.
4. **Projects** — opens the projects list.
5. **Tasks** — opens the tasks list.
6. **Dashboards** — the group holding **Manager** and **Leadership** (collapsed here). A Projects Manager without PMS Leadership sees a single **Manager** link in its place.
7. **Timesheet** — the group holding **Personal**, **Team**, and **Projects**.
8. **Allocations** — the group holding **Team** and **Projects**.
9. **Collapse** — narrows the sidebar to an icon rail.

### PMS Leadership

Aimed at people who track delivery across many projects rather than managing a single one. It includes everything Projects Manager has, and adds the organisation-wide **Leadership** dashboard and **System Configuration** settings.

### System Manager

The Frappe administrator role, which has always held **System Configuration** (the app-wide settings). It also opens the rest of Next PMS: the **Team** and **Project** timesheet views (where it can approve or reject anyone's timesheet except its own, and log time for anyone), the **Projects** list and project details, both the **Manager** and **Leadership** dashboards, full **Allocations** access (create and edit), and **Notifications** — so an administrator can reach every area without a separate app role. Like everyone else, a System Manager needs an Employee record to open the app.

## Behaviour & states

- **Access Restricted.** If your login is not linked to an Employee record, Next PMS does not open — it shows an **Access Restricted** page instead of the timesheet. This is an account setup issue, not a role issue: an administrator needs to link your User to an Employee record (or create one) before any part of the app will load. See [FAQ & Troubleshooting](FAQ-and-Troubleshooting) for the fix.
- **The sidebar adapts to your roles.** Areas you cannot reach are removed from the sidebar entirely, so a plain employee sees a short menu and a manager sees a longer one. If you expect an area and it is missing, you are probably missing the role that grants it — ask an administrator to add it.
- **Areas you lack the role for redirect, they are not just hidden.** Removing an area from the sidebar is only half of the gate. If you type or follow a link straight to an area your roles do not grant — a dashboard, the Projects list, a project's detail page — Next PMS does not open it; it sends you to a **Page Not Found** screen instead. The same screen appears for any address that does not match a real page. From there you can return to a part of the app you can reach.

  ![The Page Not Found screen shown when you open an address your roles do not grant](public/roles-access/roles-access-404.png)

  1. **Page not found** — the heading shown in place of the page; the address did not match anything you can open.
  2. **There's nothing at this address.** — the message beneath the heading explaining why the page is empty.
  3. **Go home** — the button that takes you back to a part of the app you can reach.

- **Salary details on the Employee record (Desk).** The stored salary breakdown sits behind a higher access level on the Employee form. **HR Manager** can read and edit it and **PMS Leadership** can read it. Other roles, including **HR User**, **Payroll Manager** and **System Manager**, can't see it unless an administrator also gives them that access level. Employees can still see a summary of their own record.
- **Role changes take effect on your next sign-in.** When an administrator grants or removes a role, sign out and back in (or reload the app) to see the sidebar and pages update to match.
- **View versus edit.** Some areas are visible to everyone but only editable by certain roles — the clearest example is Allocations, which anyone can open but only **Projects User** and above can change. Where you have view-only access, the create and edit controls — and the designation and department filters — are simply not shown.
- **Areas still enforce their own permissions.** Reaching a page is only the first gate. Individual records apply their own rules on top — for example, you can only find and log time against tasks of projects you can read. **Projects User** and above can read every project while a plain employee can read only projects shared with them.
