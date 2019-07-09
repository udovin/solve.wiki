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
POST /api/v0/users
```
Authorizers: `session`

### Get User
```http
GET /api/v0/users/<UserID>
```

### Update User
```http
PATCH /api/v0/users/<UserID>
```

## Sessions

### Create Session
```http
POST /api/v0/sessions
```

### Get Session
```http
GET /api/v0/sessions/<SessionID>
```

### Update Session
```http
PATCH /api/v0/sessions/<SessionID>
```

### Delete Session
```http
DELETE /api/v0/sessions/<SessionID>
```

## Problems

### Create Problem
```http
POST /api/v0/problems
```

### Get Problem
```http
GET /api/v0/problems/<ProblemID>
```

### Update Problem
```http
PATCH /api/v0/problems/<ProblemID>
```

### Delete Problem
```http
DELETE /api/v0/problems/<ProblemID>
```