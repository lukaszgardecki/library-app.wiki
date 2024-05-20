# Get all
- Request: `GET` `http://localhost:8080/api/v1/books?{page}&{size}`
- Access: ***ALL***
- Headers: (not required)
- Path params: `none`
- Query params:
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*

# Get
- Request: `GET` `http://localhost:8080/api/v1/books/{bookId}`
- Access: ***ALL***
- Headers: (not required)
- Path params:
  - `{bookId}` - id of book to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Get book items of the book
- Request: `GET` `http://localhost:8080/api/v1/books/{bookId}/book-items`
- Access: ***ALL***
- Headers: (not required)
- Path params:
  - `{bookId}` - id of book to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Get languages
- Request: `GET` `http://localhost:8080/api/v1/books/languages`
- Access: ***ALL***
- Headers: (not required)
- Path params: `none`
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*

# Create
- Request: `POST` `http://localhost:8080/api/v1/books`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (minimum 1 field)
  - template (all fields):
    ```
    { 
        "title": "Example title",
        "subject": "Example subject",
        "publisher": "Example publisher",
        "ISBN": "Example ISBN",
        "language": "Example language",
        "pages": 123
    }
    ```
- Server responses:
  - **201 Created** - *request was successful, the resource is successfully created*
  - **400 Bad Request** - *a required body is missing*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to create new books or is not authenticated*

# Replace
- Request: `PUT` `http://localhost:8080/api/v1/books/{bookId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookId}` - id of book to replace
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (minimum 1 field)
  - template (all fields):
    ```
    { 
        "title": "Example title",
        "subject": "Example subject",
        "publisher": "Example publisher",
        "ISBN": "Example ISBN",
        "language": "Example language",
        "pages": 123
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to update a book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Edit
- Request: `PATCH` `http://localhost:8080/api/v1/books/{bookId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookId}` - id of book to edit
- Query params: `none`
- Request body:
  - body is required
  - not all fields are required (minimum 1 field)
  - template (all fields):
    ```
    { 
        "title": "Example title",
        "subject": "Example subject",
        "publisher": "Example publisher",
        "ISBN": "Example ISBN",
        "language": "Example language",
        "pages": 123
    }
    ```
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *a required body is missing or path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to update a book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Delete
- Request: `DELETE` `http://localhost:8080/api/v1/books/{bookId}`
- Access: ***ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{bookId}` - id of book to delete
- Query params: `none`
- Server responses:
  - **204 No Content** - *request was successful, the resource is successfully deleted*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to delete a book or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*
