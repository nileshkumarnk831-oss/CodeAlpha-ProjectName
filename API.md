# Project Management Tool - API Documentation

## Base URL
```
http://localhost:5000/api
```

## Authentication
All protected endpoints require JWT token in header:
```
Authorization: Bearer <token>
```

---

## Authentication Endpoints

### 1. Register User
**POST** `/auth/register`

```json
{
  "name": "John Doe",
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "User registered successfully",
  "user": { "id": "...", "name": "...", "email": "..." },
  "token": "jwt_token"
}
```

### 2. Login
**POST** `/auth/login`

```json
{
  "email": "john@example.com",
  "password": "password123"
}
```

**Response:**
```json
{
  "message": "Login successful",
  "user": { "id": "...", "name": "...", "email": "...", "role": "..." },
  "token": "jwt_token"
}
```

### 3. Logout
**POST** `/auth/logout` (Protected)

**Response:**
```json
{
  "message": "Logged out successfully"
}
```

---

## Projects Endpoints

### 1. Get All Projects
**GET** `/projects` (Protected)

**Query Parameters:**
- `search`: Search by title
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 10)

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "...",
      "title": "Project Name",
      "description": "...",
      "owner": { "_id": "...", "name": "...", "email": "..." },
      "members": [...],
      "status": "active",
      "createdAt": "..."
    }
  ],
  "pagination": { "page": 1, "limit": 10, "total": 50 }
}
```

### 2. Create Project
**POST** `/projects` (Protected)

```json
{
  "title": "New Project",
  "description": "Project description",
  "status": "active"
}
```

### 3. Get Project by ID
**GET** `/projects/:id` (Protected)

### 4. Update Project
**PUT** `/projects/:id` (Protected)

```json
{
  "title": "Updated Title",
  "description": "Updated description",
  "status": "active"
}
```

### 5. Delete Project
**DELETE** `/projects/:id` (Protected)

### 6. Add Member to Project
**POST** `/projects/:id/members` (Protected)

```json
{
  "userId": "user_id",
  "role": "member"
}
```

### 7. Remove Member from Project
**DELETE** `/projects/:id/members/:userId` (Protected)

---

## Tasks Endpoints

### 1. Get All Tasks
**GET** `/tasks` (Protected)

**Query Parameters:**
- `projectId`: Filter by project
- `status`: Filter by status
- `priority`: Filter by priority
- `assignedTo`: Filter by assigned user

**Response:**
```json
{
  "success": true,
  "data": [
    {
      "_id": "...",
      "title": "Task Title",
      "description": "...",
      "projectId": "...",
      "assignedTo": { "_id": "...", "name": "..." },
      "priority": "high",
      "status": "todo",
      "dueDate": "...",
      "labels": [...],
      "checklist": [],
      "createdAt": "..."
    }
  ]
}
```

### 2. Create Task
**POST** `/tasks` (Protected)

```json
{
  "title": "New Task",
  "description": "Task description",
  "projectId": "project_id",
  "assignedTo": "user_id",
  "priority": "high",
  "dueDate": "2024-12-31",
  "labels": ["bug", "urgent"]
}
```

### 3. Update Task
**PUT** `/tasks/:id` (Protected)

```json
{
  "title": "Updated Title",
  "status": "in_progress",
  "priority": "medium"
}
```

### 4. Delete Task
**DELETE** `/tasks/:id` (Protected)

### 5. Update Task Status
**PATCH** `/tasks/:id/status` (Protected)

```json
{
  "status": "completed"
}
```

### 6. Add Checklist Item
**POST** `/tasks/:id/checklist` (Protected)

```json
{
  "text": "Checklist item"
}
```

### 7. Update Checklist Item
**PATCH** `/tasks/:id/checklist/:itemId` (Protected)

```json
{
  "completed": true
}
```

---

## Comments Endpoints

### 1. Get Task Comments
**GET** `/comments?taskId=:taskId` (Protected)

### 2. Add Comment
**POST** `/comments` (Protected)

```json
{
  "taskId": "task_id",
  "message": "Comment text",
  "mentions": ["user_id_1", "user_id_2"]
}
```

### 3. Update Comment
**PUT** `/comments/:id` (Protected)

```json
{
  "message": "Updated comment"
}
```

### 4. Delete Comment
**DELETE** `/comments/:id` (Protected)

---

## Users Endpoints

### 1. Get Current User
**GET** `/users/profile` (Protected)

### 2. Get User by ID
**GET** `/users/:id` (Protected)

### 3. Update Profile
**PUT** `/users/profile` (Protected)

```json
{
  "name": "Updated Name",
  "avatar": "avatar_url"
}
```

### 4. Change Password
**POST** `/users/change-password` (Protected)

```json
{
  "currentPassword": "current_password",
  "newPassword": "new_password"
}
```

### 5. Get Team Members
**GET** `/users/project/:projectId/members` (Protected)

---

## Notifications Endpoints

### 1. Get Notifications
**GET** `/notifications` (Protected)

**Query Parameters:**
- `unread`: true/false
- `limit`: Number of notifications

### 2. Mark as Read
**PATCH** `/notifications/:id` (Protected)

### 3. Mark All as Read
**PATCH** `/notifications/mark-all-read` (Protected)

### 4. Delete Notification
**DELETE** `/notifications/:id` (Protected)

---

## Dashboard Endpoints

### 1. Get Dashboard Stats
**GET** `/dashboard/stats` (Protected)

**Response:**
```json
{
  "totalProjects": 10,
  "totalTasks": 50,
  "completedTasks": 25,
  "upcomingDeadlines": 5,
  "assignedToMe": 8
}
```

### 2. Get Recent Activity
**GET** `/dashboard/activity` (Protected)

---

## Error Responses

### 400 Bad Request
```json
{
  "success": false,
  "error": "Validation error message",
  "details": [...]
}
```

### 401 Unauthorized
```json
{
  "success": false,
  "error": "Authentication required"
}
```

### 403 Forbidden
```json
{
  "success": false,
  "error": "Access denied"
}
```

### 404 Not Found
```json
{
  "success": false,
  "error": "Resource not found"
}
```

### 500 Internal Server Error
```json
{
  "success": false,
  "error": "Internal server error"
}
```

---

## Socket.IO Events

### Connection Events
- `connect`: User connects
- `disconnect`: User disconnects

### Task Events
- `task:created`: New task created
- `task:updated`: Task updated
- `task:deleted`: Task deleted
- `task:moved`: Task moved between columns

### Comment Events
- `comment:added`: New comment added
- `comment:updated`: Comment updated
- `comment:deleted`: Comment deleted

### Notification Events
- `notification:received`: New notification
- `notification:read`: Notification marked as read

### User Events
- `user:online`: User comes online
- `user:offline`: User goes offline
- `user:typing`: User is typing
