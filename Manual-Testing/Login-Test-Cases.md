# Login Page – Manual Test Cases

## 1. Objective
To verify that users can log in securely with valid credentials and receive appropriate error messages for invalid inputs.

## 2. Preconditions
- The application is available.
- The user is registered and has an active account.
- The login page is accessible.
- Valid and invalid test data is available.

## 3. Test Data
- Valid email: `tester@example.com`
- Valid password: `Test@123`
- Invalid email: `wrong@example.com`
- Invalid password: `Wrong@123`

Use dummy test accounts only.

## 4. Test Cases

| TC ID | Test Scenario | Expected Result |
|---|---|---|
| LOGIN_001 | Enter valid email and password | User logs in successfully and reaches the expected page |
| LOGIN_002 | Leave both fields empty | Required-field validation appears |
| LOGIN_003 | Leave email empty and enter password | Email validation appears |
| LOGIN_004 | Enter email and leave password empty | Password validation appears |
| LOGIN_005 | Enter an unregistered email | Appropriate error message appears |
| LOGIN_006 | Enter an incorrect password | Login is rejected with an appropriate message |
| LOGIN_007 | Enter an invalid email format | Email format validation appears |
| LOGIN_008 | Enter email with missing @ symbol | Validation appears and login is prevented |
| LOGIN_009 | Enter email with leading/trailing spaces | Spaces are handled according to requirements |
| LOGIN_010 | Check password field masking | Password characters are hidden by default |
| LOGIN_011 | Click the Login button twice quickly | Duplicate requests or duplicate login actions are prevented |
| LOGIN_012 | Press Enter after entering valid credentials | Login works if keyboard submission is supported |
| LOGIN_013 | Click Forgot Password | User reaches the password recovery flow |
| LOGIN_014 | Select Remember Me and log in | Login persistence follows the specified requirement |
| LOGIN_015 | Log out and use the browser Back button | Protected pages are not accessible without a valid session |
| LOGIN_016 | Refresh the page after successful login | Session behaviour matches requirements |
| LOGIN_017 | Enter password at minimum allowed length | Boundary validation works correctly |
| LOGIN_018 | Enter password beyond maximum allowed length | Input is handled according to requirements |
| LOGIN_019 | Test login on another supported browser | Login works consistently |
| LOGIN_020 | Test login on a supported mobile screen | Login layout and functionality work correctly |

## 5. Important Security Checks
- Password should not be displayed in plain text by default.
- Password should not appear in the URL.
- Login errors should not unnecessarily reveal sensitive account information.
- Protected pages should require a valid session.
- Repeated failed login attempts should follow the application's account-lockout or rate-limiting rules.

## 6. Bug Reporting Example

**Bug Title:** Login button does not respond after entering valid credentials.

**Steps to Reproduce:**
1. Open the login page.
2. Enter a registered email.
3. Enter the correct password.
4. Click Login.

**Expected Result:** User should log in and reach the expected page.

**Actual Result:** Nothing happens after clicking Login.

**Evidence:** Screenshot or screen recording, browser console details and Network tab information, where relevant.

**Environment:** Browser and version, operating system, application build/version.

## 7. Execution Record

After executing each test case, update these fields:

| TC ID | Actual Result | Status | Bug ID |
|---|---|---|---|
| LOGIN_001 | Fill after execution | Not Run | — |
| LOGIN_002 | Fill after execution | Not Run | — |
| LOGIN_003 | Fill after execution | Not Run | — |

**Status options:** Pass, Fail, Blocked, Not Run.

## 8. Learning Note

When designing test cases for any feature, consider:

1. Positive testing
2. Negative testing
3. Boundary value testing
4. Mandatory-field validation
5. UI testing
6. Security testing
7. Usability testing
8. Compatibility testing
9. Error handling
10. Data persistence

Apply the relevant checks based on the feature requirements. Not every category applies to every feature.
