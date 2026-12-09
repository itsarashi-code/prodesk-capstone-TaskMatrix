# TaskMatrix
### Team and Project Management Platform

TaskMatrix is a full-stack project management application designed to help teams organize their work, manage projects and keep track of tasks in one place.

The platform will allow users to create workspaces, manage projects, assign tasks to team members and monitor progress through a Kanban board. The main goal is to make team collaboration and project tracking easier through a simple and organized interface.

## Project Information

- **Project Name:** TaskMatrix
- **Project Type:** Team and Project Management Platform
- **Track:** Fullstack Development
- **Development:** Individual Capstone Project
- **Architecture:** MERN Stack

## Problem Statement

Managing multiple projects and team tasks can become difficult when work details, deadlines and responsibilities are spread across different platforms.

TaskMatrix aims to solve this problem by providing a single workspace where users can organize projects, assign responsibilities, track progress and stay updated on ongoing activities.

## Project Objectives

- Provide a central place to manage projects and tasks.
- Make task assignment and progress tracking easier.
- Help teams manage deadlines and priorities.
- Provide clear visibility into project progress.
- Support collaboration between workspace members.

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React.js (Vite) |
| Styling | Tailwind CSS |
| UI Components | Shadcn UI |
| Backend | Node.js |
| API | Express.js |
| Database | MongoDB |
| Authentication | JWT |
| Password Security | bcrypt |
| Real-time Updates | Socket.io |
| Version Control | Git and GitHub |
| Design | Figma |
| Architecture Diagrams | Draw.io |

## User Roles

### 1. Workspace Admin
- Create and manage workspaces.
- Invite and manage workspace members.
- Create and manage projects.
- Assign tasks and manage project activities.

### 2. Project Member
- View assigned projects and tasks.
- Update task status.
- Add comments to tasks.
- View deadlines and project activities.

## Core Features

Features are prioritized according to their importance for the first working version.

### P0 – Essential Features

1. **User Authentication**
   - User registration and login.
   - Secure password storage.
   - JWT-based authentication.

2. **Workspace Management**
   - Create and manage workspaces.
   - Add and manage workspace members.
   - Role-based access permissions.

3. **Project Management**
   - Create, view, update and delete projects.
   - Organize projects inside workspaces.
   - Track project status.

4. **Task Management**
   - Create, edit and delete tasks.
   - Assign tasks to team members.
   - Set task priorities and deadlines.
   - Update task status.

5. **Kanban Board**
   - Organize tasks into To Do, In Progress and Done columns.
   - Move tasks between columns using drag and drop.
   - Display task details on the board.

### P1 – Important Features

- Task comments and discussions.
- Project activity feed.
- Search and filter tasks.
- Member and role management.
- Responsive dashboard for mobile devices.

### P2 – Advanced Features

- Real-time task updates using Socket.io.
- In-app notifications.
- Project progress analytics.
- Dashboard activity summaries.

## Database Architecture

TaskMatrix will use MongoDB with four main collections.

### 1. Users
Stores user account and profile information.

Fields:
- _id
- name
- email
- password
- createdAt
- updatedAt

### 2. Workspaces
Stores workspace information and member details.

Fields:
- _id
- name
- description
- owner (User reference)
- members (User references with roles)
- createdAt
- updatedAt

### 3. Projects
Stores projects created inside workspaces.

Fields:
- _id
- name
- description
- workspace (Workspace reference)
- createdBy (User reference)
- startDate
- dueDate
- status
- createdAt
- updatedAt

### 4. Tasks
Stores individual tasks belonging to projects.

Fields:
- _id
- title
- description
- project (Project reference)
- assignedTo (User reference)
- createdBy (User reference)
- priority
- status
- dueDate
- createdAt
- updatedAt

**Database Relationships**

- One user can own or participate in multiple workspaces.
- One workspace can contain multiple projects.
- One project can contain multiple tasks.
- A user can be assigned multiple tasks.
- Each task belongs to one project.

MongoDB references will be used to connect related documents.

## API Architecture

The backend will provide REST APIs for communication between the frontend and database.

### Authentication
- POST /api/auth/register
- POST /api/auth/login
- GET /api/auth/me

### Workspaces
- POST /api/workspaces
- GET /api/workspaces
- GET /api/workspaces/:id
- PUT /api/workspaces/:id
- DELETE /api/workspaces/:id

### Projects
- POST /api/projects
- GET /api/projects
- GET /api/projects/:id
- PUT /api/projects/:id
- DELETE /api/projects/:id

### Tasks
- POST /api/tasks
- GET /api/tasks
- GET /api/tasks/:id
- PUT /api/tasks/:id
- PATCH /api/tasks/:id/status
- DELETE /api/tasks/:id

### Comments and Activities
- POST /api/tasks/:id/comments
- GET /api/tasks/:id/comments
- GET /api/projects/:id/activities

## UI/UX Design

The interface will focus on simplicity, readability and ease of navigation.

The initial design will include the following views:

1. **Authentication View:** Login and registration screens.
2. **Main Dashboard:** Workspace overview, project summaries and task statistics.
3. **Kanban Board:** Task columns with priority, assignee and deadline information.
4. **Task Details:** Task description, status, comments and assignment information.

The application will be designed for desktop and mobile screens.

**Figma Design:** To be added.

## Non-Functional Requirements

- Responsive layout across desktop, tablet and mobile.
- Secure authentication and password handling.
- Role-based access control.
- Input validation on both client and server.
- Organized and maintainable code structure.
- Proper error handling for API requests.
- Efficient database queries and data management.

## Project Scope

The first version will focus on authentication, workspace management, project management, task management and Kanban functionality.

Advanced features such as real-time notifications and analytics will be considered after the main application workflows are completed.

Payment integration, video calling and external project management integrations are outside the initial project scope.

## Development Roadmap

| Sprint | Planned Work |
|---|---|
| Sprint 13 | Product planning, UI/UX design and system architecture |
| Sprint 14 | Build the MVP and core application structure |
| Sprint 15 | Complete CRUD operations and feature integration |
| Sprint 16 | Advanced features, real-time updates and UI improvements |
| Sprint 17 | Testing, deployment and final release |

## Architecture Diagram

The database Entity Relationship Diagram (ERD) will be added here after completion.

**ERD:** To be added.

## Future Improvements

- Email notifications.
- More detailed project analytics.
- File attachments for tasks.
- Additional workspace permissions.
- Calendar-based task view.

## Author

**Arashi Yadav**

Fullstack Development Intern  
Prodesk – Capstone Project

## Repository

[TaskMatrix – GitHub](https://github.com/itsarashi-code/prodesk-capstone-TaskMatrix)
