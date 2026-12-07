# Corvit Student Management System

A database-driven administrative web application built with **PHP** and **MySQL** to manage student records, courses, and enrollments, complete with a documented security audit and runtime upgrade from **PHP 8.0.30** to **PHP 8.3.37**.

---

## Project Information

* **Project Title:** Corvit Student Management System
* **Group Members:** Sadia Muzaffar, Javeria Fatima, Maira Shahid Hashmi
* **Supervisor:** Engr. Aamir Jamil
* **Institution:** Corvit System
* **Initial Environment:** PHP 8.0.30 / XAMPP (Apache 2.4.58 & MySQL)
* **Upgraded Environment:** PHP 8.3.37 (x64 Thread Safe, VS16)

---

## Key Features

* **Authentication & Session Security:** Admin login and logout with hashed passwords (`password_hash` / `password_verify`) and protected admin routes.
* **Summary Dashboard:** Live counters displaying total students, available courses, and active enrollments.
* **Student Management (CRUD):** Add, view, edit, and delete student records.
* **Course Management (CRUD):** Create, view, update, and remove courses.
* **Enrollment Module:** Enroll students into courses, view enrollment records, and remove enrollments.
* **Search Functionality:** Search students by name, email address, or registration number.
* **Web Security Controls:**
  * Prepared statements (`mysqli`) to prevent SQL Injection.
  * Output escaping helper (`e()` using `htmlspecialchars`) to prevent Cross-Site Scripting (XSS).
  * CSRF tokens on state-changing forms.

---

## Repository Structure

```text
corvit-student-management-system/
├── corvit_system/
│   ├── config/
│   │   └── database.php
│   ├── assets/
│   │   ├── css/
│   │   └── js/
│   ├── includes/
│   ├── students/
│   ├── courses/
│   ├── enrollments/
│   ├── index.php
│   ├── login.php
│   ├── logout.php
│   └── info.php
├── database.sql
├── Security_Research_Report.md
├── PHP_Upgrade_and_Testing_Report.md
├── Screenshots/
└── README.md
```

---

## Local Setup Instructions (XAMPP)

1. **Install XAMPP:** Ensure XAMPP with **PHP 8.3+** (Apache & MySQL) is installed on your machine.
2. **Clone / Copy Project:** Place the `corvit_system` folder inside your web root directory (`C:\xampp\htdocs\corvit_system`).
3. **Start Services:** Open **XAMPP Control Panel** and start **Apache** and **MySQL**.
4. **Import Database:**
   * Open `http://localhost/phpmyadmin` in your browser.
   * Create a new database named `corvit_system`.
   * Go to the **Import** tab, select `database.sql`, and click **Import**.
5. **Configure Database Connection:** Verify credentials in `corvit_system/config/database.php` (default XAMPP settings: host `localhost`, user `root`, password `""`, database `corvit_system`).
6. **Run Application:** Open `http://localhost/corvit_system/` in your browser and log in using the admin credentials included in `database.sql`.

---

## Security & PHP Upgrade Summary

1. **Security Research (Phase II):** Audited PHP 8.0.30 against official PHP lifecycle schedules, confirming its End-of-Life (EOL) status since **November 26, 2023**, and reviewed official advisories (`CVE-2023-3823`, `CVE-2023-3824`, `CVE-2024-4577`, and `GHSA-8mjj-2r7p-4hg2`).
2. **Runtime Upgrade (Phase III):** Backed up all project files, Apache configurations, and database exports, then upgraded the XAMPP PHP runtime to **PHP 8.3.37** (supported through December 31, 2027). Resolved a `libssh2.dll` version mismatch for `php_curl.dll` and updated the Windows system `PATH`.
3. **Verification & Testing (Phase IV):** Verified CLI (`php -v`) and browser (`phpinfo()`) outputs and retested all CRUD, search, authentication, and database modules with zero errors or deprecation warnings.

---

## Documentation

* [PHP 8.0.30 Security Research Report](Security_Research_Report.md)
* [PHP Upgrade & Application Testing Report](PHP_Upgrade_and_Testing_Report.md)