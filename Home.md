<div align="center">
<img src="https://github.com/rtCamp/next-pms/blob/main/next_pms/public/next-pms-logo.png" height="128" alt="Next PMS Logo">
<h2>Next PMS</h2>
</div>

**Next PMS** is a Frappe app with a modern React frontend, built to enhance timesheet, project, and resource management in ERPNext.

### Table of Contents

- [Installation](#installation)
- [Setup](#setup)
- [Contribution Guide](#contribution-guide)
- [License](#license)
- [Security](#security)

### Installation

Before installing Next PMS, make sure you have the following apps installed on your site:

1. [ERPNext](https://github.com/frappe/erpnext) - core ERP for projects, billing, customers and accounting that Next PMS builds on
2. [Frappe HR](https://github.com/frappe/hrms) - HRMS for employees, leaves and attendance used by timesheets and resource planning
3. [Frappe Gmail Thread](https://github.com/rtCamp/frappe-gmail-thread) - brings GMail conversations into Frappe, powering the project Email tab
4. [Frappe Comment XT](https://github.com/rtCamp/frappe-comment-xt) - extended comments with mentions used across notes and feedback
5. [Frappe Slack Connector](https://github.com/rtCamp/frappe-slack-connector) - Slack notifications for approvals and leaves

Install the required apps and Next PMS:

1. Download the apps using the Bench CLI.

   ```bash
   bench get-app erpnext --branch version-16
   bench get-app hrms --branch version-16
   bench get-app frappe_gmail_thread https://github.com/rtCamp/frappe-gmail-thread --branch version-16-hotfix
   bench get-app frappe_comment_xt https://github.com/rtCamp/frappe-comment-xt --branch version-16-hotfix
   bench get-app frappe_slack_connector https://github.com/rtCamp/frappe-slack-connector --branch version-16-hotfix
   bench get-app next_pms https://github.com/rtCamp/next-pms --branch version-16-hotfix
   ```

2. Install the apps.

   ```bash
   bench --site [site-name] install-app erpnext hrms frappe_gmail_thread frappe_comment_xt frappe_slack_connector next_pms
   ```

3. Migrate the site and restart.

   ```bash
   bench --site [site-name] migrate
   bench restart
   ```

For local development, check out our dev-tool for seamlessly building Frappe apps: [frappe-manager](https://github.com/rtCamp/Frappe-Manager)

NOTE: If using `frappe-manager`, you may need to run `fm restart` to provision the worker queues.

### Setup

Next PMS requires minimal setup before starting to use it. Please make the changes below on your site.

#### Projects Settings

As time entries are tracked only by date (not by datetime), we need to allow overlapping entries for both the `user` and the `employee`. This will by-pass the overlapping time validation while doing time-entries.

![Projects Settings with Ignore User Time Overlap and Ignore Employee Time Overlap enabled](public/projects-settings-ignore-time-overlap.png)

#### Work Schedule

As each employee can have different-different working hours based on policy, two custom fields are added to `Employee` DocType to capture employee's working hours and working frequency.

![HR Settings Employee tab with Standard Working Hours set to 8](public/hr-settings-standard-working-hours.png)

You can setup default working hours for all the employees in `HR Settings` DocType under **`Standard Working Hours`**. If you prefer you can override the values from employee's record.

- **Work Schedule** – Specifies whether the working hours are calculated per day or per week, if let blank defaults to **`Per Day`**.
- **Working Hours** – Indicates the number of hours employee will work based on the selected schedule.

![Employee Attendance & Leaves tab with Work Schedule Per Day and Working Hours 8](public/employee-working-hours.png)

### Contribution Guide

Please read [CONTRIBUTING.md](https://github.com/rtCamp/next-pms/blob/main/CONTRIBUTING.md) for details.

### License

This project is licensed under the [AGPLv3 License](https://github.com/rtCamp/next-pms/blob/main/LICENSE).

### Security

For security disclosures, please avoid opening a public GitHub issue. Report them via sys@rtcamp.com. Please read [SECURITY.md](https://github.com/rtCamp/next-pms/blob/main/SECURITY.md) for details.
