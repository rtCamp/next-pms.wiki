# Feedback

> **Internal page — rtCamp only.** Feedback depends on rtCamp's internal Customer Feedback module and is only available on rtCamp's own Next PMS deployment. It is not part of the standard Next PMS install, so other installations will not see this tab.

## Introduction

**Feedback** is a per-project tab on the [Project Detail](Project-Detail) page that shows how the client rates the engagement over time and how the client has rated the individual team members working on their account. Its data is limited to the **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** and **System Manager** roles, and the tab appears only when the Customer Feedback module is installed. To find it, open a project from [Projects](Projects), then select the **Feedback** tab.

The tab is read-only for the ratings themselves. You can browse scores and responses and discuss them in comment threads, but the feedback records are collected elsewhere: collection is set up in the Customer Feedback Schedule in Desk, which the **Schedule Feedback** button opens.

## What you can do

The tab opens on **Client feedback** and has a view switcher in the top-left to move between the two views. A **Schedule Feedback** button in the top-right opens the Customer Feedback Schedule in Desk.

### Client feedback

This view shows the client's overall score month by month, with the rating breakdown and written responses for the month you select.

![Client feedback view with the view switcher, Schedule Feedback button, month timeline, category breakdown, and responses highlighted](public/feedback/feedback-client.png)

1. **View switcher** — opens the dropdown to move between **Client feedback** and **Team feedback**; here it shows the Client feedback view.
2. **Schedule Feedback** — opens the Customer Feedback Schedule in Desk, where the collection of feedback is set up.
3. **Month timeline** — a horizontal, scrollable strip of months, each with its abbreviated name and overall score from 0–100. Select a month to load its breakdown and responses below.
   - Scores are colour-coded: high scores (80 and above) neutral grey, mid-range scores (60–79) amber, and low scores (below 60) red. The selected month is highlighted.
   - Scrolling left or right loads earlier or later months.
   - Here **Sep** is selected with a score of **94** (Jul 75, Aug 88).
4. **Feedback breakdown** — the selected month's rating-category cards, each with its category label (the question), a star rating and a percentage. The categories are overall satisfaction, communication and responsiveness, delivery quality, and confidence in the engagement.
5. **Responses** — the client's free-text answers for the selected month (for example suggestions, recommendations and additional comments). Here they cover additional thoughts, whether they would recommend rtCamp, and areas for improvement.

### Team feedback

This view lists the client's ratings of individual team members; select **Team feedback** in the view switcher to open it.

![Team feedback view listing team-member ratings, with the view switcher, column headers, a member row, and an average rating highlighted](public/feedback/feedback-team.png)

1. **View switcher** — opens the dropdown to move between **Client feedback** and **Team feedback**; here it shows the Team feedback view.
2. **Column headers** — the columns of this paginated list of the client's ratings of individual team members, newest first: **From**, **To**, **Member**, **Customer** and **Avg. Rating**. Scroll to load more rows.
3. **Member row** — one team-member evaluation for the period (here Meridian Retail's rating of Omar Haddad, Aug 1 – Aug 31). Select any row to open the detailed feedback dialog.
4. **Avg. Rating** — the member's average score for the period, shown as a star rating plus a numeric average (here 3.5 for Diego Alvarez).

### Detailed feedback dialog

This dialog shows one team-member evaluation in full; select a row in **Team feedback** to open it.

![Detailed feedback dialog with the category cards, areas-of-improvement note, comments thread, metadata sidebar, and close button highlighted](public/feedback/feedback-detail.png)

1. **Category ratings** — per-category rating cards for this evaluation (technical solutions, meeting task deadlines, responsiveness and availability, proactiveness), each with a star rating; scroll the row to see more.
2. **Areas of improvement** — the client's written **Areas of improvement** note on where the team member can improve.
3. **Comments** — a threaded discussion on this team-member evaluation. Post a comment, reply, edit or delete your own (the Administrator can edit or delete any), and `@`-mention a teammate, who receives an in-app notification linking back to this tab.
4. **Metadata** — the evaluation's details in a sidebar: **From**, **To**, **Member** (Diego Alvarez), **Customer** (Meridian Retail) and **Average rating** (3.5).
5. **Close** — closes the dialog and returns to the Team feedback list.

## How to use

### Review the client's monthly feedback

1. Open a project from [Projects](Projects) and select the **Feedback** tab. For example, open **Lumina — Storefront Revamp** (client Meridian Retail).
2. The tab opens on **Client feedback**. Scroll the month timeline to the month you want.
3. Select a month to see that month's score breakdown and the client's written responses.

### Review a team member's rating

1. On the **Feedback** tab, open the view switcher in the top-left and select **Team feedback**.
2. Browse the list of team-member ratings — for example how Meridian Retail rated Diego Alvarez, Hannah Kim and Omar Haddad.
3. Select a row to open the **Detailed feedback** dialog, where you can read the per-category ratings, the areas-of-improvement note and the comment thread.

### Discuss a rating

1. [Open the rating](#review-a-team-members-rating) in the **Detailed feedback** dialog.
2. In the **Comments** thread, post a comment or reply, or `@`-mention a teammate to notify them.

### Set up feedback collection

1. On the **Feedback** tab, select **Schedule Feedback** (top-right).

The Customer Feedback Schedule opens in Desk, where you set up or review how feedback is collected.

## Behaviour & states

- The tab only appears when the Customer Feedback module is installed on the site; if it isn't, the Feedback tab is hidden from the Project Detail page.
- In the month timeline, months with no submitted feedback show a dash instead of a score.
- Months without responses show a short empty-state message in **Responses**.

## Roles & permissions

The Feedback tab is limited to the **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** and **System Manager** roles, and you also need read access to the project. The tab also requires the Customer Feedback module to be installed.

In the comment threads, you can edit or delete only your own comments; the Administrator can edit or delete any. See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown.
