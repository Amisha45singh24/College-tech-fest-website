# 🎓 College Tech Fest Management System

A web-based **College Tech Fest Management System** developed using **PHP and MySQL**.

The system is designed to manage a college technical festival digitally, including student registrations, events, participants, schedules, event coordinators, results, announcements, and overall fest management.

---

## 📌 Project Overview

**Project Name:** College Tech Fest

**Technology Used:**
- Frontend: HTML5, CSS3, JavaScript
- Backend: PHP
- Database: MySQL
- Server: XAMPP / Apache
- Database Management: phpMyAdmin
- Version Control: Git & GitHub

### 🎯 Objective

The main objective of this project is to provide a centralized platform for managing a college tech fest.

Instead of maintaining participant registrations, event details, schedules, and results manually, the system allows organizers and students to manage these activities through a web application.

---

# 🚀 Main Features

### 👨‍🎓 Student / Participant

- Student registration and login
- Browse available tech-fest events
- View event details
- Register for events
- View registered events
- View event schedule
- Check announcements
- View results

### 👨‍💼 Admin / Organizer

- Admin login
- Manage students
- Manage events
- Create and update events
- Manage event registrations
- Assign event coordinators
- Manage schedules
- Publish announcements
- Enter and publish results
- View participant information
- Manage the complete tech fest

### 👨‍🏫 Event Coordinator

- Coordinator login
- View assigned event
- View registered participants
- Manage event activities
- Update participant status
- Submit event results

---

# 🧩 Project Modules

The project is divided into the following modules:

| Module | Description |
|---|---|
| Authentication | Login, registration and logout |
| Student Management | Manage participant/student information |
| Event Management | Create and manage technical events |
| Registration | Allow students to register for events |
| Schedule Management | Manage event date, time and venue |
| Coordinator Management | Assign coordinators to events |
| Announcement | Publish important fest announcements |
| Result Management | Add and publish event results |
| Admin Dashboard | Central control panel |
| Reports | View registrations, events and results |

---

# 👥 Team Project Task Distribution

The project can be divided among **3 team members**.

## 👤 Team Member 1 — Frontend & Student Module

### Responsibilities

- Design the homepage
- Create navigation bar and footer
- Create event listing pages
- Design student registration page
- Design login page
- Create student dashboard
- Create event details page
- Create event registration interface
- Implement HTML/CSS/JavaScript
- Make website responsive

### Main Files

```text
index.php
events.php
event-details.php
register.php
login.php
student/
    dashboard.php
    profile.php
    my-events.php
    schedule.php
assets/
    css/
    js/
    images/
```

### Main Tasks

- UI/UX design
- Student registration interface
- Event browsing
- Student dashboard
- Frontend validation
- Responsive design

---

# 👤 Team Member 2 — PHP Backend & Database

### Responsibilities

- Develop PHP backend
- Create MySQL database
- Create database tables
- Write SQL queries
- Connect PHP with MySQL
- Implement authentication
- Implement event registration
- Implement CRUD operations
- Handle form submissions
- Implement session management

### Main Files

```text
config/
    database.php

auth/
    login.php
    register.php
    logout.php

student/
    register-event.php
    my-events.php

admin/
    events/
    students/
    registrations/

database/
    database.sql
```

### Main Tasks

- Database connection
- User authentication
- CRUD operations
- Event registration logic
- Data validation
- Session handling
- Database security

---

# 👤 Team Member 3 — Admin, Coordinator & Management Module

### Responsibilities

- Develop admin dashboard
- Manage events
- Manage students
- Manage coordinators
- Manage registrations
- Manage schedules
- Manage announcements
- Manage results
- Generate basic reports

### Main Files

```text
admin/
    dashboard.php
    students.php
    events.php
    registrations.php
    coordinators.php
    schedule.php
    announcements.php
    results.php

coordinator/
    dashboard.php
    participants.php
    results.php
```

### Main Tasks

- Admin dashboard
- Event management
- Coordinator management
- Schedule management
- Announcement management
- Result management
- Reports

---

# 📊 Project Management Responsibilities

Apart from coding, the team should also manage the project properly.

## 1. Requirement Analysis

Identify what the system needs.

### Requirements

- Student registration
- Student login
- Admin login
- Event creation
- Event registration
- Event scheduling
- Coordinator assignment
- Announcement management
- Result management

---

## 2. Project Planning

The team should divide the project into smaller tasks.

### Example

```text
Requirement Analysis
        ↓
Database Design
        ↓
UI Design
        ↓
PHP Development
        ↓
MySQL Integration
        ↓
Testing
        ↓
Bug Fixing
        ↓
Deployment
```

---

# 🗂️ Complete Project File Structure

```text
college-tech-fest/
│
├── README.md
│
├── index.php
├── about.php
├── events.php
├── event-details.php
├── contact.php
│
├── config/
│   └── database.php
│
├── auth/
│   ├── login.php
│   ├── register.php
│   └── logout.php
│
├── student/
│   ├── dashboard.php
│   ├── profile.php
│   ├── my-events.php
│   ├── register-event.php
│   └── schedule.php
│
├── admin/
│   ├── dashboard.php
│   ├── students.php
│   ├── events.php
│   ├── registrations.php
│   ├── coordinators.php
│   ├── schedule.php
│   ├── announcements.php
│   └── results.php
│
├── coordinator/
│   ├── dashboard.php
│   ├── participants.php
│   └── results.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navbar.php
│   └── auth-check.php
│
├── assets/
│   ├── css/
│   │   └── style.css
│   │
│   ├── js/
│   │   └── script.js
│   │
│   └── images/
│
├── database/
│   └── database.sql
│
└── uploads/
```

---

# 🗄️ Database Design

Database Name:

```text
college_tech_fest
```

The project uses **MySQL** as the database.

---

# 📋 Database Tables

## 1. users

Stores student, admin and coordinator login information.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| name | VARCHAR(100) | User name |
| email | VARCHAR(100) | Email |
| password | VARCHAR(255) | Password |
| phone | VARCHAR(15) | Phone |
| role | ENUM | student/admin/coordinator |
| created_at | TIMESTAMP | Registration date |

---

## 2. events

Stores information about tech-fest events.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| event_name | VARCHAR(150) | Event name |
| description | TEXT | Event description |
| category | VARCHAR(100) | Event category |
| venue | VARCHAR(150) | Event venue |
| event_date | DATE | Event date |
| event_time | TIME | Event time |
| max_participants | INT | Maximum participants |
| coordinator_id | INT | Event coordinator |
| status | ENUM | active/inactive |
| created_at | TIMESTAMP | Creation date |

---

## 3. registrations

Stores student event registrations.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| user_id | INT | Student ID |
| event_id | INT | Event ID |
| registration_date | TIMESTAMP | Registration date |
| status | ENUM | registered/cancelled |

---

## 4. coordinators

Stores event coordinator information.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| user_id | INT | User ID |
| department | VARCHAR(100) | Department |
| designation | VARCHAR(100) | Designation |

---

## 5. announcements

Stores announcements related to the tech fest.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| title | VARCHAR(200) | Announcement title |
| message | TEXT | Announcement |
| posted_by | INT | Admin ID |
| created_at | TIMESTAMP | Date |

---

## 6. results

Stores event winners and results.

| Column | Type | Description |
|---|---|---|
| id | INT | Primary Key |
| event_id | INT | Event |
| user_id | INT | Participant |
| position | VARCHAR(50) | Winner position |
| score | DECIMAL(10,2) | Score |
| remarks | TEXT | Remarks |
| created_at | TIMESTAMP | Date |

---

# 🔗 Database Relationships

```text
                    USERS
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
    STUDENTS     COORDINATORS      ADMIN
        │             │
        │             │
        ▼             ▼
   REGISTRATIONS    EVENTS
        │             │
        └──────┬──────┘
               │
               ▼
            RESULTS

EVENTS
   │
   ├── REGISTRATIONS
   │
   ├── SCHEDULE
   │
   └── COORDINATOR

ADMIN
   │
   └── ANNOUNCEMENTS
```

### Important Relationships

```text
users.id
   ↓
registrations.user_id

events.id
   ↓
registrations.event_id

users.id
   ↓
events.coordinator_id

events.id
   ↓
results.event_id

users.id
   ↓
results.user_id
```

---

# 🔐 Authentication

The system contains role-based authentication.

### Student

```text
Student Login
     ↓
Student Dashboard
     ↓
Browse Events
     ↓
Register for Event
     ↓
View Schedule
     ↓
View Results
```

### Admin

```text
Admin Login
     ↓
Admin Dashboard
     ↓
Manage Students
Manage Events
Manage Registrations
Manage Coordinators
Manage Schedule
Manage Announcements
Manage Results
```

### Coordinator

```text
Coordinator Login
       ↓
Coordinator Dashboard
       ↓
View Assigned Event
       ↓
View Participants
       ↓
Manage Event
       ↓
Submit Results
```

---

# 🔄 CRUD Operations

The system uses CRUD operations.

### C — Create

Examples:

```text
Create Student
Create Event
Create Announcement
Create Registration
Create Result
```

### R — Read

Examples:

```text
View Students
View Events
View Registrations
View Schedule
View Results
```

### U — Update

Examples:

```text
Update Student
Update Event
Update Schedule
Update Announcement
Update Result
```

### D — Delete

Examples:

```text
Delete Event
Delete Registration
Delete Announcement
Delete Student
```

---

# 🔌 PHP & MySQL Connection

The database connection is handled through:

```text
config/database.php
```

Example:

```php
<?php

$host = "localhost";
$username = "root";
$password = "";
$database = "college_tech_fest";

$conn = new mysqli($host, $username, $password, $database);

if ($conn->connect_error) {
    die("Database connection failed: " . $conn->connect_error);
}

$conn->set_charset("utf8mb4");
?>
```

---

# 🛠️ Installation & Setup

## Step 1 — Install XAMPP

Install XAMPP and start:

```text
Apache
MySQL
```

---

## Step 2 — Clone the Repository

```bash
git clone https://github.com/yourusername/college-tech-fest.git
```

---

## Step 3 — Move Project to htdocs

Place the project inside:

```text
C:\xampp\htdocs\
```

Example:

```text
C:\xampp\htdocs\college-tech-fest
```

---

# 🗄️ Step 4 — Create Database

Open:

```text
http://localhost/phpmyadmin
```

Create database:

```text
college_tech_fest
```

---

# 📥 Step 5 — Import Database

Open:

```text
phpMyAdmin
    ↓
college_tech_fest
    ↓
Import
```

Select:

```text
database/database.sql
```

Then click:

```text
Go
```

---

# ▶️ Step 6 — Run the Project

Open:

```text
http://localhost/college-tech-fest/
```

The homepage should now load.

---

# 🔑 Default Admin

For development, an administrator account can be created through the database.

Example:

```text
Email: admin@example.com
Password: admin123
Role: admin
```

> For a real deployment, passwords must be securely hashed and default credentials must be changed.

---

# 🧪 Testing

The team should test every major module.

### Authentication Testing

- Valid login
- Invalid login
- Registration
- Logout
- Unauthorized page access

### Event Testing

- Create event
- Edit event
- Delete event
- View event
- Event registration

### Registration Testing

- Student registration
- Duplicate registration prevention
- Registration cancellation
- Registration status

### Admin Testing

- Student management
- Event management
- Coordinator management
- Announcement management
- Result management

---

# 🐛 Bug Management

When a bug is found, record:

```text
Bug ID
Title
Description
Steps to Reproduce
Expected Result
Actual Result
Priority
Assigned Member
Status
```

Example:

```text
Bug ID: BUG-001

Title:
Student can register twice for the same event.

Priority:
High

Assigned To:
Team Member 2

Status:
Fixed
```

---

# 📋 Team Task Management

The team can use the following workflow:

```text
To Do
  ↓
In Progress
  ↓
Testing
  ↓
Fixed / Completed
```

### Example Task Board

| Task | Assigned To | Status |
|---|---|---|
| Homepage | Member 1 | Completed |
| Student Registration | Member 1 | In Progress |
| Database Design | Member 2 | Completed |
| PHP Authentication | Member 2 | In Progress |
| Event CRUD | Member 2 | In Progress |
| Admin Dashboard | Member 3 | In Progress |
| Coordinator Module | Member 3 | To Do |
| Result Module | Member 3 | To Do |
| Testing | All Members | To Do |

---

# 🌳 GitHub Branch Strategy

Each team member should work on their own branch.

```text
main
 │
 ├── frontend
 │
 ├── backend
 │
 └── admin-module
```

Example:

```bash
git checkout -b frontend
```

```bash
git checkout -b backend
```

```bash
git checkout -b admin-module
```

After completing a task:

```bash
git add .
git commit -m "Added event registration module"
git push origin frontend
```

Then create a **Pull Request** on GitHub.

---

# 💻 Git Workflow

```text
Clone Repository
       ↓
Create Branch
       ↓
Work on Task
       ↓
Test Code
       ↓
git add
       ↓
git commit
       ↓
git push
       ↓
Pull Request
       ↓
Code Review
       ↓
Merge into main
```

---

# 🔒 Security Considerations

The project should follow basic security practices:

- Password hashing using `password_hash()`
- Password verification using `password_verify()`
- Prepared SQL statements
- Session-based authentication
- Input validation
- Input sanitization
- Role-based access control
- Prevent unauthorized admin access
- CSRF protection for important forms

---

# 📱 Responsive Design

The website should work on:

```text
💻 Desktop
💻 Laptop
📱 Tablet
📱 Mobile
```

CSS media queries can be used for responsive layouts.

---

# 📊 Future Enhancements

Possible future improvements include:

- Online payment for paid events
- QR-based event check-in
- Certificate generation
- Email notifications
- SMS notifications
- Live event status
- Leaderboard
- Attendance tracking
- Analytics dashboard
- Export reports to PDF/Excel
- QR code-based participant verification

---

# 👨‍💻 Team Members

| Member | Responsibility |
|---|---|
| Member 1 | Frontend & Student Module |
| Member 2 | PHP Backend & Database |
| Member 3 | Admin & Coordinator Module |

---

# 🏆 Expected Outcome

The final system will provide a centralized platform through which:

```text
Students
   ↓
Register
   ↓
Select Events
   ↓
Receive Schedule
   ↓
Participate
   ↓
View Results
```

while organizers can:

```text
Manage Students
       ↓
Manage Events
       ↓
Manage Coordinators
       ↓
Manage Schedule
       ↓
Manage Registrations
       ↓
Publish Results
```

This makes the college tech fest easier to organize, manage, and monitor.

---

# 📄 License

This project is developed for **academic/educational purposes** as a college team project.

---

## ⭐ Conclusion

**College Tech Fest Management System** provides a complete web-based solution for managing a technical festival using **PHP and MySQL**.

The project demonstrates:

- Web development
- PHP backend development
- MySQL database management
- CRUD operations
- Authentication
- Role-based access
- Team collaboration
- GitHub version control
- Project management
- Software testing
