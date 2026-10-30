# Integrations

## Introduction

Next PMS works alongside three companion rtCamp apps — **Frappe Slack Connector**, **Frappe Gmail Thread** and **Frappe Comment XT** — that add Slack notifications, project email history, and rich comments with `@`-mentions. Each is a separate Frappe app that must be installed on your site by a system administrator; see [Installation](Installation) for the install and setup step. Inside Next PMS, they surface on project pages: the [Reports](Reports) tab, the **Email** tab, project **Notes**, and the [Feedback](Feedback) tab's comments. Project pages also show GitHub repository connections, which come from a separate integration (see [GitHub](#github)).

The features below only light up once the matching companion app is installed and connected. Slack and Gmail degrade gracefully when their app is absent, while Comment XT is a hard dependency that Next PMS requires to install at all.

## Slack

The Slack Connector posts Slack notifications for leave and approval events, so your team is nudged in Slack rather than only by email.

Companion app: [Frappe Slack Connector](https://github.com/rtCamp/frappe-slack-connector) (optional).

The connector app owns those notifications end to end. The exact events it covers, the message format, and how a Slack workspace is connected (OAuth, channel sync) are configured in the connector's own settings in Desk, not inside Next PMS.

Two Slack touchpoints appear inside Next PMS: the project Slack link and the PM Report channel. Only the PM Report channel reads from the connector's synced Slack channels.

### Project Slack link

A project can be tied to an internal Slack channel: set its link in the **Internal Slack Channel** field on the project's form in Desk. When set, the **Slack channel** (`#`) icon appears among the project's quick links in the **About** panel and opens that link. It is a plain link, so it works whether or not the Slack Connector is installed. Example: **Lumina — Storefront Revamp** links its `#lumina-storefront` channel so anyone on the project can jump to it. The **Links** row is item 1 in the [GitHub](#github) screenshot below.

### PM Report channel

On a project's **Reports** tab, report generation requires a **Slack Channel** to be chosen.

![Reports tab report configuration with the Slack Channel field and its edit button highlighted](public/integrations/integrations-slack-channel.png)

1. **Slack Channel** — the project's report channel on the [Reports](Reports) tab; it reads **Not set** until one is chosen, and a channel is required before a report can be generated.
   - The picker lists the Slack Connector's synced channels.
   - Next PMS passes the selected channel to the report service so the generated report can draw on that channel's activity.
   - If no channel is set, generation is blocked with a prompt to add one first (and report generation must also be enabled on the project).
2. **Edit** — opens the channel picker to search for and set the channel.

### Slack prerequisite

The **Slack Channel** picker on the Reports tab stays empty unless the Slack Connector is installed and its workspace connected, so that **Slack Channel** records exist to choose from. Approval and leave notifications require the same connection. The project Slack link doesn't need the connector.

## GitHub

A project can be linked to the GitHub repositories it lives in. The repositories come from a separate app that adds **GitHub Repository** records to the site; it is not one of the three companion apps above. Next PMS shows repository connections only when that record type exists on the site.

### Project repository connections

The **Project repository connections** section sits at the end of the project's **Overview** tab; see [Project Detail](Project-Detail#project-repository-connections) for the full walkthrough.

![Project About panel with the quick-links row highlighted, plus the project repository connections list and its Connect repository button](public/integrations/integrations-project-links.png)

1. **Quick links** — the project's **Links** row in the **About** panel: **Project website**, **Drive folder**, the **Slack channel** (`#`) and **GitHub repository**. Each icon appears only when its link is set. The **Slack channel** icon is the [project Slack link](#project-slack-link); the **GitHub repository** icon opens the project's first connected repository.
2. **Project repository connections** — the GitHub repositories linked to the project (here `meridian-retail/storefront-web`, `meridian-retail/checkout-service` and `meridian-retail/catalog-migration`); these feed the **GitHub Repository** choice on the [Reports](Reports) tab.
3. **Connect repository (+)** — opens the **Connect a GitHub repository** dialog, where you search the site's GitHub repositories and select **Add** to link another one to the project.

Also in this view:

- **⋯ (row menu)** — at the end of each repository row; its **Unlink repository** option removes that repository from the project.

### GitHub prerequisite

The **Connect a GitHub repository** dialog lists only repositories that already exist as **GitHub Repository** records on the site, so they must be added there first by the app that provides them. The **Project Board** choice on the Reports tab also comes from those records.

## Gmail

The Gmail Thread app brings Gmail conversations into Frappe, so client email lands next to the work it relates to.

Companion app: [Frappe Gmail Thread](https://github.com/rtCamp/frappe-gmail-thread) (optional).

### Project Email tab

The project **Email** tab (**Project Detail › Email**) lists the emails linked to a project.

![Project Email tab showing the empty state, with the Email tab and the "No emails found" message highlighted](public/integrations/integrations-email.png)

1. **Email tab** — lists the emails linked to the project, combining two sources into one list: native Frappe email records logged against the project, and Gmail threads linked to the project through the Gmail Thread app. Each entry shows the subject, sender, date, body and any attachments. Example: a **Meridian Retail** thread on **Lumina — Storefront Revamp** appears in the Email tab beside the project's other correspondence.
2. **Empty state** — reads **No emails found.** here because nothing is logged or linked yet; once the Gmail Thread app is connected and threads are linked, they appear in this list.

### Gmail prerequisite

The Gmail portion of the tab is optional and additive. If the Gmail Thread app is not installed, Next PMS simply skips it and the Email tab still shows the natively logged emails. To see Gmail threads there, install the Gmail Thread app, connect the Gmail account, and link threads to the project. How threads are authenticated and linked is handled by the Gmail Thread app.

## Comments and mentions

Comment XT provides extended comments with `@`-mentions, used across project **Notes** and [Feedback](Feedback).

Companion app: [Frappe Comment XT](https://github.com/rtCamp/frappe-comment-xt) (required — Next PMS lists it as a required app and will not install without it).

### Project Notes

In a project's **Notes**, you can write threaded comments and reply to others. Typing `@` brings up a people picker; mentioning a teammate (for example `@Priya Nair`) notifies them. The mention creates an in-app notification (the bell) and an email to the mentioned user, with a link straight back to the note. Comments can be edited and deleted by their author.

### Comment XT prerequisite

Because Comment XT is a required app, it is present on every Next PMS site — no separate opt-in is needed beyond the standard install.

## Roles and prerequisites

- App install and connection is an admin task. Installing the companion apps and connecting their accounts (the Slack workspace, the Gmail account) is done once by a system administrator; see [Installation](Installation).
- Project features respect access. The project Email tab and the project's Slack/quick links are available to users with a Next PMS project role (Projects Manager, Projects User, Timesheet Manager, Delivery Manager or System Manager) who can read the project. Setting a project's Slack channel, connecting or unlinking a GitHub repository, and generating a PM report require write access to the project, which the same five roles have. General role details are in [Roles & Access](Roles-and-Access); see [Who can see what](Roles-and-Access#who-can-see-what) for the role matrix.
