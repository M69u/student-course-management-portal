# Student Course Management Portal

A full-stack J2EE web application for managing student registration, authentication, course enrollment, and payment tracking. Built using Java, JSP, Servlets, JDBC, MySQL, and Tailwind CSS following a layered architecture with DAO and DTO design patterns.

---

## Features

- Student registration and login system
- Session-based authentication using HttpSession
- Student profile management
- Course enrollment and course management
- Payment tracking and transaction handling
- Admin dashboard for managing students, courses, and payments
- CRUD operations with MySQL database integration
- Responsive frontend UI using Tailwind CSS and Bootstrap

---

## Tech Stack

### Backend
- Java
- JSP
- Servlets
- JDBC
- Apache Tomcat

### Database
- MySQL

### Frontend
- HTML
- JSP
- Tailwind CSS
- Bootstrap

### Design Patterns / Concepts
- DAO Pattern
- DTO Pattern
- MVC Architecture
- Session Management
- PreparedStatement for secure SQL queries

---

## Project Structure

```bash
src/
 └── main/
      ├── java/
      │    ├── admin/
      │    ├── connection/
      │    ├── dao/
      │    ├── dto/
      │    └── servlet/
      │
      ├── resources/
      │    └── db.properties.example
      │
      └── webapp/
           ├── *.jsp
           ├── css/
           └── assets/
