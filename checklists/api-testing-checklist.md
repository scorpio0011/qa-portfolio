# API Testing Checklist

## Request checks

- Required fields are accepted.
- Missing required fields return clear errors.
- Invalid data format returns correct validation error.
- Extra unexpected fields are handled safely.
- Authentication is required where expected.

## Response checks

- Status codes are correct.
- Response body has expected structure.
- Error messages are clear.
- Response time is reasonable.
- No sensitive data is exposed.

## Common status codes

- 200 OK
- 201 Created
- 400 Bad Request
- 401 Unauthorized
- 403 Forbidden
- 404 Not Found
- 409 Conflict
- 500 Internal Server Error

## Example checks for registration API

- Valid registration returns 201.
- Existing email returns 409.
- Invalid email returns 400.
- Missing password returns 400.
- Unauthorized access to protected endpoint returns 401.

