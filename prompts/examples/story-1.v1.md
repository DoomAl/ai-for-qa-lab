## Test approach — US-01 Login lockout

**Focus:** Verify the failed-login counter, account lock state, user-facing message, successful-login reset, and automatic unlock. Cover both authentication behavior and what the customer sees.

### Key scenarios

| Scenario | Steps | Expected result |
|---|---|---|
| Fewer than 3 failures | Submit an incorrect password twice, then try the correct password | Account is not locked; correct credentials can log in |
| Lock at the threshold | Submit an incorrect password 3 consecutive times, then try the correct password | Account is locked; login is denied |
| Exact lock message | Attempt to log in while locked | The user sees exactly: **“Sorry, this account is temporarily locked.”** |
| Successful login resets counter | Fail twice, log in successfully, log out, then fail twice | Account is not locked; the earlier failures were cleared |
| Failure sequence remains consecutive | Fail twice, log in successfully, then fail once | Account is not locked |
| Automatic unlock | Lock the account, attempt login before the waiting period ends, then retry after it ends | Login is denied before expiry and allowed after expiry with correct credentials |
| Lock applies across sessions | Reach the threshold, then attempt login from another browser or session | The account remains locked there too |

### Test levels and setup

- **Unit tests:** Check counter increments, threshold handling, reset after successful authentication, and lock-expiry logic.
- **Integration tests:** Verify authentication updates and reads the counter and lock state correctly.
- **UI or end-to-end tests:** Confirm the lockout message and that login remains unavailable while the account is locked.
- Use a dedicated test account and a controllable clock or configurable waiting period to test expiry without long delays.

### Clarify before finalizing

Specify the **waiting-period duration** and whether additional failed attempts during a lock extend or restart it. These details affect expected results and test timing.