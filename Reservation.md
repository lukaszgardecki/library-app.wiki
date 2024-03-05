# Get all
- Request: `GET` `http://localhost:8080/api/v1/reservations?{memberId}&{page}&{size}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{memberId}` - *id of member to fetch reservations (optional), e.g. memberId=123*
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to retrieve their data only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve another members' data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found. Member is not allowed to retrieve another members' data*

# Get
- Request: `GET` `http://localhost:8080/api/v1/reservations/{reservationId}`
- Access: ***ADMIN, USER*** (data owner)
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{reservationId}` - id of reservation to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON. Member is allowed to retrieve their data only*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve another users' data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Create
- Request: `POST` `http://localhost:8080/api/v1/reservations`
- Access: ***ADMIN, USER*** (data owner)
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
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to create reservations for another members or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID or a barcode for a resource could not be found*
  - **409 Conflict** - *Occurs in one of the following situations:*
    - *member has reserved the maximum number of books*
    - *member has already reserved this book*
    - *the copy of book is lost*

# Cancel
- Request: `DELETE` `http://localhost:8080/api/v1/reservations/{reservationId}`
- Access: ***ADMIN, USER*** (data owner)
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
  - **204 No content** - *request was successful, the resource is successfully canceled. Member is allowed to delete their data only*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to cancel another members' data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID or a barcode for a resource could not be found*
