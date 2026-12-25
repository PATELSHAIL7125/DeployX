# DeployX - Database Design

## 1. Database
PostgreSQL is the primary relational database.
Prisma ORM is used for database access and schema management.

## 2. Entity Relationships

User (1) -------- (Many) Project

Project (1) ----- (Many) Deployment

Deployment (1) -- (Many) DeploymentLog

## 3. Tables

### Users
Stores user account information.

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | String | User name |
| email | String | Unique email |
| passwordHash | String | Hashed password |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update |

### Projects
Stores user-owned projects.

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| name | String | Project name |
| description | String? | Optional description |
| repositoryUrl | String? | Optional repository URL |
| ownerId | UUID | User foreign key |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update |

### Deployments
Stores deployment execution information.

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| projectId | UUID | Project foreign key |
| status | Enum | Deployment status |
| environment | String | Target environment |
| triggerType | String | Manual or automated |
| startedAt | DateTime? | Execution start |
| completedAt | DateTime? | Execution completion |
| createdAt | DateTime | Creation timestamp |
| updatedAt | DateTime | Last update |

### DeploymentLogs
Stores deployment log entries.

| Field | Type | Description |
|---|---|---|
| id | UUID | Primary key |
| deploymentId | UUID | Deployment foreign key |
| level | Enum | INFO, WARN, ERROR |
| message | String | Log message |
| createdAt | DateTime | Log timestamp |

## 4. Relationships
- One user can own multiple projects.
- Each project belongs to one user.
- One project can have multiple deployments.
- Each deployment belongs to one project.
- One deployment can contain multiple logs.
- Each log belongs to one deployment.

## 5. Important Constraints
- User email must be unique.
- Project owner must reference an existing user.
- Deployment project must reference an existing project.
- Deployment log must reference an existing deployment.
- Deleting a project should delete its associated deployments and logs.
- Passwords must never be stored as plain text.

## 6. Indexing Strategy
Recommended indexes:
- Users.email: unique index.
- Projects.ownerId: index.
- Deployments.projectId: index.
- Deployments.createdAt: index.
- DeploymentLogs.deploymentId: index.
- DeploymentLogs.createdAt: index.

## 7. Database Design Decisions
- UUID identifiers are used to avoid sequential public IDs.
- Timestamps use timezone-aware database timestamps.
- Status values use enums.
- Foreign keys maintain referential integrity.
- Deployment logs are stored separately to support multiple entries per deployment.

## 8. Future Database Enhancements
- Team and organization tables.
- Deployment environment configuration.
- Audit logs.
- Notification preferences.
- Metrics and monitoring history.
