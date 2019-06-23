## Authorization

Almost all API handlers require authorization.

### Password

Password authorization is used only when we need to obtain new Session. In this case request body should have following JSON content:

```json
{
  "Login": "<UserLogin>",
  "Password": "<UserPassword>"
}
```

### Session

If API handler allows this method of authorization then you should pass `Session` cookie with following content:

```text
<SessionID>_<SessionSecret>
```

## Users

### Create User
```http
POST /api/v0/user
```

### Get User
```http
GET /api/v0/user/<UserID>
```

### Update User
```http
PATCH /api/v0/user/<UserID>
```

## Sessions

### Create Session
```http
POST /api/v0/session
```

### Get Session
```http
GET /api/v0/session/<SessionID>
```

### Update Session
```http
PATCH /api/v0/session/<SessionID>
```

### Delete Session
```http
DELETE /api/v0/session/<SessionID>
```

## Problems

### Create Problem
```http
POST /api/v0/problem
```

### Get Problem
```http
GET /api/v0/problem/<ProblemID>
```

### Update Problem
```http
PATCH /api/v0/problem/<ProblemID>
```

### Delete Problem
```http
DELETE /api/v0/problem/<ProblemID>
```