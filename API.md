## Authorization

Almost all API handlers require authorization.

### Guest

Guest authorization used for handlers where no any authorization is required.

### Password

Password authorization is used only when we need to obtain new Session. In this case request body should have following JSON content:

```json
{
  "login": "<user_login>",
  "password": "<user_password>"
}
```

### Session

If API handler allows this method of authorization then you should pass `Session` cookie with following content:

```text
<session_id>_<session_secret>
```

## Users

### Register a new user
```http
POST /api/v0/register
```
Auth: `Guest`.

#### Form fields:

* `login` (`string`)
* `password` (`string`)
* `email` (`string`)
* `first_name` (`string?`)
* `last_name` (`string?`)
* `middle_name` (`string?`)

### Login user
```http
POST /api/v0/login
```
Auth: `Password`.

### Logout from current session
```http
DELETE /api/v0/sessions/<session_id>
```

Auth: `Session`.