# DeployX - API Contract

## 1. API Overview
Backend API base path:

/api/v1

Protocol: HTTP
Format: JSON
Authentication: Bearer token

All protected endpoints require a valid authentication token.

## 2. Standard Response Format

Success:
{
  "success": true,
  "message": "Operation completed",
  "data": {}
}

Error:
{
  "success": false,
  "message": "An error occurred",
  "errors": []
}

## 3. Authentication APIs

### POST /api/v1/auth/register
Purpose: Register a user.

Request:
{
  "name": "John",
  "email": "john@example.com",
  "password": "StrongPassword123"
}

Response: 201 Created

### POST /api/v1/auth/login
Purpose: Authenticate a user.

Request:
{
  "email": "john@example.com",
  "password": "StrongPassword123"
}

Response: 200 OK

Returns authentication information and the access token.

### GET /api/v1/auth/me
Purpose: Retrieve the authenticated user's profile.

Authentication: Required.

## 4. Project APIs

All project endpoints require authentication.

### POST /api/v1/projects
Purpose: Create a project.

Request:
{
  "name": "My Application",
  "description": "Sample project",
  "repositoryUrl": "https://github.com/example/app"
}

Response: 201 Created

### GET /api/v1/projects
Purpose: List projects owned by the authenticated user.

Response: 200 OK

### GET /api/v1/projects/:projectId
Purpose: Retrieve project details.

Response: 200 OK

### PATCH /api/v1/projects/:projectId
Purpose: Update project details.

Response: 200 OK

### DELETE /api/v1/projects/:projectId
Purpose: Delete a project.

Response: 204 No Content

## 5. Deployment APIs

### POST /api/v1/projects/:projectId/deployments
Purpose: Trigger a deployment.

Request:
{
  "environment": "development",
  "triggerType": "MANUAL"
}

Response: 202 Accepted

Returns the newly created deployment with PENDING status.

### GET /api/v1/projects/:projectId/deployments
Purpose: Retrieve deployment history.

Supports:
- page
- limit
- status

Response: 200 OK

### GET /api/v1/deployments/:deploymentId
Purpose: Retrieve deployment details.

Response: 200 OK

## 6. Deployment Log APIs

### GET /api/v1/deployments/:deploymentId/logs
Purpose: Retrieve deployment logs.

Supports:
- page
- limit
- level

Response: 200 OK

## 7. Monitoring APIs

### GET /api/v1/monitoring/overview
Purpose: Retrieve dashboard statistics for the authenticated user.

Example information:
- Total projects.
- Total deployments.
- Successful deployments.
- Failed deployments.
- Recent deployment activity.

### GET /api/v1/health
Purpose: Check backend health.

Response: 200 OK

## 8. HTTP Status Codes

| Code | Meaning |
|---|---|
| 200 | Successful request |
| 201 | Resource created |
| 202 | Request accepted for processing |
| 204 | Successful request without response body |
| 400 | Invalid request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Resource not found |
| 409 | Conflict |
| 422 | Validation error |
| 500 | Internal server error |

## 9. API Security Rules
- Validate request bodies and parameters.
- Authenticate protected requests.
- Verify project ownership.
- Never expose password hashes.
- Do not expose internal stack traces.
- Apply rate limits to authentication endpoints.
- Validate repository URLs before future integrations.

## 10. API Design Decisions
- RESTful resource naming.
- Versioned API routes.
- Consistent JSON responses.
- Pagination for collection endpoints.
- Standard HTTP status codes.
- Deployment creation returns immediately while execution continues asynchronously.

Note: These contracts define the intended API. Actual request and response schemas will be implemented and tested during backend development.
