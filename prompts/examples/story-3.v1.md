### Test approach

- **Happy path:** Enter a first name, last name and postal code containing letters and digits; submit and verify checkout continues.
- **Required-field validation:** Submit with all fields empty, then with each required field empty one at a time. Verify an error appears beside every affected field and checkout cannot continue.
- **Postal-code input:** Verify postal codes containing letters, digits, or both can be entered and submitted when the other required fields are valid.
- **Error recovery:** Enter valid values in some fields and leave another required field empty. After submitting, verify the error is beside the empty field, the entered values remain, and the customer can correct the error and continue.
- **Automation:** Cover the validation and recovery flows with checkout form UI tests; include a focused unit test for any extracted validation logic.