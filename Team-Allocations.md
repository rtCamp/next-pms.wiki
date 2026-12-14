# Team Allocations

## Introduction

Team Allocations is a timeline that shows who is booked on what, and how much of each person's capacity is still free, across a stretch of dates. It answers the planning questions a manager asks every week: who has room for more work, who is fully booked, and who is over-allocated. Open it from the sidebar at **Allocations › Team**. Next to it, the sidebar's **Allocations › Projects** entry opens the project-centric view (the view switcher calls it **Project**), which is covered on [Project Allocations](Project-Allocations).

Everyone who signs in can open the page and read the plan. The controls that change it — creating, editing and deleting allocations, along with the extra filters — are reserved for people who manage resourcing: the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles.

## What you can do

### Toolbar

The bar across the top of the page carries the breadcrumb, the search and filter controls, the date navigation, and the button that starts a new allocation.

![Team Allocations overview with the toolbar, members column, and date axis](public/allocations-team/allocations-team-overview.png)

1. **Search members** — filters the member list to those whose name matches what you type.
2. **Select designation** — narrows the list to one or more job designations.
3. **Select department** — narrows the list to one or more departments; select **Clear** to reset.
4. **This quarter** — sets the span shown and how far the arrows jump: **This week**, **This month** or **This quarter** (default).
5. **Allocation type** — shows only the chosen kind of booking.
   - **Confirmed only**, **Tentative only**, **AI created only**, **Billable only** or **Non-billable only**.
   - **No allocation only** — people with nothing booked in the window.
6. **‹ / Today / ›** — moves the window back or forward; **Today** returns to the current period.
7. **Filter** — filters by **Skill**, **Tag** and, where the site has them, **Reporting Manager** and **Business Unit**. It counts all active filters, including the toolbar's, and shows the count beside the label when any are active (none are in the screenshot); **×** clears them.
8. **Add allocation** — opens the [Add allocation](#add-allocation) dialog.
9. **Team** — the view switcher; select it to move between the **Team** and **Project** views.
10. **Members** — the left column, listing each person and their designation.
11. **Dec 14 - 18** — the date axis: each period with its day numbers; today is highlighted.

Items 2, 3, 5, 7 and 8 are for resourcing roles only (see [Roles & permissions](#roles--permissions)).

### The members grid

The grid fills the page below the toolbar and shows, day by day, how each person's time is booked. Each person is one row: the left column names the member and their designation, and the rest of the row is a calendar split into the periods set by the duration selector, with the day numbers underneath each period.

| Element | Description |
| --- | --- |
| Capacity pill | The block inside a member's row for a day or stretch of days, colour-coded by how much of the day is still free. See [Capacity pills](#capacity-pills). |
| **Expand** | The chevron at the start of each member row. It unfolds the row into the person's individual projects. See [Expanding a member row](#expanding-a-member-row). |
| Allocation summary | Hovering over a booked block opens a small card with the allocation's details and, for resourcing roles, its actions and an ↗ **Open project** link. See [The allocation summary card](#the-allocation-summary-card). |
| Time-off bar | Marks a holiday (umbrella icon) or leave, such as **2 days off** (calendar icon). Hover it for the name; if hours are still booked that day, the allocation card opens with the name at the top. |
| Inline editing | With edit rights, you can drag on the grid to start or resize an allocation. See [Inline editing](#inline-editing). |

### Capacity pills

Capacity pills show how much of each member's day is still free. They are colour-coded through four states: grey **8h free** for a fully open day, an amber pill such as **2h free** or **4h free** (fractions such as **1.5h free** also appear) for a day that is partly booked, a green **Full** for a day with no capacity left, and a violet pill such as **1h over** for a day booked beyond the person's capacity.

![The Team grid showing the four capacity states, a tentative pill and a holiday time-off bar](public/allocations-team/allocations-team-over.png)

1. **8h free** — a grey pill; the whole day is open.
2. **5.5h free** — an amber pill; partly booked, showing the hours still free.
3. **Full** — a green pill; no capacity left.
4. **3h over** — a violet pill; booked beyond capacity.
5. **7.5h free** — a striped lower edge marks a tentative or AI-created booking; this one carries the **AI** tag.
6. **Holiday bar** — a holiday time-off bar (umbrella icon); hover it for the holiday's name.

Not shown in the screenshot:

- **2 d…** — a leave time-off bar (calendar icon); hover it for the full label, such as **2 days off**.
- An amber dot on a pill marks a non-billable booking.

### Expanding a member row

Expanding a member row shows the individual projects behind its capacity pills. Select the chevron at the start of the row: it unfolds into the projects the person is booked on, each with its own allocation bar, and, for resourcing roles, ends in an **Add project** sub-row for booking them onto another project. Rows expand on both the Team and Project views.

![An expanded member row showing the project sub-row, its allocation bar and the Add project sub-row](public/allocations-team/allocations-team-expand.png)

1. **Expand** — unfolds the row into the person's projects; select it again (**Collapse**) to fold it.
2. **Lumina — Learning Platform** — a project sub-row, with its customer (here **Solstice Travel**) beneath.
3. **8h/day for 5 days** — the project's allocation bar, with its hours per day and length.
4. **Add project** — books the member onto another project (resourcing roles only).

### Inline editing

With edit rights you can create and adjust allocations directly on the grid. Drag across empty cells in a row to start a new booking, which opens a prefilled **Add allocation** dialog. Or drag a booked block's edge to resize it, then **Save** or **Cancel** the change. Both actions are available only to the resourcing roles.

![A booked allocation bar being resized on the grid, with the floating Cancel and Save controls](public/allocations-drag/allocations-drag-team.png)

1. **8h/day for 4 days** — the allocation bar mid-resize: dragging a booked bar's edge changes its length, and the bar previews the new value.
2. **Cancel** — drops the pending change and restores the bar.
3. **Save** — commits the resized allocation.

### Add allocation

The **Add allocation** dialog books one person onto one project. Select **Add allocation** in the toolbar to open it, select **Add** on a booking's [summary card](#the-allocation-summary-card), or drag across empty cells in a member's row to open it prefilled. The screenshot shows it set to **Recurring**, which adds the **Repeat for** field; in **One time** mode that field is hidden.

![The Add allocation dialog in Recurring mode with its fields highlighted](public/allocations-team/allocations-team-addalloc.png)

1. **Employee** — the person being booked (required).
2. **Project** — the project the person is booked onto (required).
3. **Customer** — the customer the project belongs to; it fills in from the project.
4. **One time / Recurring** — whether the allocation is a single stretch of dates or repeats on a schedule.
5. **Include weekends** — whether weekend days are counted in the allocation. This checkbox is shown only when the site is configured to allow weekend entries, or when the allocation being edited already includes weekends, so it is not visible in the screenshot.
6. **Include holidays** — books holidays and leave days at full hours instead of as time off. Always shown.
7. **Start and end date** — the range the allocation covers (required).
8. **Hours / day** — how many hours a day the person is booked for, as an HH:MM value (required).
9. **Repeat for** — how many weeks the allocation repeats for, such as **1 week**. Shown only for a recurring allocation, where it is required.
10. **Total hours** — read-only; calculated from the dates, **Hours / day** and, if recurring, **Repeat for**.
    - A holiday or full-day leave counts 0 hours and a half day counts half, unless **Include holidays** is ticked.
11. **Mark as non-billable** — records the allocation as non-billable; its amber dot matches the one on the grid.
12. **Note** — a free-text note about the allocation.
13. **Mark as tentative** — marks the booking as provisional rather than confirmed.
14. **Allocate** — creates the allocation and closes the dialog.

Also in this view:

- **Days to include** — the heading above the **Include weekends** and **Include holidays** checkboxes.

### Edit schedule

The **Edit schedule** dialog sets different hours on different days within an allocation, rather than a flat hours-per-day figure. To reach it, select **Edit allocation** on a booking's summary card: the same form opens in edit mode, titled **Edit allocation**, with an **Edit Schedule** link next to **Start and end date**. Select that link to open the dialog.

![The Edit schedule dialog with two days selected and its date selection, hours fields, summary and Save changes highlighted](public/allocations-team/allocations-team-editschedule.png)

1. **Select dates to edit** — the row of day chips for the allocation; select the days whose hours you want to change.
   - Select any mix of days; select one again to clear it. Your picks show on the right, here **Jan 13 - 14**.
   - Holiday and full-day-leave chips are locked unless **Include holidays** is on, and weekend chips unless the allocation includes weekends; half-day-leave chips stay editable.
2. **Edit hours / day** — the hours-per-day value applied to the selected days (required).
3. **Edit total hours** — the total across the selected days (required); it stays in step with **Edit hours / day**.
4. **Schedule summary** — previews the hours on each date before you save; the days you selected are greyed, and a holiday in the range is named beside its date.
5. **Save changes** — applies the edited schedule to the allocation.

Not shown in the screenshot:

- **Includes holidays** — a status line in the date selection area, shown when the allocation has **Include holidays** on.
- **Apply edits to** — for a recurring allocation, chooses which occurrences the change affects. Shown only when editing a recurring allocation:
   - **This allocation** — this occurrence only.
   - **This and future** — this occurrence and future occurrences.

### AI-suggested allocations

Allocations suggested by the AI allocation service show on the grid as a series of bars: one per week, split again at weekends and at any day that leave or a holiday overrides. Each carries a small **AI** label. To see only these, open **Allocation type** and choose **AI created only**.

![The Team Allocations grid filtered to AI created only, with the filter, the AI-tagged cells and the filter badge highlighted](public/allocations-team/allocations-team-ai-filter.png)

1. **AI created only** — the **Allocation type** choice that limits the grid to people with AI-created allocations.
2. **AI-tagged cells** — a crosshatch pattern and an **AI** tag mark weeks that hold an AI-created allocation.
3. **Filter badge** — shows that one filter is active; the **×** next to it clears it.

Expand a member to see one bar per project. Hover a bar to open its card:

![The summary card of an AI-created allocation, with the project, the dates, the hours, the status and the AI created on line highlighted](public/allocations-team/allocations-team-ai-card.png)

1. **Project** — the booked project; the ↗ icon opens it.
2. **Dates** — the dates of the hovered week.
3. **Hours** — hours per day, with the total in brackets.
4. **Tentative · Billable** — AI-created allocations start as **Tentative**.
5. **AI created on** — the date the AI service created it, in place of **Created on**.
6. **Edit allocation** and **Delete allocation** — the pencil opens the dialog below; the bin deletes the suggestion.

Select **Edit allocation** to open the **Approve / Edit Allocation** dialog, marked **AI**:

![The Approve / Edit Allocation dialog for an AI-created allocation, with the AI line, the AI remark, the team warning, the dates and hours, the mark as tentative box, Delete and Approve highlighted](public/allocations-team/allocations-team-ai-approve.png)

1. **This allocation was created by AI** — the line under the title.
2. **AI remark** — the reason behind the suggestion.
3. **Team warning** — **This employee is not part of the project's team**, with **Add them to the team**; approving also gives them access to the project.
4. **Dates and hours** — the start and end date and the hours per day; these, like the employee and project above them, are editable before you approve. The customer follows the project, and hours per day is locked if the allocation has manual day changes.
5. **Mark as tentative** — ticked when the dialog opens.
6. **Delete** — removes the suggestion.
7. **Approve** — saves it.

More about the dialog:

- **AI remark** — the reason behind the suggestion; a long remark shows **Show more** and **Show less**.
- **Mark as tentative** — ticked when the dialog opens; untick it to approve the allocation as confirmed.
- **Delete** — removes the suggestion, after a confirmation. It takes the place of **Cancel** for a saved suggestion. **Approve** saves it.

Approving turns the suggestion into ordinary allocations: one for each week, with no AI marker, which you can edit or delete like any other. A suggestion that includes weekends is not split into weeks and stays one allocation. Holiday and leave days are recalculated for each week, and a suggestion that covers a single week stays one allocation. The person is given access to the project whether you approve as tentative or confirmed; if they aren't on the project's team yet, you are asked to confirm first.

Only **PMS Leadership** and **System Manager** users can approve, edit or delete AI-suggested allocations, and they are notified when one is created.

## How to use

### Find who has free capacity

1. In the sidebar, select **Allocations**, then **Team**.
2. Open **This quarter** (the duration selector) and select the span you want to plan across: **This week**, **This month** or **This quarter**.
3. Use **‹**, **Today** and **›** to move the window to the dates you care about.
4. Type a name in **Search members**, or narrow the list with **Select designation**, **Select department**, **Allocation type** and **Filter**.
5. Read each row's [capacity pills](#capacity-pills) to see who is free (**8h free**), partly booked (for example **2h free**), or **Full**.

### Book someone onto a project

1. Select **Add allocation** in the toolbar.
2. Select the **Employee** and the **Project**.
3. Select **One time** or **Recurring**.
4. Set the **Start and end date** and the **Hours / day**.
5. For a recurring booking, set **Repeat for**.
6. Under **Days to include**, select **Include weekends** (if shown) or **Include holidays** if the person should be booked on those days too.
7. Check **Total hours**.
8. Optionally type a **Note**, and select **Mark as non-billable** or **Mark as tentative** if they apply.
9. Select **Allocate**.

The allocation is created and the dialog closes. See [Add allocation](#add-allocation) for what each field does.

### Approve an AI-created allocation

Only **PMS Leadership** and **System Manager** can do this. Hover the AI-created booking, select **Edit allocation**, and the dialog opens titled **Approve / Edit Allocation** with an **Approve** button. Change the details if needed, then select **Approve**. If the person isn't on the project's team yet, an **Approve allocation** confirmation warns that approving gives them access to the project; select **Approve** to continue. A successful approval shows **Allocation approved successfully**. The booking is then saved as ordinary weekly allocations (one per week) and the person is given access to the project. A booking that includes weekends is not split into weeks and stays one allocation.

### Edit a booking

1. Hover over the booking's block in the grid to open its [summary card](#the-allocation-summary-card).
2. Select **Edit allocation** (the pencil icon) on the card. The same form as [Add allocation](#add-allocation) opens, titled **Edit allocation**.
3. Change the fields you need.
4. Select **Save Changes**.

For a recurring allocation, or one whose schedule was already edited, most fields are locked and **Save Changes** stays disabled; a message points you to **Edit Schedule** instead (see the next task).

### Vary the hours day by day

1. Hover over the booking's block in the grid and select **Edit allocation** on the card.
2. Select the **Edit Schedule** link next to **Start and end date**.
3. Under **Select dates to edit**, select the days to change.
4. Set **Edit hours / day**.
5. Check the **Schedule summary**.
6. For a recurring booking, set **Apply edits to**.
7. Select **Save changes**.

### Resize a booking on the grid

1. Drag the edge of a booked block in the grid; the bar previews its new length.
2. Select **Save** to commit the change, or **Cancel** to drop it.

## Behaviour & states

- When a new or edited allocation would book someone beyond their capacity, the dialog shows an over-allocation warning naming the days affected, so you can adjust the hours before saving.

### The allocation summary card

Hovering over a booked block opens its allocation summary card after a short delay. The card is opened by hovering, not by clicking; you click the actions on it once it is open.

![The allocation summary card open over a booked block, with the project, its Open project link, details and actions highlighted](public/allocations-team/allocations-team-card.png)

1. **Lumina — Learning Platform** — the booked project.
2. **Open project** — the ↗ icon; opens the project's [Project Detail](Project-Detail) page in a new tab.
3. **Jan 11, 2027 – Jan 15, 2027** — the dates of the hovered stretch.
4. **8h/day (40 hours)** — hours per day, with the total in brackets.
5. **Confirmed · Billable** — **Confirmed** or **Tentative**, and **Billable** or **Non-billable**.
6. **Created on Jun 30** — when it was **Created on** or **Last edited on**; hover the avatar to see who changed it. An AI-suggested allocation reads **AI created on** instead.
7. **Edit allocation / Delete allocation** — the pencil and bin icons.
   - **Edit allocation** (the pencil icon) — opens the allocation in the edit form.
   - **Delete allocation** (the bin icon) — opens a **Delete Allocation** confirmation; select **Delete** to remove the allocation, which cannot be undone. For a recurring allocation, **Apply delete to** chooses **This allocation**, **This and future allocations** or **Whole series**.

Items 2 and 7 are for resourcing roles only.

An allocation created by AI looks different on the grid: its bar carries a small **AI** tag and a crosshatch pattern, and the "Created on" line in item 6 reads **AI created on** followed by the date. Only **PMS Leadership** and **System Manager** can approve, edit or delete these bookings.

Not shown in the screenshot:

- **Add** — opens [Add allocation](#add-allocation) prefilled with the member and hovered dates (resourcing roles only).
- When several allocations overlap the hovered block, the card lists each of them.
- **Note** — the allocation's note, shown below the status line when it has one. Line breaks are kept; a note longer than four lines is cut off, and hovering over the text shows all of it. An empty note shows no row.

### Holidays and leave

- By default an allocation does not book hours on holidays or leave: a holiday or full-day leave counts 0 hours and a half day counts half, and **Total hours** reflects this.
- Ticking **Include holidays** books holidays and leave days at full hours. In **Edit schedule** those chips are then unlocked and the **Includes holidays** status line appears.
- On the timeline, a holiday or leave day shows a time-off bar; hover it for the name or label (see [the members grid](#the-members-grid)).
- Two allocations for the same employee and project are blocked only if they book at least one of the same days.
- When leave is applied for, approved, changed, cancelled or deleted, the employee's allocations adjust to match, including AI-suggested ones. The summary card then credits that change to **Administrator**, not to the employee who applied (AI-suggested bars show no edited-by credit); edits made by a manager are still credited to the manager. Leave also overrides a manager's manual day-by-day hours on the dates it touches, so the manager has to adjust those days again.

### Recurring allocations and schedules

- In the **Add allocation** dialog, switching between **One time** and **Recurring** changes the form. A recurring allocation shows **Repeat for** and includes the repeats in **Total hours**. A one-time allocation hides **Repeat for**.
- In the **Edit schedule** dialog the hours fields stay disabled until you select at least one day under **Select dates to edit**. Holiday and full-day-leave chips cannot be selected unless **Include holidays** is on.
- The **Schedule summary** updates as you change the hours, so you can preview the outcome before saving.
- Recurring allocations can only be changed through **Edit Schedule**, where **Apply edits to** lets you choose whether the change affects **This allocation** (this occurrence only) or **This and future** occurrences.

### The Save Changes guard

The **Save Changes** dialog stops you losing an inline edit by accident. It appears if you try to navigate away, switch views, or change a filter while an inline edit is still pending, and asks whether to keep the edit.

![The Save Changes guard dialog shown when leaving a page with a pending inline edit](public/allocations-unsaved/allocations-unsaved-guard.png)

1. **Discard Changes** — drops the pending edit and continues.
2. **Keep Editing** — closes the dialog and returns you to the edit.
3. **Save Changes** — saves the pending edit before leaving.

### Empty state

- When there are no members to show for the current search and filters, the grid displays a **No Data** message in place of the rows.

## Roles & permissions

- The Allocations pages are open to every signed-in user, so anyone can open **Team** and read who is booked where.
- Creating, editing and deleting allocations is limited to the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles. Allocations created by AI are the exception: only **PMS Leadership** and **System Manager** can approve, edit, drag or delete them. Users without one of these roles do not see the **Add allocation** button, cannot open the edit, delete or **Add** actions from a booking, do not get the **Add project** sub-row, and cannot drag on the grid.
- **Customer** in the **Add allocation** dialog is read-only for every role; it fills in from the project.
- The extra list controls — **Select designation**, **Select department**, **Allocation type** and **Filter** — are shown only to those same resourcing roles.
- The ↗ **Open project** link on a booking's [summary card](#the-allocation-summary-card) is also shown only to those same resourcing roles.
- **Search members**, the **This quarter** duration selector and the date navigation are available to everyone, so any user can search and move around the plan even without edit rights.
- For how these roles map across the whole app, see [Who can see what](Roles-and-Access#who-can-see-what).
