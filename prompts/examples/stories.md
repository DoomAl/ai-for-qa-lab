# Example user stories (invented, SauceDemo-style)

## US-01 Login lockout

As a shop customer, I want my account to be locked after repeated failed logins, so that attackers cannot guess my password.

Acceptance criteria:
- AC1: After 3 consecutive failed login attempts, the account is locked.
- AC2: A locked user sees the message "Sorry, this account is temporarily locked."
- AC3: A successful login resets the failed-attempt counter.
- AC4: The lock is lifted automatically after a waiting period.

## US-02 Cart quantity

As a shop customer, I want to change the quantity of an item in my cart, so that I can buy more than one of the same product.

Acceptance criteria:
- AC1: I can increase or decrease the quantity with a number field on the cart page.
- AC2: The line total and the cart total update immediately.
- AC3: Setting the quantity to 0 removes the item from the cart.
- AC4: The maximum quantity per item is 10.
- AC5: The cart badge in the header shows the total number of items.

## US-03 Checkout validation

As a shop customer, I want clear validation on the checkout form, so that I can fix mistakes before I place my order.

Acceptance criteria:
- AC1: First name, last name and postal code are required.
- AC2: If a required field is empty, an error message appears and I cannot continue.
- AC3: The postal code accepts letters and digits.
- AC4: Error messages are shown next to the affected field.
- AC5: Data I already entered is kept after a validation error.
