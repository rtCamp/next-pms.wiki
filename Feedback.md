# Feedback

> **Customer Feedback module.** Feedback is part of Next PMS. The tab is always shown on Project Detail; feedback requests, the guest web form and the public feedback pages are provided by the Customer Feedback module that ships with Next PMS.

## Introduction

**Feedback** is a per-project tab on the [Project Detail](Project-Detail) page that shows how the client rates the engagement over time and how the client has rated the individual team members working on their account. Its data is limited to the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles, and the tab is always shown. To find it, open a project from [Projects](Projects), then select the **Feedback** tab.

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
   - Here **Oct** is selected (**Jun** 31, **Jul** 100); its breakdown and responses show below.
4. **Feedback breakdown** — the selected month's rating-category cards (here **October Feedback Breakdown**), each with its category label (the question), a star rating and a percentage. The categories are overall satisfaction, communication and responsiveness, delivery quality, and confidence in the engagement.
5. **Responses** — the client's free-text answers for the selected month (for example suggestions, recommendations and additional comments). Here they cover additional thoughts or suggestions, whether they would recommend Lumina to a peer, and areas for improvement.

### Team feedback

This view lists the client's ratings of individual team members; select **Team feedback** in the view switcher to open it.

![Team feedback view listing team-member ratings, with the view switcher, column headers, a member row, and an average rating highlighted](public/feedback/feedback-team.png)

1. **View switcher** — opens the dropdown to move between **Client feedback** and **Team feedback**; here it shows the Team feedback view.
2. **Column headers** — the columns of this paginated list of the client's ratings of individual team members, newest first: **From**, **To**, **Member**, **Customer** and **Avg. Rating**. Scroll to load more rows.
3. **Member row** — one team-member evaluation for the period (here Beacon Charity's rating of Ivan Petrov, May 1 – May 31). Select any row to open the detailed feedback dialog.
4. **Avg. Rating** — the member's average score for the period, shown as a star rating plus a numeric average (here 3.5 for Ivan Petrov).

### Detailed feedback dialog

This dialog shows one team-member evaluation in full; select a row in **Team feedback** to open it.

![Detailed feedback dialog with the category cards, areas-of-improvement note, comments thread, metadata sidebar, and close button highlighted](public/feedback/feedback-detail.png)

1. **Category ratings** — per-category rating cards for this evaluation (technical solutions, meeting task deadlines, responsiveness and availability, proactiveness), each with a star rating; scroll the row to see more.
2. **Areas of improvement** — the client's written **Areas of improvement** note on where the team member can improve.
3. **Comments** — a threaded discussion on this team-member evaluation. Post a comment, reply (only when the optional Comment XT app is installed; otherwise comments are a flat list), edit or delete your own (the Administrator can edit or delete any), and `@`-mention a teammate, who receives an in-app notification linking back to this tab.
4. **Metadata** — the evaluation's details in a sidebar: **From**, **To**, **Member** (Ivan Petrov), **Customer** (Beacon Charity) and **Average rating** (3.5).
5. **Close** — closes the dialog and returns to the Team feedback list.

## How to use

### Review the client's monthly feedback

1. Open a project from [Projects](Projects) and select the **Feedback** tab. For example, open **Lumina — Fleet Dashboard** (client Beacon Charity).
2. The tab opens on **Client feedback**. Scroll the month timeline to the month you want.
3. Select a month to see that month's score breakdown and the client's written responses.

### Review a team member's rating

1. On the **Feedback** tab, open the view switcher in the top-left and select **Team feedback**.
2. Browse the list of team-member ratings — for example how Beacon Charity rated Ivan Petrov, Yuki Sato and Mei Tanaka.
3. Select a row to open the **Detailed feedback** dialog, where you can read the per-category ratings, the areas-of-improvement note and the comment thread.

### Discuss a rating

1. [Open the rating](#review-a-team-members-rating) in the **Detailed feedback** dialog.
2. In the **Comments** thread, post a comment or reply (Reply needs the optional Comment XT app), or `@`-mention a teammate to notify them.

### Set up feedback collection

1. On the **Feedback** tab, select **Schedule Feedback** (top-right).

The Customer Feedback Schedule opens in Desk, where you set up or review how feedback is collected. Only a **System Manager** can open it; other roles can see the **Schedule Feedback** button but not the schedule.

### Collecting client feedback

Clients answer on public pages that need no sign-in, and the collection itself is set up in Desk.

1. As a **System Manager**, create and submit a **Customer Feedback Schedule** for the client's contact and the projects or team members being rated.
2. On the submitted schedule, select **Send Feedback Request** and confirm. The contact gets an email built from the schedule's **Email Template**. The feedback link is in that email only if the template uses `{{ web_form_url }}` (a **Project** schedule, which links to the public `/feedback/project` page) or `{{ listing_page_url }}` (a **Resource** schedule, which links to the public `/feedback/resource` page, listing each team member with a link to their form). None of the shipped templates includes either, so add it to the template you choose.
3. When the client submits feedback on a **Project** schedule, the **Project Manager** of each project on it gets a **Client feedback available** notification that opens the project's Feedback tab. A project with no Project Manager set notifies no one.

## Behaviour & states

- The tab is always shown on Project Detail. A project with no submitted feedback shows dashes and empty-state messages.
- In the month timeline, months with no submitted feedback show a dash instead of a score.
- Months without responses show a short empty-state message in **Responses**.

## Roles & permissions

The Feedback tab is limited to the **Projects User**, **Projects Manager**, **PMS Leadership** and **System Manager** roles, and you also need read access to the project.

In the comment threads, you can edit or delete only your own comments; the Administrator can edit or delete any. See [Who can see what](Roles-and-Access#who-can-see-what) for the full breakdown.

## Customer Feedback Settings

The branding of the feedback questions and the public feedback pages is set in **Customer Feedback Settings** in Desk. Only a System Manager can change it.

- **Brand Title** — when set, it replaces the generic wording in two questions of the feedback form, the overall satisfaction question and the recommendation question, for example **Would you recommend Acme to a peer?**. When it is empty the questions keep their default wording.
- **Brand Logo** — shown on the public feedback pages. It falls back to the Website Settings app logo, then the Next PMS logo.
- **Support Email** — shown on the public feedback pages when a link is invalid.

Re-sending a feedback request to a Resource schedule skips employees who have already answered, and a Project schedule that already has an answer can't be re-sent.
