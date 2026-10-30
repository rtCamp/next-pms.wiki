# Leadership Dashboard

## Introduction

The Leadership Dashboard is the organisation-level delivery and finance overview in Next PMS. It is for delivery leadership: users with the **Delivery Manager**, **Delivery User**, **Timesheet Manager** or **System Manager** role. Open it by selecting **Leadership** in the sidebar; if you can open more than one dashboard, **Leadership** sits inside a **Dashboards** group. The breadcrumb at the top of the page reads **Dashboard / Leadership**.

The dashboard brings revenue, cost and profit margin, resource utilisation, forecasting and allocation coverage together on one screen, so delivery leadership can read the health of the business at a glance. It is meant for the people who steer delivery across the whole organisation rather than a single team or project, and it is typically the first place they look at the start of a review or planning cycle. The page is read-only and analytical: every card summarises organisation-wide delivery or finance data, and most cards carry a small filter (a month, a set of roles or a project) so you can narrow what you are looking at. The content scrolls as one long column, so widgets lower down the page come into view as you scroll.

## What you can do

### Greeting

The greeting confirms who is signed in. It reads **Hey, {name}**, showing your first name, sits above the cards and carries no controls.

### Key performance indicators

The three KPI cards along the top summarise the money view — revenue, cost and profit margin — for a month you choose.

![Leadership Dashboard top for Elena Fischer, with the Revenue, Cost and Profit margin cards for September 2026 and the month selector highlighted](public/dashboard-leadership/dashboard-leadership-top.png)

1. **Revenue** — total revenue recognised in the selected month.
2. **Cost** — total cost in the selected month.
3. **Profit margin** — profit margin for the selected month, as a percentage.
4. **September 2026** — picks the month for all three cards; defaults to last month and is remembered in this browser.

### Heatmap

The heatmap shows allocation coverage by role, as on the Manager Dashboard; see [the allocation coverage heatmap](Manager-Dashboard#heatmap).

### Notifications

The **Notifications** card lists your unread alerts, as on the Manager Dashboard; see [the Notifications card](Manager-Dashboard#notifications).

### Leadership stat cards

The four leadership stat cards give quick delivery counts; two of them also open a filtered Projects list when you select them.

![Leadership Dashboard middle with the Active billable projects, At risk projects, Members without allocation and Non-billable hours logged stat cards highlighted, between the heatmap and the utilisation and forecast cards](public/dashboard-leadership/dashboard-leadership-mid.png)

1. **Active billable projects** — open, billable projects; select it to open the [Projects](Projects) list filtered to them.
2. **At risk projects** — open projects with a red or amber [RAG](RAG-Statistics) status; select it to open them in the Projects list.
3. **Members without allocation** — active employees whose confirmed allocations fall short of their working hours on any working day in the last 30 days (shown as **this month**).
4. **Non-billable hours logged** — non-billable hours logged across all timesheets in the last 31 days, including today (shown as **this month**).

### Utilised time in the past 30 days

**Utilised time in the past 30 days** shows how logged time splits between billable and non-billable work. It is a donut chart with two parts, **Billable hours** and **Non-billable hours**, and the percentage for each is shown beside the legend.

| Control | Description |
| --- | --- |
| **All roles** | Roles filter for the utilisation figures; narrows the chart to selected roles. |
| **Billable hours** | Share of the last 30 days spent on billable work. |
| **Non-billable hours** | Share of the last 30 days spent on non-billable work. |

### Forecast breakdown for the next month

**Forecast breakdown for the next month** shows how the coming month's capacity is expected to be used, as a bar with three parts:

| Control | Description |
| --- | --- |
| **All roles** | Roles filter for the forecast; narrows the breakdown to selected roles. |
| **Allocated hours** | Share of next month's capacity already firmly allocated. |
| **Tentatively allocated hours** | Share allocated tentatively and not yet confirmed. |
| **Unallocated hours** | Share still free to allocate. |

### Calendar timeline

The calendar timeline shows project milestones and touchpoints by day, as on the Manager Dashboard; see [the Calendar timeline](Manager-Dashboard#calendar).

![Leadership Dashboard foot with the calendar timeline on Oct 19 – Nov 1, 2026, its range label, previous, Today and next buttons, All projects filter and day grid highlighted](public/dashboard-leadership/dashboard-leadership-bottom.png)

1. **Oct 19 – Nov 1, 2026** — the visible two-week range; select it to pick a new start date.
2. **‹** — goes to the previous range.
3. **Today** — returns to the current range.
4. **›** — goes to the next range.
5. **All projects** — filters the calendar by project.
6. **Day grid** — each milestone or touchpoint is a pill on its start date; today is highlighted.

## How to use

### Open the Leadership Dashboard

1. If your sidebar shows a **Dashboards** group (you can open two or more dashboards), expand it.
2. Select **Leadership**.

### Review the money view for a month

1. On the KPI cards, open the month selector.
2. Select the reporting month you want.
3. Read **Revenue**, **Cost** and **Profit margin**.

### Check allocation coverage by role

1. Open the **Heatmap** role multiselect.
2. Select the roles you care about.
3. Read allocation coverage against the heatmap legend.

### Read the current delivery position

1. Scan the leadership stat cards: **Active billable projects**, **At risk projects**, **Members without allocation** and **Non-billable hours logged**.

### Review utilisation and next month's forecast

1. Scroll down to **Utilised time in the past 30 days** and **Forecast breakdown for the next month**.
2. Adjust the **All roles** filter on each to slice the figures by role.

### Inspect milestones and touchpoints day by day

1. Scroll to the calendar timeline at the foot of the page.
2. Move through time with **‹** (Previous range), **Today** and **›** (Next range).
3. Narrow the view with **All projects**.

### Act on outstanding work

1. In the **Notifications** card, select an item to open it, or select **See all** to work through everything that needs attention, such as timesheets to review.

## Behaviour & states

- Cards render values for the selected period, including zero. Most figures are cached on the server for performance, so a recent change can take a while to show. A zero — an empty forecast reading **100% Unallocated**, for instance — is a real reported value, not an error state.
- **Revenue** and **Cost** are shown in USD. Amounts in a currency with no exchange rate to USD count as 0.
- The utilisation donut always renders, even with no data. When nothing has been logged in the last 30 days, it shows a full grey ring, and the **Billable hours** / **Non-billable hours** legend still lists both, at **0%**. "No utilisation data" exists only as a screen-reader label on the empty donut; it is not a visible message that replaces the chart.
- When no roles match the current filter, the heatmap grid reads **No allocation data for this period.**
- The **Notifications** card shows unread notifications only, ordered most recent first with relative timestamps. **See all** opens the [notifications tray](Navigation-and-Layout#notifications); when there are none, the card reads **No notifications yet.**
- The filters are independent, and changing one does not change the others:
  - The month selector drives only the KPI cards.
  - The roles filters on the heatmap, utilisation and forecast are separate from each other.
  - The **All projects** filter drives only the calendar timeline. Your selection is remembered in this browser and shared with the Manager Dashboard calendar.
- The page scrolls as a single column. The KPI cards, heatmap and notifications sit at the top; the stat cards, utilisation and forecast in the middle; and the calendar timeline at the foot.
- In the calendar timeline the current day is highlighted, and **Today** always brings that day back into view.

## Roles & permissions

The Leadership Dashboard is gated to the **Delivery Manager**, **Delivery User**, **Timesheet Manager** and **System Manager** roles: only they see **Leadership** in the sidebar, and anyone else who opens the page is sent to the not-found page. It is an organisation-wide delivery and finance view — revenue, cost and margin, utilisation, forecasting and allocation coverage — so it is deliberately limited to these roles.

In global search, the **Dashboard - Leadership** entry is shown to the same four roles, so everyone who sees the entry can open the dashboard.

A **Projects Manager** or **Projects User** without one of those four roles does not see this dashboard. They have only the **Manager** dashboard, which is mostly scoped to their direct reports and the projects they manage (its **At risk projects**, **Members without allocation** and **Heatmap** are organisation-wide), so it appears as a standalone **Manager** link rather than a **Dashboards** group. A Delivery Manager, Timesheet Manager or System Manager can open both dashboards, so they see a **Dashboards** group containing **Leadership** and **Manager**; so does a Delivery User who also holds a projects role. A Delivery User with no other dashboard role sees a standalone **Leadership** link.

For the full role matrix, see [Who can see what](Roles-and-Access#who-can-see-what).

> **Note:** If you expect the Leadership Dashboard but cannot see it, your account holds none of the Delivery Manager, Delivery User, Timesheet Manager or System Manager roles. Ask an administrator to grant the appropriate role.
