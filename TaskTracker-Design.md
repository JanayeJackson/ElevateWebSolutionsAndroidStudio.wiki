# TaskTracker

## Overview
TaskTracker is a simple team-based to-do list mobile application for Android. It uses Room database for persistence, LiveData for UI updates, and includes basic authentication and admin features. This document outlines the finalized, reduced-scope plan for implementation by a junior development team.

---
## Team Members
- **Janaye J**
- **Savannah K**
- **Isaiah S**
- **Xavier M**

---
## Rubric Strategy
### Required (110 pts)
- Room DB w/ 3 tables, Activities, Login, Landing Page, PRs, Unit Tests

### Optional (94 pts)
- RecyclerView (10)
- LiveData (10)
- Intent Factory (10)
- Intent Tests (20)
- Database Tests (20)
- External Library (e.g. Glide) (16)
- Fragments (8)

---
## Features (Minimum Viable Product)
- User login via Room DB (with admin flag)
- Task list view with RecyclerView
- Add/Edit/Delete tasks
- Admin-only content on landing page
- ViewModel + LiveData integration
- Unit tests and database tests
- Intent factory pattern

---
## Database Entities
### User
- `userId`: Int (Primary Key)
- `username`: String
- `password`: String
- `isAdmin`: Boolean

### Task
- `taskId`: Int (Primary Key)
- `title`: String
- `description`: String
- `status`: String

---
## Activities
- **LoginActivity**: User enters credentials
- **LandingActivity**: Displays user info and admin-only controls if `isAdmin = true`
- **TaskListActivity** (RecyclerView): Lists tasks with support for navigation

---
## Architecture
- **Room Database**: For persistence of tasks and users
- **MVVM**: ViewModel + LiveData bound to UI
- **Repository Pattern**: For clean data access
- **Intent Factory Pattern**: Static creation of activity Intents

---
## Milestones & Timeline
- **Milestone 1 (Due Aug 5)**: Project setup, Room DB, User/Task entities
- **Milestone 2 (Due Aug 11)**: UI, task list, login, admin views
- **Milestone 3 (Due Aug 15)**: Tests, polish, final walkthrough video

---
## User Stories
- As a user, I want to log in so I can access my tasks
- As a user, I want to see a list of my tasks
- As a user, I want to add, edit, and delete tasks
- As an admin, I want to access admin-only features
- As a user, I want the task list to update automatically
- As a developer, I want to test database and navigation logic

---
## Layout

```mermaid
flowchart TD
    A[App Launch] --> B[LoginActivity]
    B -->|Valid Credentials| C[LandingActivity]
    B -->|Invalid Credentials| B[Show Error Toast]

    C --> D[TaskListActivity]
    C -->|Admin Only| E[Admin Controls Panel]

    D --> F[RecyclerView: Task List]
    F --> G[Click Task Item --> EditTaskActivity]

    G --> H[Update Task or Delete]

    C -->|Logout| B

```

---
## Entity Layout
The assignment MUST use a database and must have at least three tables
```mermaid
erDiagram

    USER ||--o{ TASK : creates
    USER {
        INT userId PK
        STRING username
        STRING password
        BOOLEAN isAdmin
    }

    TASK {
        INT taskId PK
        STRING title
        STRING description
        STRING status
        INT assignedUserId FK
    }

    TASK ||--o{ COMMENT : has
    COMMENT {
        INT commentId PK
        INT taskId FK
        INT authorId FK
        STRING text
        DATETIME timestamp
    }

    USER ||--o{ COMMENT : writes
```

## Task Breakdown by Team Member

### Janaye Jackson
- **Add Room Dependencies and Configure Build Files**
  - Rubric: Project Setup (Required)
  - Milestone: M1
- **Implement LandingActivity (User + Admin Views)**
  - Rubric: Activities, Admin Landing Page (Required)
  - Milestone: M2
- **Document Intent Factory Pattern for Activities**
  - Rubric: Intent Factory (Optional – 10 pts)
  - Milestone: M3

### Savannah Kestral
- **Create User Entity with Admin Flag**
  - Rubric: Persistence / Room DB (Required)
  - Milestone: M1
- **Implement LoginActivity with Room Authentication**
  - Rubric: Login Page (Required), Activities
  - Milestone: M2
- **Create Database Test: Insert + Delete User**
  - Rubric: Unit Test (Required), DB Test (Optional – 20 pts)
  - Milestone: M3
- **Define AppDatabase Class with Room Annotations**
  - Rubric: Persistence (Required)
  - Milestone: M1

### Isaiah Suarez
- **Create Task Entity and DAO**
  - Rubric: Persistence / Room DB (Required)
  - Milestone: M1
- **Build RecyclerView Adapter and ViewHolder for Tasks**
  - Rubric: RecyclerView (Optional – 10 pts)
  - Milestone: M2
- **Create RecyclerView Navigation Test**
  - Rubric: Unit Test (Required), Intent Test (Optional – 20 pts)
  - Milestone: M3

### Xavier Mendoza
- **Implement Singleton Pattern for AppDatabase Access**
  - Rubric: Persistence / Room Singleton Setup (Required)
  - Milestone: M1
- **Inflate RecyclerView Layout in Activity**
  - Rubric: RecyclerView + Layout (Optional)
  - Milestone: M2
- **Implement ViewModel + LiveData for Task List**
  - Rubric: LiveData + MVVM (Optional – 10 pts)
  - Milestone: M2