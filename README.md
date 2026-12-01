# 🎓 College Tech Fest Management System

## 📌 Project Overview

The **College Tech Fest Management System** is a web-based application developed to simplify the management of college technical festivals.

The platform provides a centralized system where students can explore technical events, register for competitions, view event details, and track their registrations.

Administrators and event organizers can manage events, monitor registrations, publish announcements, and coordinate fest activities.

The project is developed using **PHP, MySQL, HTML, CSS, and JavaScript**.

## 🎯 Project Objectives

- Provide a centralized platform for college technical fest activities.
- Allow students to register for different technical events.
- Simplify event creation and management.
- Help organizers monitor student participation.
- Provide an admin dashboard for managing the entire fest.
- Reduce manual registration and record-keeping.

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| HTML5 | Website structure |
| CSS3 | Styling and layout |
| JavaScript | Client-side interactions |
| PHP | Backend development |
| MySQL | Database management |
| XAMPP | Local development server |
| Git & GitHub | Version control and collaboration |

## ✨ Main Features

### 1. Student Module
- Student registration and login.
- View available technical events.
- Explore event details, dates, and venues.
- Register for events.
- View registered events.
- Manage student profile.

### 2. Event Organizer Module
- Organizer login.
- Create new events.
- Update existing event details.
- Delete or close events.
- View event registrations.
- Monitor participant information.

### 3. Admin Module
- Admin authentication.
- Manage student accounts.
- Manage event organizers.
- View and manage all events.
- Monitor event registrations.
- Publish announcements.
- Access the overall fest dashboard.

### 4. Event Management
- Technical competitions.
- Coding challenges.
- Hackathons.
- Project exhibitions.
- Technical quizzes.
- Workshops and seminars.

## 📂 Project Structure

```text
college-tech-fest/
│
├── index.php
├── about.php
├── events.php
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
│   ├── my_events.php
│   └── event_register.php
│
├── organizer/
│   ├── dashboard.php
│   ├── add_event.php
│   ├── edit_event.php
│   └── manage_events.php
│
├── admin/
│   ├── dashboard.php
│   ├── manage_users.php
│   ├── manage_events.php
│   └── manage_registrations.php
│
├── includes/
│   ├── header.php
│   ├── footer.php
│   ├── navbar.php
│   └── auth_check.php
│
├── assets/
│   ├── css/
│   ├── js/
│   └── images/
│
├── database/
│   └── college_tech_fest.sql
│
├── README.md
└── .gitignore
```

## 🗄️ Database Structure

Database Name: `college_tech_fest`

The database contains the following tables:

| Table | Description |
|---|---|
| users | Stores student, admin and organizer information |
| events | Stores technical fest event details |
| registrations | Stores student event registrations |
| announcements | Stores fest notifications |
| teams | Stores team details for group competitions |

### Database Relationships

- One user can register for multiple events.
- One event can have multiple student registrations.
- One organizer can manage multiple events.
- One admin or organizer can publish announcements.
- One event can have multiple participating teams.

## 👨‍💻 Team Task Distribution

| Team Member | Assigned Module | Responsibilities |
|---|---|---|
| Member 1 | Authentication | Login, signup, logout and session management |
| Member 2 | Student Dashboard | Profile, dashboard and registered events |
| Member 3 | Event Management | Add, edit, delete and display events |
| Member 4 | Registration System | Event registration and registration status |
| Member 5 | Admin Panel | User management and overall event monitoring |

**Note:** All members are responsible for testing, debugging, documentation and GitHub collaboration.

## 📋 Project Development Tasks

### Phase 1: Planning
- [ ] Finalize project requirements.
- [ ] Identify user roles.
- [ ] Design website wireframes.
- [ ] Create database schema.
- [ ] Divide tasks among team members.

### Phase 2: Frontend Development
- [ ] Develop homepage.
- [ ] Create navigation bar and footer.
- [ ] Design login and registration pages.
- [ ] Create student dashboard.
- [ ] Design event listing pages.
- [ ] Make the website responsive.

### Phase 3: Backend Development
- [ ] Configure PHP and MySQL connection.
- [ ] Implement student authentication.
- [ ] Implement organizer authentication.
- [ ] Implement admin authentication.
- [ ] Develop event CRUD operations.
- [ ] Implement event registration.
- [ ] Develop admin dashboard.

### Phase 4: Database Integration
- [ ] Create MySQL database.
- [ ] Create required database tables.
- [ ] Establish primary and foreign keys.
- [ ] Connect PHP pages with MySQL.
- [ ] Test database operations.

### Phase 5: Testing and Integration
- [ ] Integrate all team modules.
- [ ] Test login and registration.
- [ ] Test event creation and updating.
- [ ] Test event registration.
- [ ] Fix bugs and errors.
- [ ] Perform final system testing.

### Phase 6: Deployment and Documentation
- [ ] Complete project documentation.
- [ ] Upload source code to GitHub.
- [ ] Add database export file.
- [ ] Prepare project demonstration.
- [ ] Complete final project review.

## ⚙️ Installation and Setup

### Requirements
- XAMPP
- PHP
- MySQL
- phpMyAdmin
- Visual Studio Code
- Web Browser

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/college-tech-fest.git
```

### Step 2: Move Project

Move the project folder into:

```text
C:/xampp/htdocs/
```

### Step 3: Start XAMPP

Start the following services:
- Apache
- MySQL

### Step 4: Create Database

1. Open `http://localhost/phpmyadmin`.
2. Create a database named `college_tech_fest`.
3. Import `database/college_tech_fest.sql`.

### Step 5: Configure Database

Update your `config/database.php` file with your local database credentials.

### Step 6: Run Project

Open the browser and visit:

```text
http://localhost/college-tech-fest/
```

## 🔐 Security Considerations

- Use PHP password hashing for passwords.
- Use prepared statements to prevent SQL injection.
- Validate user inputs.
- Implement session-based authentication.
- Restrict admin and organizer pages using role-based authorization.
- Validate event registrations on the server.

## 🤝 Team Collaboration

We use Git and GitHub for collaborative development.

### Git Workflow

1. Clone the repository.
2. Create your own feature branch.
3. Work only on your assigned module.
4. Commit your changes regularly.
5. Push your branch to GitHub.
6. Create a Pull Request.
7. Review and merge changes into the main branch.

Example:

```bash
git checkout -b feature/student-dashboard

git add .

git commit -m "Added student dashboard"

git push origin feature/student-dashboard
```

## 🚀 Future Enhancements

- Online payment integration.
- QR-code-based event check-in.
- Automated email notifications.
- Digital participation certificates.
- Event feedback and ratings.
- Live event updates.
- Team-based competition registration.

## 📌 Project Status

Currently under development.

## 👥 Contributors

- Member 1 – Authentication
- Member 2 – Student Dashboard
- Member 3 – Event Management
- Member 4 – Event Registration
- Member 5 – Admin Panel

## 📄 License

This project is developed for academic purposes as a college team project.
