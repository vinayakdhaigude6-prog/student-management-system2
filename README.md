
# Project name 
# student-management-system2
# Information
The Student Management System is a web-based application designed to manage student information efficiently. It allows administrators to add, update, delete, and view student records. Teachers can manage attendance, courses, subjects, and examination marks. Students can log in to view their profiles, attendance records, and examination results. The main objective is to reduce manual work, improve data accuracy, and simplify academic management.

## User stories
| ID | User Story |
|--|--|
|US-01|As an admin, I want to log in securely so that I can manage the system.|
|US-02|As a teacher, I want to log in so that I can access my teaching activities.|
|US-03|As an admin, I want to add a new student so that student details are stored in the system.|
|US-04|As an admin, I want to delete student records so that inactive records can be removed.|
|US-05|As an admin, I want to add teachers so that teacher information is maintained.|

# Acceptance Criteria (Given, When, Then)
## Successful login
-Given the admin has a registered account.
-When the admin enters valid email and password.
-Then the system should authenticate the admin and redirect to the dashboard.
## Invalid login
-Given the admin is on the login page.
-When the admin enters an incorrect password.
-Then the system should display an appropriate error message.

# (DOR)
-Student registration requirements are clear.
-Required fields are identified.
-Duplicate registration validation is defined.

# (DOD)
-Admin can successfully add a student.
-Mandatory field validation works.
-Duplicate registration is prevented.
