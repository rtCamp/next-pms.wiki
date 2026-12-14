Next PMS builds on ERPNext and Frappe HR and integrates with a few rtCamp apps. Install the required apps below before (or alongside) Next PMS itself.

## Required apps

Install the following apps before installing Next PMS:

- [ERPNext](https://github.com/frappe/erpnext) - core ERP for projects, billing, customers and accounting that Next PMS builds on
- [Frappe HR](https://github.com/frappe/hrms) - HRMS for employees, leaves and attendance used by timesheets and resource planning

These apps are optional but recommended:

- [Frappe Gmail Thread](https://github.com/rtCamp/frappe-gmail-thread) - brings GMail conversations into Frappe, powering the project Email tab
- [Frappe Slack Connector](https://github.com/rtCamp/frappe-slack-connector) - Slack notifications for approvals and leaves
- [Frappe Comment XT](https://github.com/rtCamp/frappe-comment-xt) - adds reply threading to the comments on the Feedback tab; without it feedback comments stay a flat list with no **Reply**

## Installation and Setup

1. Get the apps using the Bench CLI. Skip the optional ones if you don't need them.

   ```bash
   bench get-app erpnext --branch version-16
   bench get-app hrms --branch version-16
   bench get-app frappe_comment_xt https://github.com/rtCamp/frappe-comment-xt --branch version-16
   bench get-app frappe_gmail_thread https://github.com/rtCamp/frappe-gmail-thread --branch version-16
   bench get-app frappe_slack_connector https://github.com/rtCamp/frappe-slack-connector --branch version-16
   bench get-app next_pms https://github.com/rtCamp/next-pms --branch version-16
   ```

2. Install the apps on your site. Leave out any optional app you skipped.

   ```bash
   bench --site [site-name] install-app erpnext hrms frappe_comment_xt frappe_gmail_thread frappe_slack_connector next_pms
   ```

3. Migrate the site and restart.

   ```bash
   bench --site [site-name] migrate
   bench restart
   ```

4. Continue with the one-time [First-Run Setup](First-Run-Setup).

For local development, check out our dev-tool for seamlessly building Frappe apps: [frappe-manager](https://github.com/rtCamp/Frappe-Manager)

NOTE: If using `frappe-manager`, you may need to run `fm restart` to provision the worker queues.

## Next step

Once the apps are installed, complete the one-time [First-Run Setup](First-Run-Setup) before you start logging time.
