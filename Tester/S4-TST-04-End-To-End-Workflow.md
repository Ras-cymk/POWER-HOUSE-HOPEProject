# Sprint 4 End-to-End Test Cases — S4-TST-04

**Tester:** Sibulo, Michael
**Sprint:** Sprint 4
**Task ID:** S4-TST-04
**Branch:** `s4-tst-04`

## Test Data and Preconditions

- Use an isolated or resettable test database. App users and sales are retained; they cannot be hard-deleted. Use a fresh, unique email for every run and record generated transaction and receipt numbers.
- Have a seeded Superadmin account and a controlled test mailbox or mail catcher. If SMTP is not configured, the app prints the set-password link in the Flask terminal; use that local development path rather than a real user's mailbox.
- Confirm active customer `D0001`, employee `E0001` (hired `2026-01-05`), and product `DM0001` are present. `DM0001` costs 12.50 from `2026-01-01` and 13.75 from `2026-06-01`.
- Use sale date `2026-05-31`, which is on or after E0001's hire date and before the product's next price change. Capture D0001's Customer Balances values before the test; use a clean fixture period with no other sales on this date or compare the changes against that baseline.
- Create the new account with a unique email such as `e2e.s4-tst-04.<unique>@example.test`. Do not reuse a previous registration because the email and account remain in the database.

## TC-01: Register a Pending User
- **Preconditions:** The tester is signed out and the landing page is open.
- **Steps:**
  1. Select **Register** and enter a first name, last name, and unique test email.
  2. Submit the registration and record the email used.
  3. As a Superadmin, open **User Management** and find the new account.
  4. Attempt to sign in before approval and password setup.
  5. In a separate attempt, submit registration with a missing field, malformed email, and the same email again.
- **Expected Result:** Registration succeeds with a confirmation to wait for approval. User Management shows one account with role **User** and status **Pending approval**. The account has no password yet and cannot sign in. Invalid input is rejected; duplicate email is refused without creating another account. Sending extra client fields such as `role_code: "admin"` or `account_status: "active"` does not change the default role or pending status.

## TC-02: Approve the Account and Set Its Password
- **Preconditions:** TC-01 created a pending account; a Superadmin is signed in.
- **Steps:**
  1. In User Management, approve the pending test account.
  2. Retrieve its one-time set-password link from the controlled mailbox, or from the Flask terminal if SMTP is not configured.
  3. Open the link, enter a matching password of at least 8 characters and no more than 72 bytes, and save it.
  4. Try an invalid password (too short or mismatched confirmation), then try to reuse the successful link.
  5. As a non-Superadmin Admin, attempt to approve a different pending test account if one is available.
- **Expected Result:** Approval changes the account status to **Active** and sends a one-time link that expires after 7 days. A valid password is saved and the user is directed to sign in. Invalid password input and a reused/expired link are rejected without changing the saved password. An Admin cannot approve a pending account; the server denies the request.

## TC-03: Assign Only the Rights Needed for the Workflow
- **Preconditions:** The account is approved; a Superadmin is signed in. The test user has not yet started a session.
- **Steps:**
  1. Open **Rights** for the test user.
  2. Grant exactly `sales.add`, `sales.detailView`, `sales.detailAdd`, `sales.edit`, `reports.topProducts`, and `reports.topSales`; save.
  3. Reopen Rights and confirm the same six rights remain selected and unrelated rights remain off.
  4. As a negative check, submit an unknown right code through the authorized rights API; then reload the saved rights.
  5. As the test user, request User Management and the Top Customers report directly.
- **Expected Result:** The six selected rights persist, and unselected rights stay revoked. The unknown right is rejected without changing the saved set. A regular User cannot manage users; the ungranted Top Customers report is denied. The Sales item rights work together because `sales.detailView` is also granted.

## TC-04: Sign In and Create a Backdated Sale
- **Preconditions:** TC-02 and TC-03 are complete; the test user has a password and the six specified rights.
- **Steps:**
  1. Sign in as the test user and confirm the navigation shows Sales and Reports, but not unrelated modules.
  2. In Sales, create a sale dated `2026-05-31` for customer `D0001` and salesperson `E0001`.
  3. Record the generated transaction number. Add `DM0001` with quantity `4`.
  4. Inspect the item price and sale total.
  5. Attempt to delete the sale through its API route, despite the user not having `sales.delete`.
- **Expected Result:** Sign-in succeeds and only modules with granted rights appear. The new sale receives a unique automatic `TR` number. `DM0001` is priced at 12.50 because the sale date is before the `2026-06-01` price change; the line and sale total are 50.00. The direct delete attempt is denied with HTTP 403 and the sale remains active.

## TC-05: Record a Payment and Confirm the Balance
- **Preconditions:** TC-04 created an active sale with a total of 50.00 and no payments. The test user has `sales.edit`.
- **Steps:**
  1. Record a payment of 20.00 dated `2026-05-31`.
  2. Record the generated receipt number and inspect the sale detail page.
  3. Attempt a payment of 30.01, then `0` and `-1`, in separate requests using an otherwise valid payment date.
  4. Refresh the sale and check its payment history and status.
- **Expected Result:** The valid payment receives a unique automatic `OR` number. Paid is 20.00, balance is 30.00, and status is **Partial**. Amounts above the balance, zero, and negative values are rejected with clear validation; no extra receipts are created and the balance remains 30.00.

## TC-06: Run Permitted Reports with Filters and Save a PDF
- **Preconditions:** TC-05 is complete; the user has `reports.topProducts` and `reports.topSales`, but not `reports.topCustomers`.
- **Steps:**
  1. Open **Top Products** with From and To both set to `2026-05-31` and Top N set to `1`.
  2. Open **Top Sales** with the same date range and Top N.
  3. Try Top N `0` and an invalid From date; observe the report's validation notices.
  4. Request `/reports/top-customers` directly.
  5. From Top Sales, select **Print / Save as PDF** and save the report using the browser's PDF destination.
- **Expected Result:** The date range includes the test sale. Top Products ranks `DM0001` with quantity `4` and historical revenue `50.00`; Top Sales shows the recorded transaction at 50.00, paid 20.00, balance 30.00, and status **Partial**. Top N `0` is normalized to 1 with a warning; an invalid date is treated as an open bound with a warning. Top Customers is denied with HTTP 403. Print preview and PDF retain the report title, run information, filter summary, and report data while hiding navigation, filters, and buttons. No separate CSV/Excel export is provided by the current report UI.

## TC-07: Confirm Customer Balance, Persistence, and Logout
- **Preconditions:** TC-04 through TC-06 are complete; D0001's starting balance values were captured.
- **Steps:**
  1. Open Customer Balances and search for `D0001`.
  2. Compare its total sales, paid amount, and balance with the baseline and this test transaction.
  3. Refresh the sale and both report pages; then log out.
  4. Request the saved sale and report URLs without signing in.
  5. Sign in again as the test user and revisit the sale and permitted reports.
- **Expected Result:** D0001's totals include the new sale and payment; against a zero baseline for this test sale, sales increase by 50.00, paid by 20.00, and balance by 30.00. The transaction, payment, balance, and report results persist after refresh and a new login. Logout clears access; protected pages redirect to sign-in until the user authenticates again.
