# **Practical QA Test Report**

**Website Tested:** https://automationexercise.com/

**Testing Type:** Manual Functional and Usability Testing

**Devices and Browsers:**
- **Desktop:** Windows computer, Chrome
- **Mobile:** iPhone 14, Safari, iOS 27.0.1

---

## **Finding 1: Cart Quantity Is Inconvenient to Manage**

**Type:** Usability Issue

**Severity:** Medium

**Steps to Reproduce:**
1. Open the Products page.
2. Add a product to the cart.
3. Increase the product quantity to two or more.
4. Open the cart.
5. Try to change the quantity directly from the cart.

**Expected Result:** Users should have a convenient way to increase or decrease the product quantity from the cart.

**Actual Result:** There are no direct quantity increment/decrement controls in the cart. Users need to return to the Products page and open the product again to change its quantity.

**Customer Impact:** This adds unnecessary steps and makes shopping less convenient.

**Screenshot Link:** https://drive.google.com/file/d/1jLbyMX6p9uMxtH5qOdZ889JnE4Kcij-8/view?usp=drivesdk

---

## **Finding 2: Short Password Accepted During Registration**

**Type:** Potential Password-Strength Concern

**Severity:** Needs Requirement Verification

**Steps to Reproduce:**
1. Open Signup/Login.
2. Enter a name and valid email address.
3. Enter a one-character password.
4. Complete the required registration details.
5. Click Create Account.

**Expected Result:** The application should communicate and enforce an appropriate minimum password-strength requirement, if one is defined.

**Actual Result:** Registration was successful with a one-character password. No minimum password requirement was displayed during the test.

**Customer Impact:** If no minimum password-strength policy exists, users may create easily guessable passwords, increasing account-security risk.

**Screenshot Link:** https://drive.google.com/file/d/16t1SapTwy7q2w_Oh9ARid8NEO78-jF18/view?usp=sharing

---

## **Additional Tests That Passed**

- Invalid login credentials displayed an appropriate error.
- Required-field validation worked.
- Invalid email format was rejected.
- Duplicate registration using an existing email was prevented.
- Logout worked.
- Checkout displayed the delivery address, billing address, product and total.
- Payment form required the cardholder name when submitted empty.
