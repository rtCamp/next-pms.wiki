# Project Allocations

## Introduction

Project Allocations is the project-centric view of the allocation timeline. Instead of listing people, it lists projects, and each row shows who is booked on that project and how much of their time is committed to it, across a stretch of dates. It answers the question a delivery lead asks for each project: who is on this project, and how much. Open it from the sidebar at **Allocations › Projects**, next to **Team**; in the page's view switcher the same view is called **Project**.

Every signed-in user can open the page and read the plan. The controls that change it — creating, editing and deleting allocations, along with the extra filters — are reserved for the roles that manage resourcing: **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager**. It is the twin of [Team Allocations](Team-Allocations) and shares the same booking workflow, so this page covers what differs and links there for the shared behaviour.

## What you can do

### Toolbar

The bar across the top of the page carries the breadcrumb and view switcher, the search and filter controls, the date navigation, and the button that starts a new allocation.

![Project Allocations overview with the toolbar, projects column, and date axis](public/allocations-project/allocations-project-overview.png)

1. **Search project** — filters the project list to those whose name matches what you type.
2. **This quarter** — the duration selector, which sets how much time the grid shows at once and how far the arrows jump. It offers exactly three spans: **This week**, **This month** and **This quarter** (the default).
3. **Allocation type** — filters the grid by allocation type. Available to **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**. Its options are listed below.
   - **Confirmed only** — confirmed allocations only.
   - **Tentative only** — tentative allocations only.
   - **AI created only** — allocations created by the AI allocation service.
   - **Billable only** — billable allocations only.
   - **Non-billable only** — non-billable allocations only.
4. **‹ / Today / ›** — the date navigation: **‹** (previous) and **›** (next) move the visible window back and forth, and **Today** jumps it back to the current period.
5. **Filter** — opens additional filters for the list. Available to **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**. Its fields are listed below.
   - **Tag**.
   - **Customer**.
   - **Billing Type**.
   - **Project Type**.
   - **Project Manager**.
   - It counts and clears active filters as on [Team Allocations](Team-Allocations#toolbar).
6. **Add allocation** — opens the **Add allocation** dialog to book a person onto a project. Shown only to **Projects User**, **Projects Manager**, **PMS Leadership** or **System Manager**.
7. **Project** — the view switcher; select it to move between the **Team** and **Project** views.
8. **Projects** — the left column: each project with its allocation date range and customer, such as **Dec 7 - Mar 14 · Beacon …**.
9. **Dec 14 - 18** — the date axis, as on [Team Allocations](Team-Allocations#toolbar).

### The projects grid

The grid fills the page below the toolbar and shows, period by period, how much time is booked on each project. Each project is one row: the left column names the project, with its date range and customer beneath it, and the rest of the row is a calendar split into the periods set by the duration selector, with the day numbers underneath each period.

| Element | Description |
| --- | --- |
| Allocation bar | The block inside a project's row for a stretch of days, labelled with the booked hours for that period, such as **20h / week** or **45h / week**. A striped lower edge, as on **70h / week**, marks a tentative booking. |
| Expand | The chevron at the start of each project row. Opening it reveals the individual members booked on that project, each with their own allocation bar, followed by an **Add member** sub-row (for resourcing roles) for booking another person onto the project. Member rows expand the same way on [Team Allocations](Team-Allocations#expanding-a-member-row). |
| Allocation summary | Hover a booked bar for its details card. See [The allocation summary card](#the-allocation-summary-card). |
| Inline editing | With edit rights, you can drag across empty cells in a row to start a new allocation, which opens a prefilled **Add allocation** dialog. You can also drag a booked bar's edge to resize it, then **Save** or **Cancel** the change. See [Inline editing](Team-Allocations#inline-editing). |

### The allocation summary card

It works like the [Team Allocations card](Team-Allocations#the-allocation-summary-card), but each entry is headed by the member, not the project.

![The allocation summary card open over a project bar, with the member, the Open employee link, details and actions highlighted](public/allocations-project/allocations-project-card.png)

1. **Ivan Petrov** — the booked member.
2. **Open employee** — the ↗ icon; opens the member's employee record in Desk in a new tab.
3. **Jan 11, 2027 – Jan 15, 2027** — the dates of the hovered stretch.
4. **8h/day (40 hours)** — hours per day, with the total in brackets.
5. **Confirmed · Billable** — the booking's status and billing.
6. **Created on Jun 30** — when it was created or last edited, and by whom (hover the avatar).
7. **Edit allocation / Delete allocation** — edits or deletes the booking.

Items 2 and 7 are for resourcing roles only.

Not shown in the screenshot:

- **Add** — opens [Add allocation](#add-allocation) prefilled with the project, customer and hovered dates (resourcing roles only).
- When several members are booked in the hovered stretch, the card lists each of them.
- **Note** — the allocation's note, shown below the status line when it has one. Line breaks are kept; a note longer than four lines is cut off, and hovering over the text shows all of it. An empty note shows no row.

### Add allocation

The **Add allocation** dialog books one person onto one project. Select **Add allocation** in the toolbar to open it. It is the same form documented field by field on [Team Allocations](Team-Allocations#add-allocation). The only difference here is field order: **Project** and **Customer** are asked for first, then **Employee**, since the page is organised by project.

The annotated screenshot below shows the dialog in **One time** mode; switching to **Recurring** adds a **Repeat for** field and includes the repeats in **Total hours**.

![The Add allocation dialog in One time mode with its fields highlighted](public/allocations-project/allocations-project-addalloc.png)

1. **Project** — the project the person is booked onto (required).
2. **Customer** — the customer the project belongs to.
3. **Employee** — the person being booked (required).
4. **One time / Recurring** — whether the allocation is a single stretch or repeats on a schedule.
5. **Include weekends** — whether weekend days are counted. It is shown only when the site allows weekend entries, or when the allocation being edited already includes weekends, so it is not visible in the screenshot.
6. **Include holidays** — books holidays and leave at full hours; see [Holidays and leave](Team-Allocations#holidays-and-leave).
7. **Start and end date** — the range the allocation covers (required).
8. **Hours / day** — hours booked each day, as an HH:MM value (required).
9. **Total hours** — the total hours the allocation adds up to, calculated for you.
10. **Mark as non-billable** — records the allocation as non-billable.
11. **Note** — a free-text note about the allocation.
12. **Mark as tentative** — marks the booking as provisional.
13. **Allocate** — creates the allocation and closes the dialog.

Also in this view:

- **Days to include** — the heading above **Include weekends** and **Include holidays**.

## How to use

### See who is booked on a project

1. In the sidebar, select **Allocations**, then **Projects**.
2. Open **This quarter** (the duration selector) and select the span you want to plan across: **This week**, **This month** or **This quarter**.
3. Use **‹**, **Today** and **›** to move the window to the dates you care about.
4. Type a name in **Search project**, or narrow the list with **Allocation type** and **Filter**.
5. Read each row's bars to see who is booked and for how much, such as **20h / week**.
6. Select a project's **Expand** chevron to see the individual members on it, each with their own bar and an **Add member** sub-row.

### Book someone onto a project

1. Select **Add allocation** in the toolbar.
2. Select the **Project** and the **Employee**.
3. Select **One time** or **Recurring**.
4. Set the **Start and end date** and the **Hours / day**.
5. For a recurring booking, set **Repeat for**.
6. Under **Days to include**, select **Include weekends** (if shown) or **Include holidays** if the person should be booked on those days too.
7. Optionally type a **Note**, and select **Mark as non-billable** or **Mark as tentative** if they apply.
8. Select **Allocate**.

The allocation is created and the dialog closes.

### Change a booking

1. Hover over the booking's bar in the grid to open its [summary card](#the-allocation-summary-card).
2. Select **Edit allocation** (the pencil icon) on the card. The form opens, titled **Edit allocation**.
3. Change the fields you need.
4. Select **Save Changes**.

To vary the hours day by day, select the **Edit Schedule** link in the form instead, as described on [Team Allocations](Team-Allocations#edit-schedule). For a recurring allocation, or one whose schedule was already edited, **Save Changes** stays disabled and **Edit Schedule** is the only way to change it.

### Resize a booking on the grid

1. Drag the edge of a booked bar in the grid.
2. Select **Save** to commit the change, or **Cancel** to drop it.

## Behaviour & states

- Each allocation bar is labelled with the hours booked for that period, such as **20h / week** or **45h / week**, so you can read a project's demand at a glance.
- Expanding a project row lets you see and change the make-up of the project's team.
- When a new or edited allocation would book someone beyond their capacity, the dialog shows an over-allocation warning naming the days affected, so you can adjust the hours before saving.
- [Recurring allocations and schedules](Team-Allocations#recurring-allocations-and-schedules), [holidays and leave](Team-Allocations#holidays-and-leave) and [the Save Changes guard](Team-Allocations#the-save-changes-guard) work as on Team Allocations.
- A project with no bookings in the visible window still appears as a row with an empty calendar, so you can spot projects that are not yet staffed.
- When no projects match the current search and filters, the grid displays a **No Data** message in place of the rows.

## Roles & permissions

- The Allocations pages are open to every signed-in user, so anyone can open **Projects** and read who is booked on each project.
- Creating, editing and deleting allocations is limited to the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles. Allocations created by AI are the exception: only **PMS Leadership** and **System Manager** can approve, edit, drag or delete them. Users without one of these roles do not see the **Add allocation** button or the **Add member** sub-row, cannot open the edit, delete or **Add** actions from a booking, and cannot drag on the grid.
- **Customer** in the **Add allocation** dialog is read-only for every role; it fills in from the project.
- The extra list controls — **Allocation type** and **Filter** — are shown only to those same resourcing roles.
- The ↗ **Open employee** link on a booking's [summary card](#the-allocation-summary-card) is also shown only to those same resourcing roles.
- **Search project**, the **This quarter** duration selector and the date navigation are available to everyone, so any user can search and move around the plan even without edit rights.
- For how these roles map across the whole app, see [Who can see what](Roles-and-Access#who-can-see-what).
