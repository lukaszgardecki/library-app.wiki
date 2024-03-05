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
