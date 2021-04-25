## Obtain Google id_token

Official Docs: https://developers.google.com/identity/protocols/oauth2/openid-connect

### Step 1

Visit following url from browser to prompt login with Google:

```
https://accounts.google.com/o/oauth2/v2/auth?
 response_type=code&
 client_id=<google_client_id>&
 scope=openid%20email%20profile&
 redirect_uri=<redirect_uri>&
 state=420
```

Note:

- replace `<google_client_id>` with your `client_id`
- replace `redirect_uri` with your `redirect_uri`
- state is used to store data that will be returned to `redirect_uri`.
- use `openid`, `email` and `profile` as scope.

Example:

- `google_client_id`: `424911365001.apps.googleusercontent.com`
- `redirect_uri`: `http%3A%2F%2Flocalhost%3A8000%2Fapi%2Fmethod%2Ffrappe.www.login.login_via_google`

After successful Google login browser will redirect user to `redirect_uri`. e.g. `http://localhost:8000/api/method/frappe.www.login.login_via_google?code=4/P7q7W91a-oMsCeLvIaQm6bTrgtp7&state=420`

Note down the `code`, it is required in next step.

### Step 2

Make following `POST` request with tool of your choice:

```
POST /token HTTP/1.1
Schema: https
Host: oauth2.googleapis.com
Content-Type: application/x-www-form-urlencoded

code=4/P7q7W91a-oMsCeLvIaQm6bTrgtp7&
client_id=your-client-id&
client_secret=your-client-secret&
redirect_uri=http://localhost:8000/api/method/frappe.www.login.login_via_google&
grant_type=authorization_code
```

Note: Substitute your credentials and variables

Success response will be,

```json
{
    "access_token": "ya29.abc-xyz",
    "expires_in": 3599,
    "scope": "https://www.googleapis.com/auth/userinfo.profile https://www.googleapis.com/auth/userinfo.email openid",
    "token_type": "Bearer",
    "id_token": "eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2FjY291bnRzLmdvb2dsZS5jb20iLCJhenAiOiIxMjM0OTg3ODE5MjAwLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwiYXVkIjoiMTIzNDk4NzgxOTIwMC5hcHBzLmdvb2dsZXVzZXJjb250ZW50LmNvbSIsInN1YiI6IjEwNzY5MTUwMzUwMDA2MTUwNzE1MTEzMDgyMzY3IiwiYXRfaGFzaCI6IkhLNkVfUDZEaDhZOTNtUk50c0RCMVEiLCJoZCI6ImV4YW1wbGUuY29tIiwibmFtZSI6IkouIFNtaXRoIiwiZW1haWwiOiJqc21pdGhAZXhhbXBsZS5jb20iLCJlbWFpbF92ZXJpZmllZCI6InRydWUiLCJpYXQiOjEzNTM2MDEwMjYsImV4cCI6MTM1MzYwNDkyNiwibm9uY2UiOiIwMzk0ODUyLTMxOTA0ODUtMjQ5MDM1OCJ9.BYXeK-r0fQMmaEwvwgK8k_EuyLa5mHqoPwjGyovaOHc"
}
```

## Example configuration

```json
{
 ...
 "castlecraft_allowed_aud": ["424911365001.apps.googleusercontent.com"],
 "castlecraft_auth_introspect_bearer": 1,
 "castlecraft_auth_jwt": 1,
 "castlecraft_client_id": "424911365001.apps.googleusercontent.com",
 "castlecraft_client_secret": "client_secret",
 "castlecraft_create_user_on_auth": 1,
 "castlecraft_introspect_token_key": "access_token",
 "castlecraft_introspect_url": "https://www.googleapis.com/oauth2/v1/tokeninfo",
 "castlecraft_jwks_url": "https://www.googleapis.com/oauth2/v3/certs",
 "castlecraft_userinfo_url": "https://openidconnect.googleapis.com/v1/userinfo"
}
```

Warning: Use ONLY one of the available auth methods, `castlecraft_auth_introspect_bearer` or `castlecraft_auth_jwt`.

## Example request:

Use the `id_token` or `access_token` to make requests to custom apps.

```
GET /api/method/frappe.integrations.oauth2.openid_profile HTTP/1.1
Schema: https
Host: localhost
Port: 8000
Content-Type: application/x-www-form-urlencoded
Header: Authorization Bearer eyJ0eXAiOiJqd3QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczovL2FjY291bnRzLmdvb2dsZS5jb20iLCJhenAiOiIxMjM0OTg3ODE5MjAwLmFwcHMuZ29vZ2xldXNlcmNvbnRlbnQuY29tIiwiYXVkIjoiMTIzNDk4NzgxOTIwMC5hcHBzLmdvb2dsZXVzZXJjb250ZW50LmNvbSIsInN1YiI6IjEwNzY5MTUwMzUwMDA2MTUwNzE1MTEzMDgyMzY3IiwiYXRfaGFzaCI6IkhLNkVfUDZEaDhZOTNtUk50c0RCMVEiLCJoZCI6ImV4YW1wbGUuY29tIiwibmFtZSI6IkouIFNtaXRoIiwiZW1haWwiOiJqc21pdGhAZXhhbXBsZS5jb20iLCJlbWFpbF92ZXJpZmllZCI6InRydWUiLCJpYXQiOjEzNTM2MDEwMjYsImV4cCI6MTM1MzYwNDkyNiwibm9uY2UiOiIwMzk0ODUyLTMxOTA0ODUtMjQ5MDM1OCJ9.BYXeK-r0fQMmaEwvwgK8k_EuyLa5mHqoPwjGyovaOHc
```

This will create a new user if no user if found in frappe app / site.

Example Response:

```json
{
    "sub": "323a19bc90f44df6779fd44fd7cf83b28692c8e",
    "name": "J. Smith",
    "given_name": "J. Smith",
    "family_name": null,
    "email": "jsmith@example.com",
    "picture": null
}
```
