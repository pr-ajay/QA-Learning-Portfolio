# Signup Page – Manual Test Cases

## 1. Objective
To verify that a new user can register successfully and that the signup form validates incorrect or missing information.

## 2. Preconditions
- The application is available.
- The signup page is accessible.
- A test email address that is not already registered is available.

## 3. Test Data
- Name: Priya Tester
- Email: newtester@example.com
- Password: Test@123
- Confirm Password: Test@123

Use dummy test data only.

## 4. Test Cases

| TC ID | Test Scenario | Expected Result |
|---|---|---|
| SIGNUP_001 | Enter all valid details and click Sign Up | Account is created successfully |
| SIGNUP_002 | Leave all fields empty | Required-field messages appear |
| SIGNUP_003 | Leave the Name field empty | Name validation appears |
| SIGNUP_004 | Leave the Email field empty | Email validation appears |
| SIGNUP_005 | Enter an invalid email format | Email format validation appears |
| SIGNUP_006 | Enter an email that is already registered | Duplicate email is rejected |
| SIGNUP_007 | Enter a password shorter than the minimum length | Password validation appears |
| SIGNUP_008 | Enter a password longer than the maximum length | Input is handled according to requirements |
| SIGNUP_009 | Enter different Password and Confirm Password values | Password mismatch message appears |
| SIGNUP_010 | Enter the same valid password in both fields | Password confirmation is accepted |
| SIGNUP_011 | Enter only spaces in the Name field | Invalid or empty-name validation appears |
| SIGNUP_012 | Enter numbers or special characters in the Name field | Input follows the application's name rules |
| SIGNUP_013 | Check password masking | Password is hidden by default |
| SIGNUP_014 | Do not accept Terms and Conditions, if required | Signup is prevented |
| SIGNUP_015 | Click Sign Up twice quickly | Duplicate account creation is prevented |
| SIGNUP_016 | Refresh the page before submitting | Form behaves according to requirements |
| SIGNUP_017 | Complete email or OTP verification, if required | Verification works correctly |
| SIGNUP_018 | Check the page on a supported mobile screen | Form displays and works correctly |

## 5. Important Validation Checks
- Email should follow the required format.
- An already registered email should not create another account.
- Password and Confirm Password should match.
- Mandatory fields should be validated.
- Error messages should be clear.
- Sensitive password information should not be exposed.

## 6. Bug Reporting Example

**Bug Title:** Signup form accepts an already registered email address.

**Steps to Reproduce:**
1. Open the Signup page.
2. Enter a valid name.
3. Enter an email address already registered.
4. Enter a valid password.
5. Click Sign Up.

**Expected Result:** The application should prevent duplicate registration and display an appropriate message.

**Actual Result:** Fill in what happens when you execute the test.

## 7. Execution Record

| TC ID | Actual Result | Status | Bug ID |
|---|---|---|---|
| SIGNUP_001 | Fill after execution | Not Run | — |
| SIGNUP_002 | Fill after execution | Not Run | — |
| SIGNUP_003 | Fill after execution | Not Run | — |

**Status options:** Pass, Fail, Blocked, Not Run.
