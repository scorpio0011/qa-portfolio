# Registration Form Test Cases

Feature: User registration

## Assumptions

Fields:

- Name
- Email
- Password
- Confirm password
- Terms checkbox
- Submit button

## Test cases

| ID | Title | Preconditions | Steps | Expected result | Priority |
| --- | --- | --- | --- | --- | --- |
| TC-001 | Successful registration with valid data | User is not registered | Fill all fields with valid data, accept terms, click Submit | Account is created, user sees success message or is redirected | High |
| TC-002 | Empty required fields | User is on registration page | Leave all fields empty, click Submit | Validation messages are shown for required fields | High |
| TC-003 | Invalid email format | User is on registration page | Enter email without `@`, fill other fields correctly, click Submit | Email validation error is shown | High |
| TC-004 | Password too short | User is on registration page | Enter password shorter than minimum length, click Submit | Password validation error is shown | High |
| TC-005 | Password and confirmation do not match | User is on registration page | Enter different values in password fields, click Submit | Mismatch error is shown | High |
| TC-006 | Terms not accepted | User is on registration page | Fill valid data but do not accept terms, click Submit | User cannot register, terms validation is shown | Medium |
| TC-007 | Existing email | Email is already registered | Enter existing email, fill other fields correctly, click Submit | User sees clear error that email is already used | High |
| TC-008 | Leading and trailing spaces | User is on registration page | Enter email with spaces before/after, submit | Spaces are trimmed or clear validation is shown | Medium |
| TC-009 | Submit button double click | User filled valid data | Double click Submit quickly | Only one account is created, no duplicate request issue | Medium |
| TC-010 | Mobile layout | User opens page on mobile viewport | Fill and submit the form | Form is usable, fields and validation messages are visible | Medium |

