# Bug Report Examples

## BUG-001: Registration allows two accounts after double click

Severity: High

Priority: High

Environment:

- Browser: Chrome
- Device: Desktop
- Build: demo

Preconditions:

- User is on the registration page.
- Email is not registered.

Steps to reproduce:

1. Fill all required fields with valid data.
2. Accept terms.
3. Double click the Submit button quickly.

Actual result:

Two registration requests are sent. In some cases, duplicate user records may be created.

Expected result:

Only one request should be processed. Submit button should be disabled after the first click or duplicate requests should be ignored.

Notes:

This can affect data quality and user experience.

## BUG-002: Password mismatch error disappears too early

Severity: Medium

Priority: Medium

Environment:

- Browser: Chrome
- Device: Desktop
- Build: demo

Steps to reproduce:

1. Open registration page.
2. Enter password `Password123`.
3. Enter confirmation `Password124`.
4. Click Submit.
5. Click inside the confirmation field without changing the value.

Actual result:

The error message disappears even though the values still do not match.

Expected result:

The mismatch error should stay visible until the values match.

## BUG-003: Error message overlaps field on mobile

Severity: Medium

Priority: Medium

Environment:

- Browser: Chrome mobile view
- Viewport: 390x844

Steps to reproduce:

1. Open registration page on mobile.
2. Leave email empty.
3. Click Submit.

Actual result:

The email validation message overlaps the next input field.

Expected result:

Validation message should be displayed below the field without overlapping other elements.

