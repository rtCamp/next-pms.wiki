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


### Installation
Before installing Next PMS, make sure you have following apps installed on your site:
1. [ERPNext](https://github.com/frappe/erpnext)
2. [Frappe HR](https://github.com/frappe/hrms)

Once you have required apps installed on you site, follow steps:

1. Download the app using the Bench CLI.

   ```bash
   bench get-app https://github.com/rtCamp/next-pms.git
   ```
2. Install the app.

   ```bash
   bench --site [site name] install-app next_pms
   ```
3. Migrate the site and restart.

   ```bash
   bench migrate && bench restart
   ```