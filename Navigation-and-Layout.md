# Navigation & Layout

## Introduction

Every Next PMS screen shares the same frame: a fixed left sidebar for moving between areas, a header button that opens an account menu, a global search and a light or dark theme. Every user also gets a [notifications tray](#notifications). This page documents that shared shell. It is shown to everyone who can sign in, on every Next PMS page, so once you know it you can reach anything from anywhere. To open Next PMS, go to `https://<your-site>/next-pms/` in your browser; it opens on your [Personal Timesheet](Personal-Timesheet).

What appears in the sidebar depends on your role. The view shown here is the manager-rich one, with dashboards and team areas; someone who only logs their own time sees a smaller set (see [Roles & Access](Roles-and-Access)).

## What you can do

### The sidebar

The sidebar runs down the left of every page and is how you move between areas. At the top is the account header; below it are the standalone links and the grouped sections, and at the very bottom is the control that narrows the sidebar to icons.

The sidebar as a manager sees it (manager view):

![The Next PMS sidebar with the account header, links, grouped sections, and collapse control](public/nav-layout/nav-layout-sidebar.png)

1. **Account header** — the **Next PMS** name, the product logo, and your employee name (here **Kenji Ito**). Select it to open the [header menu](#header-menu).
2. **Search** — opens [global search](#global-search), the fastest way to jump to any area. You can also open it from the keyboard with `Ctrl+K` (`⌘K` on a Mac).
3. **Notifications** — opens the [notifications tray](#notifications) with alerts raised for you, such as timesheets waiting for review. Shown to everyone.
4. **Projects** — opens the [Projects](Projects) list, filtered to open projects. Shown to a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
5. **Tasks** — opens the [Tasks](Tasks) list.
6. **Dashboards** — a collapsible group (collapsed here) holding the [Manager Dashboard](Manager-Dashboard), the manager's reporting view, and the [Leadership Dashboard](Leadership-Dashboard). When you can reach two or more dashboards, the sidebar shows this group; with only one, it shows that dashboard as a standalone link instead.
   - **Projects User** or **Projects Manager** — only **Manager**, as a standalone link.
   - **PMS Leadership** or **System Manager** — both dashboards, in the **Dashboards** group.
7. **Timesheet** — the group holding three entries.
   - **Personal** — your own timesheet ([Personal Timesheet](Personal-Timesheet)).
   - **Team** — your team's timesheet ([Team Timesheet](Team-Timesheet)), opened filtered to your direct reports.
   - **Projects** — the per-project view ([Project Timesheet](Project-Timesheet)).
8. **Allocations** — the group for resource planning, holding two entries.
   - **Team** — resource planning by team ([Team Allocations](Team-Allocations)).
   - **Projects** — resource planning by project ([Project Allocations](Project-Allocations)).
9. **Collapse** — narrows the sidebar to a slim icon rail to give the page more room; the same control expands it again.

Not shown in the screenshot:

- **Help** — a button at the bottom of the sidebar that opens the [Help panel](#help).
- **Blue dot** — shown on the sidebar logo while a release in [What's new](#whats-new) is unread.

### Header menu

The header menu holds account and app-level actions. Select the account header at the top of the sidebar to open it.

![The account menu opened from the sidebar header, with Apps, Switch To Desk, Settings, What's new, Toggle Theme and Logout](public/nav-layout/nav-layout-headermenu.png)

1. **Apps** — opens the app switcher, for moving to the other apps available on your site.
2. **Switch To Desk** — leaves the Next PMS app and opens Desk (the Frappe admin interface).
3. **Settings** — opens [Settings](Settings), where your profile and the system configuration live. The shortcut `Ctrl+Shift+,` (`⌘⇧,` on a Mac) opens or closes it from anywhere.
4. **What's new** — opens the [What's new](#whats-new) page. It carries a blue dot while a release is unread.
5. **Toggle Theme** — switches the whole app between light and dark theme.
6. **Logout** — signs you out of the site.

### Global search

Global search is a command box that opens over the page, so you can jump to any area by name. Select **Search** in the sidebar or press `Ctrl+K` (`⌘K` on a Mac) to open it.

Start typing to filter, or pick one of the quick-navigation entries. Use the arrow keys to move through the list, `Enter` to open the highlighted entry, and `Esc` to close. The set of entries is role-dependent: everyone gets the four baseline entries, and certain roles add extra entries into the areas they can reach, so a manager's search lists more destinations than a plain employee's.

![Global search opened over the page with quick-navigation entries](public/nav-layout/nav-layout-search.png)

1. **Search or type a command** — the search box. Type part of an area's name to filter the list.
2. **Timesheet - Personal** — a quick-navigation entry that jumps straight to your personal timesheet. Shown to everyone.
3. **Allocations - Team** — a quick-navigation entry that jumps to the team allocations view. Shown to everyone.
4. **Tasks** — a quick-navigation entry that jumps to the tasks list. Shown to everyone.

Also in this view:

- **Allocations - Project** — jumps to the project allocations view. Shown to everyone.
- **What's new** — jumps to the [What's new](#whats-new) page, when release notes are available.
- **Dashboard - Leadership** — jumps to the [Leadership Dashboard](Leadership-Dashboard). Shown to a **PMS Leadership** or **System Manager**; this is not a default entry.
- **Dashboard - Manager** — jumps to the [Manager Dashboard](Manager-Dashboard). Shown to a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
- **Projects** — jumps to the projects list. Shown to a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
- **Timesheet - Team** and **Timesheet - Projects** — the role-conditional timesheet entries, covered in the next screenshot.

Typing part of an area's name reveals every destination your roles grant. In the next screenshot, a manager who holds Projects User or above types `Timesheet` and sees three entries; a plain employee typing the same word would see only the first.

![Global search filtered to "Timesheet", showing the role-conditional Team and Projects entries alongside the baseline Personal entry](public/nav-layout/nav-layout-search-roles.png)

1. **Search or type a command** — the search box, here filtered by typing `Timesheet`.
2. **Timesheet - Personal** — the baseline entry, shown to everyone.
3. **Timesheet - Team** — a role-conditional entry that jumps to the team timesheet view, filtered to your direct reports, shown to a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
4. **Timesheet - Projects** — a role-conditional entry that jumps to the per-project timesheet view, shown to a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.

### Notifications

The notifications tray lists your unread alerts, newest first, and takes you to the screen each one is about. Select **Notifications** in the sidebar, or **See all** on a dashboard's **Notifications** card, to open it; the tray slides in from the left. Each entry shows a title, how long ago it arrived and a short message, and selecting it marks it as read and takes you to the matching screen.

![The notifications tray with alerts raised for the user](public/nav-layout/nav-layout-notifications.png)

1. **Notifications tray** — the panel of alerts raised for you, listed newest first.
2. **Notification item** — a single alert, here **Timesheets to review** (**You have 8 timesheets to review between 07/04/2026 and 10/12/2026**), with its relative time (**14 hours ago**) and message; unread items carry a blue dot. The tray lists many alerts of this kind, newest first, starting at **14 hours ago** and going back several days. Alerts about AI-generated allocations for a deal sit in the same list, with a folder icon.
3. **Mark all as read** — the double-check icon next to **×**; clears the unread markers on every alert in one action, so they leave the tray.

Also in this view:

- **Close** — the **×** icon; dismisses the tray and returns you to the page.
- **Leave request** — when a new leave request is created (it starts as an **Open** request, before anyone approves it), the employee's leave approver, their reporting manager and anyone listed under **Notify Users** get one **Leave request** alert, for example **Priya Nair requested leave from 12/10/2026 to 14/10/2026**. You are not notified of your own request. Selecting the alert opens the [Manager Dashboard](Manager-Dashboard#timesheets-and-upcoming-time-offs), where the employee's reporting manager approves or rejects the request in **Upcoming time-offs**. Anyone else who was notified sees the row with the **✓** and **✕** buttons disabled; hovering them explains that only the reporting manager can act. An approver who isn't the reporting manager or a notified user, or who can't open the Manager Dashboard, is taken to the request in Desk instead. Disabled users and users without access to Notifications get no alert, and **Notify Users** appears only if your leave form has that field. The alert leaves the tray once the request is approved, rejected or withdrawn.

### Help

Select **Help** at the bottom of the sidebar to open the Help panel. It floats beside the sidebar, moves with it when you collapse it, and stays open while you move between pages.

![The Help panel open on the Personal timesheet, with the On this page and Everywhere groups of tips](public/nav-layout/nav-layout-help.png)

1. **Help** — the button at the bottom of the sidebar that opens the panel.
2. **Close help** — the **×** at the top right of the panel.
3. **On this page** — tips for the page you are on. A play icon marks a tip that has an animation; a lightbulb marks one without, in either group.
4. **Everywhere** — tips that apply on every page.

More about the panel:

- **On this page** — tips for the page you are on. On a project, the tips follow the open tab.
- **Everywhere** — tips that apply on every page.
- **Tips** — select a tip to open its text and numbered steps. Many have a short looping animation that shows the task being done, with play and pause, replay, a seek bar and an enlarge button.
- Tips that need a role you don't have are hidden. A page with no tips shows **No tips for this page yet.** Select **Close help** to close the panel.

Next to many labels, columns and figures you will also see an **(i)** icon. Hover over it for a short explanation, and where it helps, the formula, a legend or a link to this wiki. It appears on most pages, for example the dashboards, the timesheets, Settings, notifications, the allocations pages and dialogs, Tasks, the Projects list and its saved views, and the Project Detail tabs and sidebar.

### What's new

**What's new** lists the release notes for Next PMS, newest first, up to the version installed on your site. Open it from the [header menu](#header-menu) or from [global search](#global-search); its address is `/next-pms/whats-new`.

![The What's new page with the latest release expanded and older releases collapsed](public/nav-layout/nav-layout-whats-new.png)

1. **What's new** — the page title.
2. **You're on v2.17.0** — the version installed on your site.
3. **Latest** — the badge on the newest release, which is expanded.
4. **Release cards** — the older releases, collapsed under the latest one; each shows its version and date, and selecting one expands it.

More about the page:

- The latest release is expanded and carries a **Latest** badge; select an older release's header to expand it. Each release shows its date, and the top right reads which version you are on, for example **You're on v2.17.0**.
- A blue dot shows on the sidebar logo and on the **What's new** menu item while a release is unread. Opening the page clears both, and they stay cleared.
- The notes are read from the Next PMS releases on GitHub. They are fetched each time the site is updated, and again when you open the app if none are saved yet. If a later fetch fails, the notes already saved stay; the menu item, the search entry and the dots are hidden only when no notes have been saved, for example when the server can't reach GitHub.
- The page shows a loading state, an empty state, and an error with **Retry**.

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
- The **Timesheet** section becomes a collapsible group (**Personal**, **Team**, **Projects**) only for a **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**. Everyone else has only their own timesheet, so they see a single **Timesheet** link rather than a group. The **Dashboards** group follows the same idea (see **Dashboards** in [The sidebar](#the-sidebar)).
- The grouped sections (**Dashboards**, **Timesheet**, **Allocations**) expand and collapse independently when you select their headings, so you can keep only the groups you use open.
- **Collapse** narrows the sidebar to an icon-only rail and back, without losing your place.
- The notifications tray lists unread alerts only, newest first, each marked by a blue dot. An alert leaves the tray once it is read, after you select it or select **Mark all as read**. With no alerts at all, the tray reads **No notifications yet.**; once every alert is read, it is empty.
- **Emails with alerts** — **Risk assigned**, **Growth initiative assigned** and **New project note** alerts also arrive by email; other alerts are tray-only, though an @-mention also sends Frappe's mention email ([Integrations](Integrations)). **New project note** goes to the project's [subscribers](Project-Detail#subscribe-to-new-notes) and its Account Manager. If the email fails, the alert still arrives.
- The theme choice made with **Toggle Theme** persists across pages and sessions until you change it again.

## Roles & permissions

The shell is shown to everyone who can sign in, but the sidebar and search adapt to your role: the management groups and their extra entries appear only for the roles that grant them.

- **Sidebar:**
  - **Search**, **Notifications**, **Tasks** and the **Allocations** group (**Team** and **Projects**) — everyone.
  - **Projects** — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
  - **Timesheet** group (**Personal**, **Team**, **Projects**) — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**. Everyone else gets a single **Timesheet** link.
  - **Leadership** — **PMS Leadership** or **System Manager**. **Manager** — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**. Two dashboards show as a **Dashboards** group; one shows as a standalone link. So a **PMS Leadership** or **System Manager** gets the **Dashboards** group, and a **Projects User** or **Projects Manager** a standalone **Manager**.
- **Global search:** each entry is shown to exactly the roles that can open its page.
  - **Timesheet - Personal**, **Allocations - Team**, **Allocations - Project** and **Tasks** — everyone.
  - **Dashboard - Manager** — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
  - **Projects** — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
  - **Timesheet - Team** and **Timesheet - Projects** — **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
  - **Dashboard - Leadership** — **PMS Leadership** or **System Manager**.

For the full breakdown of what each role sees and can do, see [Who can see what](Roles-and-Access#who-can-see-what).
