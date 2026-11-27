API Reference: Create a New Task

1. Endpoint Information

Item| Description
API Name| Task Management API
HTTP Method| POST
Endpoint| "/api/v1/projects/{project_id}/tasks"
Authentication| Required
Content-Type| application/json

2. Description

This endpoint allows an authenticated user to create a new task in an existing project management application.

The user provides a task title, optional description, assignee ID, due date, and priority level.

When the task is successfully created, the API returns the task details and a unique task ID.

3. Request Parameters

A. Path Parameters

Parameter| Data Type| Requirement| Description
project_id| Integer| Required| Identifies the project where the task will be created.

B. Query Parameters

No query parameters are required for this endpoint.

C. Request Body Parameters

Parameter| Data Type| Requirement| Description
title| String| Required| The name or title of the task.
description| String| Optional| Provides additional information about the task.
assignee_id| Integer| Required| Identifies the user assigned to the task.
due_date| String (Date)| Required| Specifies the task deadline in YYYY-MM-DD format.
priority| String| Required| Specifies the priority level: low, medium, or high.

4. Required Request Headers

Header| Requirement| Description
Authorization| Required| Contains the user's access token.
Content-Type| Required| Specifies that the request body is JSON.
Accept| Optional| Indicates that the client expects a JSON response.

Example Headers

Authorization: Bearer YOUR_ACCESS_TOKEN
Content-Type: application/json
Accept: application/json

5. Example Request Body

{
  "title": "Complete database assignment",
  "description": "Design and implement the project database.",
  "assignee_id": 102,
  "due_date": "2026-12-15",
  "priority": "high"
}

6. HTTP Response Codes

Status Code| Meaning| Description
201| Created| The task has been created successfully.
400| Bad Request| The request contains invalid data or an incorrectly formatted date.
401| Unauthorized| The user has not provided valid authentication credentials.
403| Forbidden| The user does not have permission to create tasks in the project.
404| Not Found| The specified project or assignee does not exist.
409| Conflict| The request conflicts with an existing resource or project restriction.
422| Unprocessable Entity| The request contains invalid field values, such as an unsupported priority.
500| Internal Server Error| An unexpected server error occurs.

7. Example Successful Response

HTTP Status: 201 Created

{
  "success": true,
  "message": "Task created successfully",
  "data": {
    "id": 501,
    "project_id": 25,
    "title": "Complete database assignment",
    "description": "Design and implement the project database.",
    "assignee_id": 102,
    "due_date": "2026-12-15",
    "priority": "high",
    "status": "pending",
    "created_at": "2026-11-27T10:30:00Z"
  }
}

8. Important Notes

1. The user must be authenticated before creating a task.
2. The project must exist before a task can be added.
3. The task title cannot be empty.
4. The priority must be low, medium, or high.
5. The due date must follow the YYYY-MM-DD format.
6. The API generates the task ID automatically.

9. Conclusion

The Create a New Task endpoint allows authenticated users to add tasks to projects. It accepts task information, validates the request, and returns the newly created task details when successful.