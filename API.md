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
Auth: `Session`.

### Get User
```http
GET /api/v0/users/<UserID>
```

Auth: `Session`.

### Update User
```http
PATCH /api/v0/users/<UserID>
```

Auth: `Session`.

## Sessions

### Create Session
```http
POST /api/v0/sessions
```

Auth: `Password`.

### Get Session
```http
GET /api/v0/sessions/<SessionID>
```

Auth: `Session`.

### Update Session
```http
PATCH /api/v0/sessions/<SessionID>
```

Auth: `Session`.

### Delete Session
```http
DELETE /api/v0/sessions/<SessionID>
```

Auth: `Session`.

## Problems

### Create Problem
```http
POST /api/v0/problems
```

Auth: `Session`.

### Get Problem
```http
GET /api/v0/problems/<ProblemID>
```

Auth: `Session`.

### Update Problem
```http
PATCH /api/v0/problems/<ProblemID>
```

Auth: `Session`.

### Delete Problem
```http
DELETE /api/v0/problems/<ProblemID>
```

Auth: `Session`.