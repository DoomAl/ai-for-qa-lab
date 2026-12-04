# 1. Scope
- Checkout form validation for required first name, last name, and postal code fields.
- Blocking of checkout continuation and retention of entered data after validation errors.
- Postal code character acceptance and placement of field-specific error messages.

# 2. Risks
| Risk | Likelihood (L/M/H) | Impact (L/M/H) | Priority (likelihood x impact) |
|---|---|---|---|
| Missing a required field allows the customer to continue | M | H | M x H |
| Required-field errors are unclear or not associated with the affected fields | M | M | M x M |
| Valid postal codes containing letters or digits are rejected | M | H | M x H |
| A validation error clears previously entered checkout data | M | M | M x M |

# 3. Test conditions
| ID | Condition | Tag | AC reference | Priority |
|---|---|---|---|---|
| TC-01 | Submit the checkout form with first name, last name, and postal code populated; validate that all required fields are accepted | happy | AC1 | M |
| TC-02 | Submit with first name empty; verify an error is shown and checkout cannot continue | negative | AC1, AC2 | H |
| TC-03 | Submit with last name empty; verify an error is shown and checkout cannot continue | negative | AC1, AC2 | H |
| TC-04 | Submit with postal code empty; verify an error is shown and checkout cannot continue | negative | AC1, AC2 | H |
| TC-05 | Submit with no required fields populated; verify all affected fields are reported and checkout cannot continue | negative | AC1, AC2 | H |
| TC-06 | Enter a postal code containing only letters; verify it is accepted | happy | AC3 | H |
| TC-07 | Enter a postal code containing only digits; verify it is accepted | happy | AC3 | H |
| TC-08 | Enter a postal code containing both letters and digits; verify it is accepted | happy | AC3 | H |
| TC-09 | Trigger a required-field error and verify the message is displayed next to the affected field | happy | AC4 | H |
| TC-10 | Trigger a validation error after entering values in the checkout fields; verify the entered data remains | negative | AC5 | H |
| TC-11 | Trigger one field error while other fields are valid; verify validation is limited to the affected field | edge | AC2, AC4 | M |

# 4. Playwright test outline
```text
test.describe('US-03 Checkout validation')

test('TC-02, TC-03, TC-04 - blocks continuation when an individual required field is empty', () => {
  // Fill two required fields and leave one required field empty.
  // Submit the checkout form.
  // Assert that an error appears for the empty field and continuation is blocked.
});

test('TC-05 - blocks continuation when required fields are all empty', () => {
  // Leave first name, last name, and postal code empty.
  // Submit the checkout form.
  // Assert that an error appears for each required field and continuation is blocked.
});

test('TC-06, TC-07, TC-08 - accepts letter and digit postal code combinations', () => {
  // Run with a letters-only, digits-only, and mixed letter-and-digit postal code.
  // Fill the other required fields and submit.
  // Assert that the postal code passes validation and continuation is available.
});

test('TC-09 - places the error next to the affected field', () => {
  // Leave a required field empty and submit the checkout form.
  // Assert that the field-specific error is displayed next to that field.
});

test('TC-10 - retains entered data after a validation error', () => {
  // Enter values in checkout fields and trigger a validation error.
  // Assert that the entered values remain in the form.
});
```

# 5. Open questions
1. AC1/AC2: What text should be shown for each required-field error?
2. AC2: What action or control should remain unavailable or be blocked to prevent continuation?
3. AC3: Are there any length, character-order, or whitespace restrictions for the postal code, despite it accepting letters and digits?
4. AC4: What does "next to" mean in the UI, and what visual or markup relationship identifies the error as associated with the field?
5. AC5: Which checkout fields are covered by data retention: only the three required fields or all fields on the checkout form?

# 6. Out of scope
- Successful checkout placement and downstream order creation, because no acceptance criteria define the checkout process after validation.
- Postal code formats outside letters and digits, because the story does not define additional formats.
- Validation behavior for fields other than first name, last name, and postal code, because they are not identified in the acceptance criteria.
- Accessibility compliance beyond confirming that an error is displayed next to the affected field.