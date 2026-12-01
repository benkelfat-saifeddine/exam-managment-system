# Exam Management System – Backend

A backend application designed to manage university examination processes, built with **FastAPI** and **PostgreSQL**.

The system is designed to support academic examination workflows, including user management, examination organization, room allocation, scheduling, and examination timetable publication.

**Project Status: Under Development**

> **Current Implementation Scope:** The backend currently includes database configuration, database models and migrations, authentication, and Role-Based Access Control (RBAC). Additional examination-related domains are represented in the database design, but their application workflows are not yet implemented.

## Overview

The project follows a modular backend architecture designed to provide a maintainable foundation for university examination management.

The current development focus is on establishing a secure authentication and authorization system, supported by a structured relational database and migration management.

## Technology Stack

- **Language:** Python
- **Backend Framework:** FastAPI
- **Database:** PostgreSQL
- **ORM:** SQLAlchemy
- **Data Validation:** Pydantic
- **Database Migrations:** Alembic
- **Authentication:** JSON Web Tokens (JWT)
- **Password Hashing:** Argon2 using `pwdlib`
- **Version Control:** Git and GitHub

## Architecture

The backend follows a modular structure, separating application concerns into dedicated packages.

```text
backend/
├── alembic/
│   └── versions/
├── app/
│   ├── core/
│   │   ├── config.py
│   │   └── security.py
│   ├── database/
│   │   ├── base.py
│   │   ├── connection.py
│   │   └── session.py
│   ├── modules/
│   │   ├── auth/
│   │   ├── users/
│   │   ├── students/
│   │   ├── teachers/
│   │   ├── academic_structure/
│   │   ├── teaching/
│   │   ├── groups/
│   │   ├── exams/
│   │   ├── rooms/
│   │   ├── invigilations/
│   │   ├── timetables/
│   │   ├── publication/
│   │   ├── scheduling_validation/
│   │   ├── notifications/
│   │   └── settings/
│   └── main.py
├── private_import/
├── scripts/
├── .env.example
├── .gitignore
└── alembic.ini
```

**Note:** The presence of a module directory or database model does not necessarily mean that its business logic or API workflows have been implemented.

## Database Design

The project currently includes a PostgreSQL database schema consisting of **32 tables**, managed through SQLAlchemy models and Alembic migrations.

The database design covers several domains:

| Domain | Database Design Scope |
|---|---|
| Users and Roles | Users, roles, and user-role associations |
| Students | Student records and registration-code hashes |
| Teachers | Teacher records and registration-code hashes |
| Academic Structure | Academic years, cohorts, and student enrollments |
| Teaching | Teaching-related entities |
| Groups | Teaching groups and memberships |
| Examinations | Examination-related entities and targets |
| Rooms | Rooms and equipment |
| Room Allocations | Room allocations and allocated students |
| Invigilations | Invigilation assignments |
| Scheduling | Schedule versions and schedule changes |
| Notifications | Notification records |
| Settings | System settings |
| Authentication | Refresh-token session records |

The database design incorporates relational constraints and migration history to support schema evolution and data consistency.

**Implementation distinction:** These database structures represent the designed data model. Most associated business workflows and API operations have not yet been developed.

## Implemented Features

### 1. Authentication

The authentication module currently provides:

- User login.
- Password hashing using Argon2 through `pwdlib`.
- JWT-based authentication using HS256.
- Access tokens with a 15-minute expiration.
- Refresh tokens with a 7-day expiration.
- Persistent refresh-token session records.
- JWT `jti` identifiers for session tracking.
- Refresh-session revocation tracking through `revoked_at`.
- Retrieval of the currently authenticated user.

### 2. Role-Based Access Control (RBAC)

The authorization system supports five application roles:

- Admin
- Examination Manager
- Chef de département
- Teacher
- Student

Implemented authorization mechanisms include:

- A many-to-many relationship between users and roles through the `UserRole` association.
- Support for assigning multiple roles to a user.
- Current-user authentication dependencies.
- Role-based authorization through `require_roles`.
- HTTP 403 responses when a user lacks the required role.

The Chef de département is modeled as a separate role rather than being merged with the Admin or Examination Manager roles.

### 3. User and Account Foundations

The backend includes user-related models, schemas, services, and routing components.

Student and teacher records also include database support for registration-code hashes, intended to support controlled account registration.

**Note:** Complete student and teacher self-registration workflows are not currently implemented.

### 4. Data Import

A Python import script is included for importing student and teacher records from CSV files.

The import process was manually executed and verified with sample student and teacher data during development.

## Security Design

The implemented authentication foundation includes:

- Argon2 password hashing.
- Signed JWT tokens.
- Separate access-token and refresh-token lifetimes.
- Persistent refresh-token session tracking.
- Token identifiers for distinguishing sessions.
- Role-based endpoint protection.
- Environment-based application configuration for sensitive settings.

## Current Development Status

| Component | Status |
|---|---|
| Database connection and configuration | Implemented |
| SQLAlchemy models and database schema | Created |
| Alembic migrations | Created |
| Authentication | Implemented |
| JWT access and refresh tokens | Implemented |
| Refresh-token session tracking | Implemented |
| User and role foundations | Implemented |
| Role-Based Access Control | Implemented |
| Student and teacher CSV import | Implemented and manually tested |
| Examination management workflows | Not implemented |
| Timetable management workflows | Not implemented |
| Scheduling conflict detection | Not implemented |
| Room allocation workflows | Not implemented |
| Invigilator assignment workflows | Not implemented |
| Examination publication workflows | Not implemented |
| Notification workflows | Not implemented |
| Audit journal | Not implemented |

## Development Roadmap

The project is under active development. The next development stages focus on:

- Implementing examination management operations.
- Developing timetable management.
- Implementing room allocation and invigilation workflows.
- Developing scheduling validation and conflict detection.
- Implementing examination timetable approval and publication.
- Integrating notification and audit mechanisms.

## Project Goals

The main goals of this project are to:

- Build a structured backend for university examination management.
- Apply software engineering principles and modular architecture.
- Implement secure authentication and role-based authorization.
- Design a consistent relational database.
- Develop maintainable and scalable REST APIs.
- Establish a reliable foundation for examination-related workflows.

---

**Project Status:** Under Development  
**Backend Framework:** FastAPI  
**Database:** PostgreSQL  
**Current Implementation Focus:** Authentication & RBAC
