1. Scope
- Verify quantity changes for a cart line using the number field on the cart page.
- Verify that quantity changes update the line total, cart total, and header cart badge.
- Verify that quantity 0 removes the item and that the per-item maximum is 10.

2. Risks

| Risk | Likelihood (L/M/H) | Impact (L/M/H) | Priority (likelihood x impact) |
|---|---|---|---|
| Line and cart totals remain stale after a quantity change | H | H | H |
| The item is not removed or remains included in totals or the badge when quantity is set to 0 | M | H | H |
| A quantity above 10 is accepted | M | M | M |
| The header badge counts cart lines instead of total item quantity | M | M | M |
| A decrease is not applied or is limited incorrectly | M | M | M |

3. Test conditions

| ID | Condition | Tag | AC reference | Priority |
|---|---|---|---|---|
| TC01 | Increase an item's quantity using the cart number field and confirm the quantity increases | happy | AC1 | H |
| TC02 | Decrease an item's quantity using the cart number field and confirm the quantity decreases | happy | AC1 | H |
| TC03 | After increasing an item quantity, confirm the line total, cart total, and header badge update immediately | happy | AC2, AC5 | H |
| TC04 | After decreasing an item quantity, confirm the line total, cart total, and header badge update immediately | happy | AC2, AC5 | H |
| TC05 | Set an item's quantity to 0 and confirm the item is removed and excluded from totals and the badge | negative | AC3 | H |
| TC06 | Set an item's quantity to 10 and confirm it is accepted | edge | AC4 | H |
| TC07 | Attempt to set an item's quantity above 10 and confirm it is not accepted | edge | AC4 | H |
| TC08 | Confirm quantity changes in a cart with multiple items update the relevant line and the overall cart state | happy | AC1, AC2, AC5 | M |
| TC09 | Confirm the header badge shows the total number of items rather than the number of cart lines | edge | AC5 | H |

4. Playwright test outline

```text
test.describe('Cart quantity')

test('TC01, TC03, TC09 - increasing an item quantity updates cart state', async () => {
  // Start with an item at a quantity greater than 0.
  // Change the item's number field to a higher quantity.
  // Assert the field shows the new quantity.
  // Assert the line total reflects the new quantity and unit price.
  // Assert the cart total updates immediately.
  // Assert the header badge equals the total quantity of all cart items.
});

test('TC02, TC04, TC09 - decreasing an item quantity updates cart state', async () => {
  // Start with an item at a quantity greater than 1.
  // Change the item's number field to a lower quantity.
  // Assert the field shows the new quantity.
  // Assert the line total and cart total update immediately.
  // Assert the header badge equals the total quantity of all cart items.
});

test('TC05 - setting quantity to zero removes the item', async () => {
  // Start with an item in the cart.
  // Set the item's number field to 0.
  // Assert the item is no longer present in the cart.
  // Assert the cart total and header badge exclude it.
});

test('TC06, TC07 - quantity maximum is ten per item', async () => {
  // Set an item's quantity to 10.
  // Assert quantity 10 is accepted.
  // Attempt to set or enter a quantity above 10.
  // Assert the quantity is not accepted above 10.
});
```

# 5. Open questions
1. Linked to AC2: What does "immediately" mean for timing or asynchronous updates?
2. Linked to AC4: What should happen when a quantity above 10 is entered: block the entry, revert to 10, or show an error?
3. Linked to AC5: Does the header badge show the sum of item quantities or the number of unique cart lines?
4. Linked to AC1 and TC01: Are negative values, decimal values, blank values, or text accepted or rejected?
5. Linked to no AC / TC07: Should quantities outside the 0-10 range be prevented at input level or validated after entry?


# 6. Out of scope
- Checkout, payment, order placement, login, and product selection.
- Cart behavior outside the cart page and quantity manipulation through APIs.
- Cross-browser and responsive-layout behavior unless separately required.
- Accessibility behavior for the number field because no accessibility requirement is stated.