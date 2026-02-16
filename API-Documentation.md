Base URL:
http://localhost:8080

---

## Authentication

### POST /api/register
Creates a new user.

Request:
{
  "username": "string",
  "email": "string",
  "password": "string",
  "role": "student | ta"
}

Response:
{
  "token": "JWT",
  "user": { ... }
}
