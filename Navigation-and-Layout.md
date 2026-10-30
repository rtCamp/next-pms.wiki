# Navigation & Layout

## Introduction

Every Next PMS screen shares the same frame: a fixed left sidebar for moving between areas, a header button that opens an account menu, a global search and a light or dark theme. Users with the **Delivery Manager**, **Delivery User**, **Projects Manager**, **Projects User** or **System Manager** role also get a [notifications tray](#notifications). This page documents that shared shell. It is shown to everyone who can sign in, on every Next PMS page, so once you know it you can reach anything from anywhere. To open Next PMS, go to `https://<your-site>/next-pms/` in your browser; it opens on your [Personal Timesheet](Personal-Timesheet).

What appears in the sidebar depends on your role. The view shown here is the manager-rich one, with dashboards and team areas; someone who only logs their own time sees a smaller set (see [Roles & Access](Roles-and-Access)).

## What you can do

### The sidebar

The sidebar runs down the left of every page and is how you move between areas. At the top is the account header; below it are the standalone links and the grouped sections, and at the very bottom is the control that narrows the sidebar to icons.

The sidebar as a manager sees it (manager view):

![The Next PMS sidebar with the account header, links, grouped sections, and collapse control](public/nav-layout/nav-layout-sidebar.png)

1. **Account header** — the **Next PMS** name, the product logo, and your employee name (here **Marcus Reed**). Select it to open the [header menu](#header-menu).
2. **Search** — opens [global search](#global-search), the fastest way to jump to any area. You can also open it from the keyboard with `Ctrl+K` (`⌘K` on a Mac).
3. **Notifications** — opens the [notifications tray](#notifications) with alerts raised for you, such as timesheets waiting for review. Shown to a **Delivery Manager**, **Delivery User**, **Projects Manager**, **Projects User** or **System Manager**.
4. **Projects** — opens the [Projects](Projects) list, filtered to open projects. Shown to a **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**.
5. **Tasks** — opens the [Tasks](Tasks) list.
6. **Manager** — a standalone link to the [Manager Dashboard](Manager-Dashboard), the manager's reporting view. When you can reach two or more dashboards (for example, you also hold a delivery role that opens the [Leadership Dashboard](Leadership-Dashboard)), the sidebar shows a collapsible **Dashboards** group holding them instead; with only one, it is a standalone link like this.
   - **Projects Manager** or **Projects User**, with no other dashboard role — only **Manager**, as a standalone link.
   - **Delivery User**, with no other dashboard role — only **Leadership**, as a standalone link.
   - **Delivery Manager**, **Timesheet Manager** or **System Manager** — both dashboards, in the **Dashboards** group.
7. **Timesheet** — the group holding three entries.
   - **Personal** — your own timesheet ([Personal Timesheet](Personal-Timesheet)).
   - **Team** — your team's timesheet ([Team Timesheet](Team-Timesheet)), opened filtered to your direct reports.
   - **Projects** — the per-project view ([Project Timesheet](Project-Timesheet)).
8. **Allocations** — the group for resource planning, holding two entries.
   - **Team** — resource planning by team ([Team Allocations](Team-Allocations)).
   - **Projects** — resource planning by project ([Project Allocations](Project-Allocations)).
9. **Collapse** — narrows the sidebar to a slim icon rail to give the page more room; the same control expands it again.

### Header menu

The header menu holds account and app-level actions. Select the account header at the top of the sidebar to open it.

![The account menu opened from the sidebar header, with Apps, Switch To Desk, Settings, Toggle Theme and Logout](public/nav-layout/nav-layout-headermenu.png)

1. **Apps** — opens the app switcher, for moving to the other apps available on your site.
2. **Switch To Desk** — leaves the Next PMS app and opens Desk (the Frappe admin interface).
3. **Settings** — opens [Settings](Settings), where your profile and the system configuration live.
4. **Toggle Theme** — switches the whole app between light and dark theme.
5. **Logout** — signs you out of the site.

### Global search

Global search is a command box that opens over the page, so you can jump to any area by name. Select **Search** in the sidebar or press `Ctrl+K` (`⌘K` on a Mac) to open it.

Start typing to filter, or pick one of the quick-navigation entries. Use the arrow keys to move through the list, `Enter` to open the highlighted entry, and `Esc` to close. The set of entries is role-dependent: everyone gets the four baseline entries, and certain roles add extra entries into the areas they can reach, so a manager's search lists more destinations than a plain employee's.

![Global search opened over the page with quick-navigation entries](public/nav-layout/nav-layout-search.png)

1. **Search or type a command** — the search box. Type part of an area's name to filter the list.
2. **Timesheet - Personal** — a quick-navigation entry that jumps straight to your personal timesheet. Shown to everyone.
3. **Allocations - Team** — a quick-navigation entry that jumps to the team allocations view. Shown to everyone.
4. **Tasks** — a quick-navigation entry that jumps to the tasks list. Shown to everyone.

Also in this view:

- **Allocations - project** — jumps to the project allocations view. Shown to everyone.
- **Dashboard - Manager** — jumps to the [Manager Dashboard](Manager-Dashboard). Shown to a **Projects Manager**, **Projects User**, **Delivery Manager**, **Timesheet Manager** or **System Manager**.

Not shown in the screenshot:

- **Dashboard - Leadership** — jumps to the [Leadership Dashboard](Leadership-Dashboard). Shown to a **Delivery Manager**, **Delivery User**, **Timesheet Manager** or **System Manager**; this is not a default entry.
- **Projects** — jumps to the projects list. Shown to a **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**.

Typing part of an area's name reveals every destination your roles grant. In the next screenshot, a manager who holds the Timesheet Manager role types `Timesheet` and sees three entries; a plain employee typing the same word would see only the first.

![Global search filtered to "Timesheet", showing the role-conditional Team and Projects entries alongside the baseline Personal entry](public/nav-layout/nav-layout-search-roles.png)

1. **Search or type a command** — the search box, here filtered by typing `Timesheet`.
2. **Timesheet - Personal** — the baseline entry, shown to everyone.
3. **Timesheet - Team** — a role-conditional entry that jumps to the team timesheet view, filtered to your direct reports, shown to a **Timesheet Manager**, **Timesheet User**, **Projects Manager**, **Delivery Manager** or **System Manager**.
4. **Timesheet - Projects** — a role-conditional entry that jumps to the per-project timesheet view, shown to a **Timesheet Manager**, **Timesheet User**, **Projects Manager**, **Delivery Manager** or **System Manager**.

### Notifications

The notifications tray lists your unread alerts, newest first, and takes you to the screen each one is about. Select **Notifications** in the sidebar, or **See all** on a dashboard's **Notifications** card, to open it; the tray slides in from the left. Each entry shows a title, how long ago it arrived and a short message, and selecting it marks it as read and takes you to the matching screen.

![The notifications tray with alerts raised for the user](public/nav-layout/nav-layout-notifications.png)

1. **Notifications tray** — the panel of alerts raised for you, listed newest first.
2. **Notification item** — a single alert, here **Timesheets to review** (**You have 2 timesheets to review between 22/09/2026 and 23/09/2026**), with its relative time and message; unread items carry a blue dot. The tray holds three alerts, each **11 minutes ago**: this one and two **Project health update** items (**Project health for Lumina — Storefront Revamp is now Amber** and **Project health for Lumina — Fleet Dashboard is now Red**).
3. **Mark all as read** — the double-check icon next to **×**; clears the unread markers on every alert in one action, so they leave the tray.

Also in this view:

- **Close** — the **×** icon; dismisses the tray and returns you to the page.

### Theme

The theme sets how the whole shell is coloured. Next PMS runs in a light theme by default and has a matching dark theme, which recolours the sidebar, header and page content while keeping the same layout. Select **Toggle Theme** in the [header menu](#header-menu) to switch between them; your choice is remembered on your next visit.

![The Next PMS shell in dark theme](public/nav-layout/nav-layout-dark.png)

The same shell after choosing **Toggle Theme** in the header menu: the sidebar, header and page content are recoloured for dark mode while the layout stays the same. This is the one dark-theme example in the wiki; every other page is shown in the light theme.

## How to use

### Move to another area

Select the area's link in the sidebar. To jump to an area by name instead, use global search:

1. Press `Ctrl+K` (`⌘K` on a Mac), or select **Search** in the sidebar.
2. Type part of the area's name, or use the arrow keys to move to the entry you want.
3. Press `Enter` to open the highlighted entry.

### Check your alerts

1. Select **Notifications** in the sidebar.
2. Select an item to go to the relevant screen, or select **Mark all as read** to clear the unread markers.

### Switch between light and dark theme

1. Select the account header at the top of the sidebar.
2. Select **Toggle Theme**.

### Give the page more room

1. Select **Collapse** at the bottom of the sidebar.
2. To restore the full sidebar, select it again.

## Behaviour & states

- The shell is the same on every Next PMS page; only the main content to the right of the sidebar changes as you navigate.
- The sidebar is role-dependent: the dashboard links, the **Timesheet** group and their extra entries appear only for the roles that grant them, while the **Allocations** group is shown to every employee. The view here is the manager-rich one; a team member who only logs time sees a smaller sidebar.
- The **Timesheet** section becomes a collapsible group (**Personal**, **Team**, **Projects**) only for a **Timesheet Manager**, **Timesheet User**, **Projects Manager**, **Delivery Manager** or **System Manager**. Everyone else has only their own timesheet, so they see a single **Timesheet** link rather than a group. The **Dashboards** group follows the same idea (see **Manager** in [The sidebar](#the-sidebar)).
- The grouped sections (**Dashboards**, **Timesheet**, **Allocations**) expand and collapse independently when you select their headings, so you can keep only the groups you use open.
- **Collapse** narrows the sidebar to an icon-only rail and back, without losing your place.
- The notifications tray lists unread alerts only, newest first, each marked by a blue dot. An alert leaves the tray once it is read, after you select it or select **Mark all as read**. With no alerts at all, the tray reads **No notifications yet.**; once every alert is read, it is empty.
- **Emails with alerts** — **Risk assigned**, **Growth initiative assigned** and **New project note** alerts also arrive by email; other alerts are tray-only, though an @-mention also sends Frappe's mention email ([Integrations](Integrations)). **New project note** goes to the project's [subscribers](Project-Detail#subscribe-to-new-notes) and its Account Manager. If the email fails, the alert still arrives.
- The theme choice made with **Toggle Theme** persists across pages and sessions until you change it again.

## Roles & permissions

The shell is shown to everyone who can sign in, but the sidebar and search adapt to your role: the management groups and their extra entries appear only for the roles that grant them.

- **Sidebar:**
  - **Search**, **Tasks** and the **Allocations** group (**Team** and **Projects**) — everyone.
  - **Notifications** — **Delivery Manager**, **Delivery User**, **Projects Manager**, **Projects User** or **System Manager**.
  - **Projects** — **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**.
  - **Timesheet** group (**Personal**, **Team**, **Projects**) — **Timesheet Manager**, **Timesheet User**, **Projects Manager**, **Delivery Manager** or **System Manager**. Everyone else gets a single **Timesheet** link.
  - **Leadership** — **Delivery Manager**, **Delivery User**, **Timesheet Manager** or **System Manager**. **Manager** — **Projects Manager**, **Projects User**, **Delivery Manager**, **Timesheet Manager** or **System Manager**. Two dashboards show as a **Dashboards** group; one shows as a standalone link. So a **Delivery Manager**, **Timesheet Manager** or **System Manager** gets the **Dashboards** group, a **Projects Manager** or **Projects User** a standalone **Manager**, and a **Delivery User** a standalone **Leadership**, unless another role adds the second dashboard.
- **Global search:** each entry is shown to exactly the roles that can open its page.
  - **Timesheet - Personal**, **Allocations - Team**, **Allocations - project** and **Tasks** — everyone.
  - **Dashboard - Manager** — **Projects Manager**, **Projects User**, **Delivery Manager**, **Timesheet Manager** or **System Manager**.
  - **Projects** — **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**.
  - **Timesheet - Team** and **Timesheet - Projects** — **Timesheet Manager**, **Timesheet User**, **Projects Manager**, **Delivery Manager** or **System Manager**.
  - **Dashboard - Leadership** — **Delivery Manager**, **Delivery User**, **Timesheet Manager** or **System Manager**.

For the full breakdown of what each role sees and can do, see [Who can see what](Roles-and-Access#who-can-see-what).
