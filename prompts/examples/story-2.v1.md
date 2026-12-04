Test approach — US-02 Cart quantity
Focus: Verify quantity changes, immediate price calculations, item removal at zero, the per-item limit, and the cart badge.

Key scenarios
Scenario	Steps	Expected result
Increase quantity	On the cart page, change an item’s quantity from 1 to 2	The quantity field shows 2; line and cart totals update immediately
Decrease quantity	Change an item’s quantity to a lower positive value	The field and both totals reflect the new quantity immediately
Update totals with multiple items	Change one item’s quantity while another item remains in the cart	The changed line total is correct; the cart total includes all current line totals
Remove item at zero	Set an item’s quantity to 0	The item disappears from the cart; totals and badge update accordingly
Maximum quantity	Set an item’s quantity to 10	Quantity 10 is accepted; line total, cart total, and badge are correct
Attempt to exceed maximum	Try entering 11	The quantity cannot exceed 10; verify the resulting quantity and totals
Cart badge	Increase and decrease quantities, and remove an item	The header badge shows the total number of items across the cart, including quantities
Test levels and setup
Unit tests: Check line-total and cart-total calculations, quantity limits, and badge item-count calculation.
Integration tests: Verify quantity changes propagate to cart contents, totals, and badge state.
UI or end-to-end tests: Confirm the number field works on the cart page and visible values update without a page reload.
Use products with known prices and a cart with multiple items to make calculations and badge counts easy to verify.
Clarify before finalizing
Define how the field handles negative, decimal, or non-numeric input, and whether entering a quantity above 10 is rejected, capped at 10, or shows a validation message.

