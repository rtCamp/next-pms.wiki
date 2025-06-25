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

### Setup

Next PMS requires minimal setup before starting to use it, Please make changes to your site as mentioned below.

#### Projects Settings
As time entries are tracked only by date (not by datetime), we need to allow overlapping entries for both the `user` and the `employee`. This will by-pass the overlapping time validation while doing time-entries.

![setting-1750833482089](https://github.com/user-attachments/assets/65b45dd5-73c5-47a5-b399-f7f0fb258fc2)

#### Work Schedule
As each employee can have different-different working hours based on policy, two custom fields are added to `Employee` DocType to capture employee's working hours and working frequency.

<img src="https://github.com/user-attachments/assets/df09c8e9-800c-4c39-9525-9a33988e724c" width="1000">

You can setup default working hours for all the employees in `HR Settings` DocType under **`Standard Working Hours`**. If you prefer you can override the values from employee's record. 
- **Work Schedule** – Specifies whether the working hours are calculated per day or per week, if let blank defaults to **`Per Day`**.
- **Working Hours** – Indicates the number of hours employee will work based on the selected schedule.

<img src="https://github.com/user-attachments/assets/6ab35988-1e5b-453b-a1b7-f9f1a539f53b" width="1000">

### Contribution Guide
Please read [CONTRIBUTING.md](https://github.com/rtCamp/next-pms/blob/main/CONTRIBUTING.md) for details.

### License
This project is licensed under the [AGPLv3 License](https://github.com/rtCamp/next-pms/blob/main/LICENSE).