# Authenticate
- Request: `POST` `http://localhost:8080/api/v1/authenticate`
- Access: ***ALL***
- Headers: `none`
- Path params: `none`
- Query params: `none`
- Request body:
  - body is required
  - template:
    ```
    { 
        "username": "admin@example.com",
        "password": "adminpass"
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, member has been successfully authenticated, token is returned as JSON*
  - **400 Bad Request** - *a required body is missing*
  - **403 Forbidden** - *bad credentials*

# Refresh token
- Request: `POST` `http://localhost:8080/api/v1/refresh-token`
- Access: ***USER***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {refresh_token}` (required)
- Path params: `none`
- Query params: `none`
- Request body: `none`
- Server responses:
  - **200 OK** - *request was successful, member has been successfully authenticated, token is returned as JSON*

# Logout
- Request: `POST` `http://localhost:8080/api/v1/authenticate/logout`
- Access: ***USER***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params: `none`
- Request body: `none`
- Server responses:
  - **200 OK** - *request was successful, member has been successfully authenticated, token is returned as JSON*