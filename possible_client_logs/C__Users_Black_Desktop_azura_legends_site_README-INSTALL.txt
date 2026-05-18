AZURA LEGENDS - INFINITYFREE INSTALL GUIDE
=========================================

This package was built for InfinityFree free hosting using plain PHP + MySQL.
No Node.js, Composer, Laravel or external backend services are required.

IMPORTANT COMPATIBILITY NOTES
-----------------------------
1. Use InfinityFree's MySQL hostname from VistaPanel, not localhost.
2. Remote MySQL connections are not supported by InfinityFree free hosting.
3. Upload the website files extracted, not the ZIP itself, into htdocs.
4. After installation, delete install.php or set INSTALL_LOCKED to true in config.php.
5. Use HTTPS/SSL in InfinityFree when available.

INSTALL STEPS
-------------
1. Create a MySQL database in InfinityFree VistaPanel.
2. Open config.php and fill in:
   DB_HOST
   DB_NAME
   DB_USER
   DB_PASS
   DISCORD_WEBHOOK_URL, optional
3. Upload all files and folders to your htdocs directory.
4. Open your site URL followed by /install.php.
5. Create your first admin account.
6. Edit config.php and change:
   define('INSTALL_LOCKED', false);
   to:
   define('INSTALL_LOCKED', true);
7. Delete install.php from htdocs for extra safety.
8. Open the main site URL and login.

PERMISSIONS
-----------
Admin:
- Create accounts
- Change own password
- Change own nickname
- Create, edit, start, test, finish, reopen and delete tasks
- Comment on tasks

Dev:
- Cannot create accounts
- Can change own password
- Can change own nickname
- Can create and edit tasks
- Can start tasks
- Can move only their own assigned tasks through Working, Testing and Finished
- Can reopen tasks they handled
- Cannot delete tasks

DISCORD WEBHOOK
---------------
To enable notifications, paste your Discord webhook URL in config.php:

define('DISCORD_WEBHOOK_URL', 'https://discord.com/api/webhooks/...');

The site sends Discord notifications when tasks are created, started, moved, edited,
commented, finished, reopened or deleted.

SECURITY INCLUDED
-----------------
- Passwords stored with PHP password_hash()
- PDO prepared statements against SQL injection
- CSRF tokens for write actions
- HttpOnly SameSite session cookies
- Login rate limiting by IP + login
- Role checks for admin/dev permissions
- .htaccess blocks directory listing and protects .sql/.md files

FOOTER
------
Azura Legends 2026. Designed by Black Cafe.

VISUAL UPDATE
-------------
This package includes the new custom Azura Legends logo and the new fantasy login/background image:
- assets/azura-logo.png
- assets/login-bg.jpg

INITIAL TASK IMPORT
-------------------
After installing the database and creating the first admin account, you can import the file below in phpMyAdmin if you want the starting task list to be created automatically:
- import_initial_tasks.sql


HOSTINGER COLLATION FIX
-----------------------
If the panel shows "Illegal mix of collations", upload the corrected files includes/db.php and api.php.
If the error still appears, run fix_hostinger_collation.sql in phpMyAdmin with your Azura database selected.


V4 BUG REPORT UPDATE
--------------------
New files/features added in this version:
- Public "Report Bug" button on the login page.
- Floating bug report form with required Nickname and Bug Description fields.
- Optional Image Link field.
- Protected "Reported Bugs" page inside the panel.
- Search and status filter for bug reports.
- Bug report status management: Open, Reviewing, Fixed, Closed.

If you are updating an existing installation, upload/replace these files:
- index.php
- bug_report_submit.php
- bug_reports.php
- assets/style.css

Then import this SQL file in phpMyAdmin:
- update_v4_bug_reports.sql

This update does not delete your current users or tasks.


V5 update:
- Added a Lightshot / Prntscr recommendation under the Image link field in the public bug report modal.
