# E-Gate Pass: Digital Gate Pass Management System

A role-based web application that replaces a college's paper gate-pass process. Students apply for a pass online, the HOD approves or rejects it, and security staff verify approved passes at the gate.

## Features

- **Five user roles:** Admin, HOD, Faculty, Student and Security, each with its own dashboard and permissions
- **Approval workflow:** students apply for a pass, HODs review pending requests and accept or reject them, and security sees the approved passes
- **Admin controls:** add HODs, security staff and students, list all users, activate or remove students
- **Account security:** new students can't use the system until an admin activates them; email-based OTP verification; forgot-password and change-password flows
- **Request history:** students track their own requests and see how many passes they have taken; pending, accepted and rejected views for HOD and Admin
- **Session handling** through a servlet session listener

## Architecture

Classic MVC on Java EE:

| Layer | Contents |
|---|---|
| Controller | 35 servlets (login, registration, pass application, approvals, dashboards, OTP, profile updates) |
| DAO | `UserDao`, `StudentDao`, `HodDao`, `AdminDao`, `SecurityDao`, `PassDao` (JDBC) |
| Model | `UserBean`, `PassBean` |
| Service | `EmailService` (JavaMail over Gmail SMTP for OTPs and notifications) |
| View | 36 JSP pages with role-specific sidebars and dashboards |
| Database | MySQL (schema in `db.txt`) |

## Tech stack

Java, J2EE (Servlets, JSP), JDBC, MySQL, JavaMail, HTML, CSS, Bootstrap, Apache Tomcat, Eclipse

## Run it locally

1. Create the database with the script in `db.txt`.
2. Set these environment variables before starting Tomcat:
   - `DB_USER`, `DB_PASSWORD`: your MySQL credentials
   - `MAIL_USERNAME`, `MAIL_APP_PASSWORD`: a Gmail address and an app password for sending OTP emails
3. Import the project into Eclipse as a Dynamic Web Project and run it on Apache Tomcat.

## Background

Built for the Google Developer Student Clubs Solution Challenge to replace paper gate passes in colleges, schools and industrial sites.
