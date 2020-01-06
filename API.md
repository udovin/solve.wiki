## Authorization

Almost all API handlers require authorization.

### Guest

Guest authorization used for handlers where no any authorization is required.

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

### Register a new user
```http
POST /api/v0/register
```
Auth: `Guest`.

#### Form fields:

* `Login` (`string`)
* `Password` (`string`)
* `Email` (`string`)
* `FirstName` (`string?`)
* `LastName` (`string?`)
* `MiddleName` (`string?`)

### Login user
```http
POST /api/v0/login
```
Auth: `Password`.

### Logout from current session
```http
DELETE /api/v0/sessions/<SessionID>
```

Auth: `Session`.