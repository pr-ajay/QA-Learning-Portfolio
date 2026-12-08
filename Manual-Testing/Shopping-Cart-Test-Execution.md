# Shopping Cart – Test Execution Report

## 1. Objective
To test shopping cart functionality, product quantity, removal of products and checkout price calculation.

## 2. Test Environment
- Website: https://www.automationexercise.com/
- Testing Type: Manual Testing
- Browser: Chrome
- Test Type: Functional Testing

## 3. Test Execution Results

| TC ID | Test Scenario | Expected Result | Actual Result | Status |
|---|---|---|---|---|
| CART_001 | Add the same product twice | Same product should show quantity 2 if duplicate items are combined | Same product displayed once with quantity 2 | Pass |
| CART_002 | Check product removal | Product should be removable from cart | Remove option available on cart page | Pass |
| CART_003 | Check remove option on checkout page | Depends on checkout requirements | Remove option not available on checkout page | Observation |
| CART_004 | Verify checkout total | Total should match product prices and quantities | Total matched the expected amount | Pass |

## 4. Observations
- The same product was displayed once with quantity 2.
- A Remove option was available on the cart page.
- The checkout page did not provide a Remove option.
- The total amount matched the expected calculation.

## 5. Conclusion
The tested cart operations behaved as expected based on the observed functionality.

The absence of a Remove option on the checkout page was recorded as an observation, not a confirmed defect, because the requirement is not yet known.
