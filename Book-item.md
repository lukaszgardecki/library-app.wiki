# Get all
- Request: `GET` `http://localhost:8080/api/v1/book-items?{page}&{size}`
- Access: ***ALL***
- Headers: (not required)
- Path params: `none`
- Query params:
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*

# Get
- Request: `GET` `http://localhost:8080/api/v1/book-items/{bookItemId}`
- Access: ***ALL***
- Headers: (not required)
- Path params:
  - `{bookItemId}` - id of copy to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Create
- Request: `POST` `http://localhost:8080/api/v1/book-items`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (bookId is required)
  - template (all fields):
    ```
    { 
        "isReferenceOnly": true,
        "price": 123.45,
        "format": "MAGAZINE",
        "dateOfPurchase": "2023-12-23",
        "publicationDate": "2023-12-24",
        "bookId": 3,
        "rackId": 1
    }
    ```
- Server responses:
  - **201 Created** - *request was successful, the resource is successfully created and returned as JSON*
  - **400 Bad Request** - *a required body is missing*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to create new copies of books or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Replace
- Request: `PUT` `http://localhost:8080/api/v1/book-items/{bookItemId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookItemId}` - id of copy to replace
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (bookId is required)
    - template (all fields):
      ```
      { 
          "isReferenceOnly": true,
          "borrowed": "2023-12-25",
          "dueDate": "2023-12-26",
          "price": 123.45,
          "format": "MAGAZINE",
          "status": "AVAILABLE",
          "dateOfPurchase": "2023-12-23",
          "publicationDate": "2023-12-24",
          "bookId": 3,
          "rackId" 1:
      }
      ```
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to update a copy of book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Edit
- Request: `PATCH` `http://localhost:8080/api/v1/book-items/{bookItemId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookItemId}` - id of copy to edit
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (minimum 1 field)
  - template (all fields):
    ```
    { 
        "isReferenceOnly": true,
        "borrowed": "2023-12-25",
        "dueDate": "2023-12-26",
        "price": 123.45,
        "format": "MAGAZINE",
        "status": "AVAILABLE",
        "dateOfPurchase": "2023-12-23",
        "publicationDate": "2023-12-24",
        "bookId": 3
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to update a book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Delete
- Request: `DELETE` `http://localhost:8080/api/v1/book-items/{bookItemId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookItemId}` - id of copy to delete
- Query params: `none`
- Server responses:
  - **204 No Content** - *request was successful, the resource is successfully deleted*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to delete a copy of book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*
  - **409 Conflict** - *a resource could not be deleted because it was reserved or borrowed*
