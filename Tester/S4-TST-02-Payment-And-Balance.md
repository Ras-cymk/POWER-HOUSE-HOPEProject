# Sprint 4 Test Cases — S4-TST-02

**Tester:** Sibulo, Michael
**Sprint:** Sprint 4
**Task ID:** S4-TST-02
**Branch:** `s4-tst-02`

## Test Data and Preconditions

- Use an isolated or resettable test database. Payments cannot be hard-deleted; deleting a payment deactivates it.
- Do not change the original sample sales or receipts. Create separate test sales and record their generated transaction and receipt numbers.
- Use an account with `sales.add`, `sales.detailView`, `sales.detailAdd`, and `sales.edit` to set up sales and record payments. Use an Admin or Superadmin with `sales.delete` to delete or restore payments.
- Fixture for each standard test sale: active customer `D0001`, active employee `E0001` (hired 2026-01-05), sale date `2026-10-15`, active product `DM0002` (price 48.50 from 2026-02-01), quantity `2`. The sale total is 97.00. Create a fresh sale for each test case that changes payments or items.
- Choose payment dates on or after the sale date and no later than today in Philippine time. Receipt numbers are assigned automatically as `OR` followed by six digits; do not assume a particular next number.
- The application has no separate credit/refund workflow. Payment amounts must be positive; the Customer Balances screen has an “overpaid” filter for any pre-existing negative customer balance.

## TC-01: Record a Full Payment
- **Preconditions:** Create a standard test sale; its total is 97.00, it has no payments, and its status is **Unpaid**.
- **Steps:**
  1. Open the sale and select **Record Payment**.
  2. Enter payment date `2026-10-15` and amount `97.00`; submit.
  3. Record the generated receipt number, then refresh the sale page.
- **Expected Result:** One receipt is created with an automatically assigned `OR` number. Paid is 97.00, balance is 0.00, and the status changes from **Unpaid** to **Paid**. The values persist after refresh and the Record Payment action is no longer available.

## TC-02: Record Multiple Partial Payments
- **Preconditions:** Create a fresh standard test sale with a total of 97.00 and no payments.
- **Steps:**
  1. Record a payment of 40.00 dated `2026-10-15`.
  2. Check the sale balance and status.
  3. Record a second payment of 57.00 dated `2026-10-16`.
  4. Review the payment history, paid total, balance, and status.
- **Expected Result:** After the first receipt, paid is 40.00, balance is 57.00, and status is **Partial**. After the second, paid is 97.00, balance is 0.00, and status is **Paid**. Both receipts remain in history in date order, with the correct amounts and distinct automatically assigned numbers.

## TC-03: Reject Invalid, Excessive, or Refund-Style Amounts
- **Preconditions:** Create a fresh standard test sale with a total of 97.00 and no payments. For amount-validation attempts, use valid payment date `2026-10-15`. Submit each case separately through the form or an authorized `POST /api/sales/<transno>/payments` request.
- **Steps:**
  1. Submit an empty amount, non-numeric text, `0`, `-1`, and an amount with more than two decimal places (for example `1.001`).
  2. Submit `97.01`, which is greater than the current balance.
  3. Submit a negative amount such as `-10.00` as a refund/credit attempt.
- **Expected Result:** Each request is rejected with a clear validation message; the over-balance request explains that payment cannot exceed the 97.00 balance. No receipt is created and the sale remains unpaid with a 97.00 balance. Negative amounts do not create a refund or customer credit.

## TC-04: Reject Invalid Payment Dates
- **Preconditions:** Create a fresh standard test sale dated `2026-10-15` with a total of 97.00 and no payments.
- **Steps:**
  1. Submit amount `1.00` with a missing date and with an impossible date (for example, `2026-02-30`).
  2. Submit amount `1.00` with payment date `2026-10-14`, before the sale.
  3. Submit amount `1.00` with a date tomorrow in Philippine time.
- **Expected Result:** The missing and impossible dates are rejected with field validation. A date before the sale and a future date are rejected with clear explanations. No payment is recorded and the balance remains 97.00.

## TC-05: Payment Availability for Empty and Fully Paid Sales
- **Preconditions:** Have one active sale header for `D0001` and `E0001` with no items, and one separate standard test sale fully paid as in TC-01.
- **Steps:**
  1. Open the sale with no items and inspect its balance status and payment actions. Attempt an authorized payment request with date `2026-10-15` and amount `1.00`.
  2. Attempt an authorized payment request with date `2026-10-15` and amount `0.01` against the fully paid sale.
- **Expected Result:** The empty sale shows **No items**, has a 0.00 balance, and offers no Record Payment action; the server rejects the request because the sale has no items. The fully paid sale accepts no additional payment; the server returns a clear already-fully-paid response and its paid amount and balance remain unchanged.

## TC-06: Cancel, Correct, and Restore a Payment
- **Preconditions:** Create a fresh standard test sale with a total of 97.00 and no payments. Use an Admin or Superadmin with `sales.delete`.
- **Steps:**
  1. Record a payment of 40.00 dated `2026-10-15` and note its receipt number.
  2. Delete that payment using the confirmation dialog.
  3. Record a corrected payment of 35.00 dated `2026-10-16`; note its receipt number.
  4. As an Admin or Superadmin, restore the original 40.00 receipt.
  5. Refresh the sale and inspect its payment history and balance.
- **Expected Result:** Deleting the first receipt deactivates it rather than erasing it, returning the sale to **Unpaid** with a 97.00 balance. The corrected receipt gets a different number; with it active, paid is 35.00 and balance is 62.00. Restoring the original receipt reactivates it, so active paid becomes 75.00 and balance becomes 22.00 (**Partial**). The history shows correct active/inactive states and totals after refresh.

## TC-07: Recalculate Balance After Sale-Item Changes
- **Preconditions:** Create a fresh standard test sale with `DM0002` quantity `2` (total 97.00), no payments, and record a payment of 50.00 dated `2026-10-15`. The user also has `sales.detailEdit`.
- **Steps:**
  1. Confirm paid is 50.00, balance is 47.00, and status is **Partial**.
  2. Edit the item quantity from `2` to `3`.
  3. Attempt to reduce the quantity to `1`, which would make the sale total 48.50—less than the 50.00 already paid.
- **Expected Result:** After increasing the quantity, the sale total is 145.50 and the balance recalculates to 95.50; status remains **Partial**. The decrease is refused because it would make payments exceed the new total. The quantity, total, paid amount, and balance remain at their last valid values.

## TC-08: Verify Transaction and Customer Balance Views
- **Preconditions:** Complete the payment tests above with all test sales assigned to `D0001`; capture the customer's starting values in Customer Balances before testing. Avoid concurrent changes to the test data.
- **Steps:**
  1. In the Sales list, filter by **No items**, **Unpaid**, **Partly paid**, **Paid**, and **Still owing** while the test transactions are in those states.
  2. Search Customer Balances for `D0001`; compare its total sales, total paid, total balance, and number of sales still owing with the active test transactions and the captured baseline.
  3. If the environment has a pre-existing customer with a negative balance, select **Paid more than they bought** and verify that customer appears. Also check that the rejected negative payment from TC-03 did not create an overpaid result.
- **Expected Result:** Sales-list filters include only transactions matching the selected payment status; the balance shown agrees with the sale detail page. Customer totals reflect active sale totals minus active payments, and update after payment deletion/restoration or item changes. The overpaid filter reflects existing negative customer balances only; the payment workflow itself does not create a credit/refund.
