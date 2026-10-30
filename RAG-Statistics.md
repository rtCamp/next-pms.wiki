# RAG Statistics

> **Internal page — rtCamp only.** RAG Statistics depends on rtCamp's internal RAG integration and is only available on rtCamp's own Next PMS deployment. It is not part of the standard Next PMS install, so other installations will not see this tab.

## Introduction

**RAG Statistics** is a per-project tab on the [Project Detail](Project-Detail) page, labelled **RAG stats**, that surfaces a project's **Red / Amber / Green** health. Access follows the same rules as the rest of the project: anyone who can open the project (**Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**) can view it. To find it, open a project from [Projects](Projects) and select the **RAG stats** tab.

The RAG status is a health rating that the RAG integration works out for each project: Red means it needs attention, Amber means keep an eye on it, and Green means it is on track. The integration checks the project against a set of triggers, such as hours or cost burn, open risks, overdue milestones, overdue invoices and low customer feedback ratings, and the worst trigger wins: one Red trigger makes the project Red, and the project is Green when no trigger fires. Which triggers apply depends on the project's [billing type](Billing-Types). The status is recomputed every week for open projects, and again shortly after a related Risk, milestone or touchpoint, Sales Invoice, Payment Entry or Customer Feedback is saved. The **Project RAG Status** field on the project's form in Desk is read-only, so nobody sets the status by hand; to change it, resolve what is behind its triggers (see [Clear a trigger](#clear-a-trigger)). Next PMS itself only displays the status. The tab gathers the current status, the triggers behind it, the history of triggers that have since cleared, and a comment thread for the team.

## What you can do

The tab presents a status badge, two tables and a comment thread — not charts; there is no trend graph on this tab.

![RAG stats tab with the current status badge, the Status Triggers table, the Status History table, and the comment thread highlighted](public/rag-stats/rag-stats-overview.png)

1. **Current Status** — a single Red / Amber / Green badge reflecting the project's health rating as last computed by the RAG integration (here **Amber** for Lumina — Storefront Revamp).
2. **Status Triggers** — the table listing every threshold currently impacting the project's health, with each trigger's **Type**, an **Alert** describing what tripped, and the **Trigger Date** it started (here a Risk trigger: 1 high-severity open risk, Sep 23, 2026).
3. **Status History** — triggers that were active and have since cleared, adding a **Clear Date** column so you can see how long each one lasted (here a Milestone trigger, cleared on Oct 30, 2026).
4. **Comments** — a thread for the team to discuss the health: post and reply to comments (this needs write access to the project), edit and delete your own comments, and `@`-mention teammates by name.

## How to use

### Check a project's health

1. Open the project from the [Projects](Projects) list by selecting it (for example **Lumina — Storefront Revamp**).
2. On the Project Detail page, select the **RAG stats** tab.
3. Read **Current Status** at the top. For **Lumina — Storefront Revamp** it reads **Amber**, while **Lumina — Mobile Banking App** reads **Green** and **Lumina — Fleet Dashboard** reads **Red**.
4. Scan **Status Triggers** to see what is currently pulling the health down and when each started.
5. Check **Status History** to see which past triggers have cleared and when.

### Discuss a project's health

1. On the **RAG stats** tab, go to the **Comments** thread at the bottom.
2. Post a comment to record context or flag an issue, `@`-mentioning the people who need to act.

### Clear a trigger

You can't set the status directly. Instead, fix what a trigger reports, and the next recompute clears it.

1. On the **RAG stats** tab, read the **Type** and **Alert** of each row in **Status Triggers**.
2. Resolve the cause the alert describes:
   - **Risk** — mitigate the open High or Medium risks, then record it by setting their status to **Mitigated** (see [Change a risk's status or level](Project-Detail#change-a-risks-status-or-level)).
   - **Milestone** — complete the overdue milestones and mark them as completed on the Calendar tab (see [Mark a milestone or touchpoint as complete](Project-Detail#mark-a-milestone-or-touchpoint-as-complete)).
   - **Sales Invoice** — get the overdue invoices paid; the payment triggers a recompute.
   - **Feedback** — the trigger follows the project's latest customer feedback, so it clears only when newer feedback has no one- or two-star ratings.
   - **Hours Burn**, **Hours Consumption**, **Cost Burn**, **Hours Burn vs Progress**, **Cost Burn vs Progress** and **Cost Burn vs Hours Burn** — bring hours or cost back in line with the project's targets and progress; these are re-checked only on the weekly recompute.
3. Check the tab again after the recompute. A cleared trigger moves from **Status Triggers** to **Status History**, and **Current Status** reflects the worst trigger that remains.

## Behaviour & states

- **Current Status** shows **N/A** when the project has no status yet, for example before the integration has computed one.
- Some trigger dates are approximate (shown as `~Sep 7, 2026`) and are refreshed on the integration's weekly recompute.
- **Recompute timing** — **Risk**, **Milestone**, **Sales Invoice** and **Feedback** triggers are also re-checked shortly after a related record is saved, so their dates are exact. Every other trigger type is re-checked only on the weekly recompute, which is why its dates are approximate.
- **Notifications** — Next PMS sends a **Project health update** notification, linking to the **RAG stats** tab, only when a save of the project itself changes the status. It goes to the project manager and the project's followers, except whoever saved. The integration's recompute writes the status without saving the project, so a recomputed change doesn't send it.
- When no triggers have cleared, **Status History** reads **No cleared triggers yet.**
- When the integration isn't installed, the tab doesn't appear on the Project Detail page, and its data — triggers, history and comments — is unavailable. If you are on rtCamp's deployment and don't see the tab, ask an administrator to confirm the integration is installed.

## Roles & permissions

Access follows the same rules as the rest of the project:

- **View the tab** — anyone who can open the project: **Projects Manager**, **Projects User**, **Timesheet Manager**, **Delivery Manager** or **System Manager**.
- **Post or reply to a comment** — needs write access to the project, which the same five roles have.
- **Edit or delete a comment** — your own comments only; the Administrator can edit or delete any.
- **Change the RAG status** — no one sets it by hand; the **Project RAG Status** field is read-only and the RAG integration computes it. Resolving a trigger's cause (for example, updating a risk or a milestone) needs the permissions for that record.

See [Who can see what](Roles-and-Access#who-can-see-what).
