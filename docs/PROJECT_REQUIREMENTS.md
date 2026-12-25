# DeployX - Project Requirements Document

## 1. Project Overview
DeployX is a web-based DevOps Deployment and Monitoring Platform.
It helps developers manage projects, configure deployments, execute deployment workflows, and monitor application health from a centralized dashboard.

The initial version uses a simulated deployment engine. Real Docker-based deployment will be introduced in a later development phase.

## 2. Problem Statement
Developers often use separate tools to manage projects, deployments, deployment history, and application monitoring.

DeployX aims to provide a centralized platform to manage these activities through one interface.

## 3. Project Objectives
- Provide secure user authentication.
- Allow users to create and manage projects.
- Store project deployment configurations.
- Trigger and track deployments.
- Maintain deployment history.
- Display deployment logs and statuses.
- Provide basic application health monitoring.
- Introduce real Docker deployment in a future phase.

## 4. Target Users
- Software developers.
- DevOps engineers.
- Development teams.
- Students learning CI/CD and deployment workflows.

## 5. Functional Requirements

### FR-01: Authentication
- Users can register.
- Users can log in and log out.
- Passwords must be securely hashed.
- Protected resources must require authentication.

### FR-02: Project Management
- Users can create projects.
- Users can view their projects.
- Users can update project details.
- Users can delete their projects.
- Users can access only their authorized projects.

### FR-03: Deployment Configuration
- Users can configure deployment settings.
- Each deployment must be associated with a project.
- Configuration must support the initial simulation engine.
- Future versions may support Docker-specific settings.

### FR-04: Deployment Management
- Users can trigger a deployment.
- Each deployment receives a unique identifier.
- The system records deployment start and completion times.
- Deployment status must be tracked.
- Users can view deployment history.

### FR-05: Deployment Logs
- Each deployment can have multiple log entries.
- Logs include timestamps and severity levels.
- Users can view logs for a particular deployment.

### FR-06: Monitoring
- Display deployment health information.
- Display basic application status.
- Show deployment success and failure information.
- Future versions can integrate CPU, memory, and container metrics.

## 6. Non-Functional Requirements

### Security
- Hash passwords using a secure password-hashing algorithm.
- Validate incoming API requests.
- Protect private routes.
- Enforce ownership checks.
- Never expose secrets or credentials in logs.

### Performance
- Use pagination for deployment history.
- Avoid unnecessary database queries.
- Keep API responses predictable.

### Maintainability
- Use modular backend architecture.
- Separate business logic from HTTP controllers.
- Use TypeScript.
- Maintain clear documentation.

### Reliability
- Handle application errors centrally.
- Maintain deployment execution records.
- Do not mark failed deployments as successful.

## 7. Technology Stack

Frontend:
- React
- TypeScript
- Vite
- React Router
- Axios

Backend:
- Node.js
- Express.js
- TypeScript

Database:
- PostgreSQL
- Prisma ORM

Development:
- Git
- GitHub
- VS Code
- Postman

Future deployment integration:
- Docker
- Docker Compose
- CI/CD integration

## 8. Project Scope

### Initial Version (MVP)
- Authentication
- Project management
- Deployment configuration
- Simulated deployments
- Deployment history
- Deployment logs
- Basic monitoring dashboard

### Future Enhancements
- Real Docker deployments
- GitHub repository integration
- CI/CD pipeline automation
- Container monitoring
- Notifications
- Team collaboration
- Role-based access control

## 9. MVP Acceptance Criteria
The MVP is considered functional when:
1. A user can register and log in.
2. A user can create and manage projects.
3. A user can trigger a simulated deployment.
4. Deployment status is saved in PostgreSQL.
5. Deployment logs can be viewed.
6. Deployment history is available.
7. Users cannot access other users' private projects.
