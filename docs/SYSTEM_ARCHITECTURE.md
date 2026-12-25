# DeployX - System Architecture

## 1. Architecture Style
DeployX follows a Modular Monolith architecture.

The frontend and backend are separate applications.
The backend is one deployable application organized into independent modules.

This approach keeps initial development simple while allowing future expansion.

## 2. High-Level Architecture

User
  |
  v
React Frontend
  |
  | HTTP / REST API
  v
Express Backend
  |
  +---- Authentication Module
  |
  +---- Project Module
  |
  +---- Deployment Module
  |
  +---- Log Module
  |
  +---- Monitoring Module
  |
  v
Prisma ORM
  |
  v
PostgreSQL Database

Deployment execution:
Deployment Module
  |
  v
Deployment Service
  |
  v
Simulation Engine (MVP)
  |
  v
Deployment Status + Logs
  |
  v
PostgreSQL

Future:
Deployment Service
  |
  v
Docker Adapter
  |
  v
Docker Engine / Containers

## 3. Frontend Architecture
The React frontend is responsible for:
- User interface.
- Authentication screens.
- Dashboard.
- Project management.
- Deployment configuration.
- Deployment history.
- Logs and monitoring views.

Frontend communicates with the backend through REST APIs.

## 4. Backend Modules

### Authentication Module
Responsible for:
- Registration.
- Login.
- Logout.
- Authentication middleware.
- Password hashing.

### Project Module
Responsible for:
- Creating projects.
- Retrieving projects.
- Updating projects.
- Deleting projects.
- Project ownership validation.

### Deployment Module
Responsible for:
- Creating deployment records.
- Triggering deployment execution.
- Updating deployment status.
- Retrieving deployment history.

### Log Module
Responsible for:
- Recording deployment logs.
- Retrieving logs.
- Filtering logs by deployment.

### Monitoring Module
Responsible for:
- Providing health information.
- Providing deployment statistics.
- Showing recent deployment activity.

## 5. Deployment Lifecycle

1. User requests a deployment.
2. Backend validates authentication.
3. Backend verifies project ownership.
4. Backend creates a deployment record with PENDING status.
5. Deployment service starts execution.
6. Simulation engine processes the deployment.
7. Logs are generated.
8. Deployment status becomes SUCCESS or FAILED.
9. Results are stored in PostgreSQL.
10. Frontend retrieves the updated deployment information.

## 6. Deployment Statuses
- PENDING: Deployment has been requested.
- RUNNING: Deployment is being executed.
- SUCCESS: Deployment completed successfully.
- FAILED: Deployment execution failed.
- CANCELLED: Deployment was cancelled.

## 7. Error Handling
- Centralized Express error middleware.
- Consistent API error responses.
- Database errors handled safely.
- Deployment failures recorded in logs.
- Sensitive information excluded from error responses.

## 8. Security Architecture
- Password hashing.
- Authenticated API requests.
- Project ownership verification.
- Input validation.
- Environment variables for secrets.
- Restricted CORS configuration.
- No credentials committed to Git.

## 9. Scalability Strategy
The modular structure allows future extraction of deployment execution into a background worker or separate service.

The Docker adapter will replace the simulation adapter without changing the frontend API contract.

## 10. Architecture Decision
The MVP will use synchronous API request creation followed by asynchronous deployment execution within the backend process.

Production-grade execution will later move to a persistent job queue and worker so deployments can survive backend restarts.
