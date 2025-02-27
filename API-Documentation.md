Register User
POST /api/auth/register/
{
  "username": "john_doe",
  "email": "john@example.com",
  "password": "securepassword123"
}

***

Login User
POST /api/auth/login/
{
  "token": "your_jwt_token",
  "user": {
    "id": 1,
    "username": "john_doe"
  }
}

***

Create Task
POST /api/tasks/
{
  "title": "Fix Login Bug",
  "description": "Resolve login token expiry issue",
  "priority": "High",
  "status": "Pending",
  "due_date": "2025-03-01",
  "project": 2
}

***

Get All Tasks
GET /api/tasks/

