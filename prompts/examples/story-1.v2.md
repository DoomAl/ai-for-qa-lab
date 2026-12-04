1. Scope
- Verify quantity changes for a cart line through the number field on the cart page.
- Verify that line totals, cart totals, item removal at zero, and the header cart badge reflect quantity changes.
- Verify the 10-unit maximum per item and boundary behavior at 0 and 10.

2. Risks

| Risk | Likelihood (L/M/H) | Impact (L/M/H) | Priority (likelihood x impact) |
|---|---|---|---|
| Cart and line totals become stale after a quantity change | H | H | H |
| Setting 0 does not remove the item or still leaves it in totals/badge | M | H | H |
| A quantity above 10 is accepted | M | M | M |
| Header badge counts line types instead of total item quantity | M | M | M |
| Decrease action does not work below the current quantity or at the boundary | M | M | M |

3. Test conditions

| ID | Condition | Tag | AC reference | Priority |
|---|---|---|---|---|
| TC01 | Increase an item's quantity using the cart number field and confirm the quantity increases | happy | AC1 | H |
| TC02 | Decrease an item's quantity using the cart number field and confirm the quantity decreases | happy | AC1 | H |
| TC03 | After increasing a quantity, confirm the line total, cart total, and header badge update immediately | happy | AC2, AC5 | H |
| TC04 | After decreasing a quantity, confirm the line total, cart total, and header badge update immediately | happy | AC2, AC5 | H |
| TC05 | Set an item quantity to 0 and confirm the item is removed and excluded from totals and the badge | negative | AC3 | H |
| TC06 | Set a quantity to 10 and confirm it is accepted | edge | AC4 | H |
| TC07 | Confirm the quantity cannot exceed 10 | edge | AC4 | H |
| TC08 | Confirm quantity changes for a cart containing multiple items update only the relevant line and the overall cart state | happy | AC1, AC2, AC5 | M |
| TC09 | Confirm the cart badge reflects the total quantity of items, not only the number of cart lines | edge | AC5 | H |

4. Playwright test outline

```text
test.describe('Cart quantity')

test('TC01, TC03, TC09 - increasing an item quantity updates cart state', async () => {
  // Start with an item at an initial quantity greater than 0.
  // Fill or otherwise change the item's number field to a higher quantity.
  // Assert the field shows the new quantity.
  // Assert the item's line total changes by the product of quantity and its unit price.
  // Assert the cart total updates immediately.
  // Assert the header badge equals the total quantity of all cart items.
});

test('TC02, TC04, TC09 - decreasing an item quantity updates cart state', async () => {
  // Start with an item at a quantity greater than 1.
  // Fill or otherwise change the item's number field to a lower quantity.
  // Assert the field shows the new quantity.
  // Assert the line total and cart total update immediately.
  // Assert the header badge equals the total quantity of all cart items.
});

test('TC05 - setting quantity to zero removes the item', async () => {
  // Start with an item in the cart.
  // Set its number field to 0.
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

5. Open questions
1. Linked to AC2: What does "immediately" mean for timing or asynchronous validation?
2. Linked to AC4: What should happen when an entry exceeds 10: block the entry, revert to 10, or show an error?
3. Linked to AC5: Does the header badge show the sum of item quantities or the number of unique cart lines?
4. Linked to AC1 and TC08: Are decimals, negative values, text, blank values, or leading-zero values accepted, rejected, or normalized?
5. Linked to no AC / TC07: How should quantity behavior persist after page reload or navigation away from and back to the cart?
6. Linked to no AC / TC01: Is quantity change allowed for a single item only, or must it also support keyboard and step-control interactions beyond direct number-field entry?

6. Out of scope
- Login, product selection, checkout, payment, and order placement.
- Server-side authorization, API security, and manipulation resistance outside the cart UI.
- Cross-browser and responsive-layout behavior unless separately required.
- Accessibility behavior for the number field because no accessibility requirement is stated.