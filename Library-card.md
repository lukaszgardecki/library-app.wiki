# Get all
- Request: `GET` `http://localhost:8080/api/v1/cards?{page}&{size}`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params: `none`
- Query params:
  - `{page}` - *page number (optional), e.g. page=0. Default page is 0*
  - `{size}` - *page size (optional), e.g. size=5. Default size is 20*
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve data or is not authenticated*

# Get
- Request: `GET` `http://localhost:8080/api/v1/cards/{cardId}`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{cardId}` - id of card to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Activate card
- Request: `POST` `http://localhost:8080/api/v1/cards/{cardId}/activate`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{cardId}` - id of card to fetch
- Query params: `none`
- Request body: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to activate member's cards or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Deactivate card
- Request: `POST` `http://localhost:8080/api/v1/cards/{cardId}/dactivate`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{cardId}` - id of card to fetch
- Query params: `none`
- Request body: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to deactivate member's cards or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*
