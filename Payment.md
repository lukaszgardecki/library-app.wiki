# Get all
- Request: `GET` `http://localhost:8080/api/v1/payments?{page}&{size}`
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
- Request: `GET` `http://localhost:8080/api/v1/payments/{paymentId}`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{paymentId}` - id of payment to fetch
- Query params: `none`
- Server responses:
  - **200 OK** - *request was successful, the resource itself is returned as JSON*
  - **400 Bad Request** - *path is wrong, e.g., an ID is not a number*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to retrieve data or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*

# Pay fine
- Request: `POST` `http://localhost:8080/api/v1/payments/pay-fine`
- Access: ***CASHIER, ADMIN***
- Headers:
  - **Authorization** - contains the bearer token, e.g. `Bearer {token}` (required)
- Path params:
  - `{cardId}` - id of card to fetch
- Query params: `none`
- Request body: 
  - body is required
    - template (all fields):
      ```
      { 
          "memberId": 1,
          "amount": "12.34",
          "paymentDescription": "FINE_LATE_RETURN",
          "paymentMethod": "CASH"
      }
      ```
  - Available fields' values:
    - paymentDescription: `FINE_LATE_RETURN`, `FINE_LOST_BOOK`
    - paymentMethod: `CASH`, `CREDIT_CARD`
- Server responses:
  - **201 Created** - *request was successful, the resource is successfully created and returned as JSON*
  - **400 Bad Request** - *a required body is missing*
  - **403 Forbidden** - *the request is not allowed, e.g., the member is not allowed to pay fines or is not authenticated*
  - **404 Not Found** - *a resource could not be accessed, e.g., an ID for a resource could not be found*