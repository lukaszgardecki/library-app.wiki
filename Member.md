# Register
- Request: `POST` `http://localhost:8080/api/v1/register`
- Access: ***ALL***
- Headers: `none`
- Path params: `none`
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (email and password are required)
  - template:
    ```
    { 
        "firstName": "John",
        "lastName": "Smith",
        "email": "member@example.com",
        "password": "easypass",
        "streetAddress": "Konopacka 3",
        "zipCode": "00-000",
        "city": "Warsaw",
        "state": "Mazowieckie",
        "country": "Poland",
        "phone": "123456789"
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, member has been successfully created, token is returned as JSON*
  - **400 Bad Request** - *a required body is missing*
  - **403 Forbidden** - *a member with this email address already exists*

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

# Get all
- Request: `GET` `http://localhost:8080/api/v1/members?{page}&{size}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params: 
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve all members' data or is not authenticated*

# Get
- Request: `GET` `http://localhost:8080/api/v1/members/{memberId}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: 
  - `{memberId}` - id of member to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to retrieve their data only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve another member's data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found.*

# Edit
- Request: `PATCH` `http://localhost:8080/api/v1/members/{memberId}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{memberId}` - id of member to update
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (minimum 1 field)
  - template (all fields):
    ```
    { 
        "firstName": "John",
        "lastName": "Smith",
        "email": "member@example.com",
        "password": "easypass",
        "streetAddress": "Konopacka 3",
        "zipCode": "00-000",
        "city": "Warsaw",
        "state": "Mazowieckie",
        "country": "Poland",
        "phone": "123456789"
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to update their data only*
  - **400 Bad Request** - *a required body is missing or a path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to change another member's data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Delete
- Request: `DELETE` `http://localhost:8080/api/v1/members/{memberId}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{memberId}` - id of member to delete
- Query params: `none`
- Server responses:
  - **204 No Content** - *request was successful, the resource is successfully deleted. Member is allowed to delete their account only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to delete another member's account or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*
  - **409 Conflict** - *a resource could not be deleted, member has not returned all books or has outstanding fees*