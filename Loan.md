# Get all
- Request: `GET` `http://localhost:8080/api/v1/lendings?{memberId}&{page}&{size}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{memberId}` - *id of member to fetch loans (optional), e.g. memberId=123*
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to retrieve their data only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve another members' data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found. Member is not allowed to retrieve another members' data*

# Get
- Request: `GET` `http://localhost:8080/api/v1/lendings/{lendingId}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{lendingId}` - id of loan to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to retrieve their data only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve another users' data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Borrow a book
- Request: `POST` `http://localhost:8080/api/v1/lendings`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params: `none`
- Request body:
  - body is required
  - template:
    ```
    { 
        "memberId": 12,
        "bookBarcode": "540200000007"
    }
    ```
- Server responses:
  - **201 Created** - *request was successful, the resource is successfully created and return the newly created resource as JSON*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to create loans or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID or a barcode for a resource could not be found*
  - **409 Conflict** - *Occurs in one of the following situations:*
    - *member has outstanding fines*
    - *member has borrowed the maximum number of books*

# Extend a loan
- Request: `POST` `http://localhost:8080/api/v1/lendings/renew?{bookBarcode}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{bookBarcode}` - *a barcode of book (required), e.g. bookBarcode=54020000005*
- Server responses:
  - **200 OK** - *request was successful, the resource is successfully extended and returned as JSON*
  - **400 Bad Request** - *a required param is missing*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to extend loans or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., a barcode for a resource could not be found*
  - **409 Conflict** - *Occurs in one of the following situations:*
    - *the book has been already reserved by another member*
    - *the book extension operation is performed after the planned return date*

# Return a book
- Request: `PATCH` `http://localhost:8080/api/v1/lendings/return?{bookBarcode}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{bookBarcode}` - *a barcode of book (required), e.g. bookBarcode=54020000005*
- Server responses:
  - **200 OK** - *request was successful, the operation of book returning was accepted and returned as JSON*
  - **400 Bad Request** - *a required param is missing*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to perform a book returning operation or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., a barcode for a resource could not be found*
  - **409 Conflict** - *Occurs in one of the following situations:*
    - *the book has been already reserved by another member*
    - *the book extension operation is performed after the planned return date*

# Report a lost book
- Request: `POST` `http://localhost:8080/api/v1/lendings/{lendingId}/lost`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{lendingId}` - id of loan to report
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to report a lost books or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*