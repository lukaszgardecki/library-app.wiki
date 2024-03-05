# Get all pending reservations
- Request: `GET` `http://localhost:8080/api/v1/warehouse/reservations/pending?{page}&{size}`
- Access: ***WAREHOUSE, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve data or is not authenticated*

# Complete reservation
- Request: `POST` `http://localhost:8080/api/v1/warehouse/reservations/{id}/ready`
- Access: ***WAREHOUSE, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{id}` - id of reservation to complete
- Query params: `none`
- Request body: `none`
- Server responses:
  - **201 Created** - *request was successful, the resource is successfully created and returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to complete reservations or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*