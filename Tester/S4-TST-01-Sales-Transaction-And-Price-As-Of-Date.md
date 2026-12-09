# Sprint 4 Test Cases — S4-TST-01

**Tester:** Sibulo, Michael
**Sprint:** Sprint 4
**Task ID:** S4-TST-01
**Branch:** `s4-tst-01`

## Test Data and Preconditions

- Use an isolated or resettable test database. Sales and sale items are retained as records; deleting them only deactivates them.
- Use an account with `sales.add`, `sales.detailView`, and `sales.detailAdd` rights to create sales and add items. A Sales-accessible account can view and search the sales list.
- Confirm the demo fixtures are present and active: customer `D0001` (Acme Corp), employee `E0001` (hired 2026-01-05), and products `DM0001`, `DM0002`, and `DM0005`.
- Price fixtures used below: `DM0001` is 12.50 from 2026-01-01 and 13.75 from 2026-06-01; `DM0002` is 48.50 from 2026-02-01; `DM0005` is 2.35 from 2026-10-05. `DM0006` has no price history.
- Transaction numbers are assigned automatically. Record each created number; do not assume a particular next number.

## TC-01: Create a Valid Sales Transaction
- **Preconditions:** Test Data and Preconditions are satisfied; the user has `sales.add`.
- **Steps:**
  1. Open **Sales** and select **New Sale**.
  2. Enter sale date `2026-10-15`, choose customer `D0001` and salesperson `E0001`, then submit.
  3. Record the transaction number and open the resulting sale page.
- **Expected Result:** The sale is created once with a unique, automatically assigned `TR` number followed by six digits. The page shows the chosen date, customer, and salesperson; it starts with no items and a total of 0.00.

## TC-02: Resolve Price on and Around Effective-Date Changes
- **Preconditions:** Test Data and Preconditions are satisfied; `DM0001` is active. The user can create a sale and add sale details.
- **Steps:**
  1. Create a sale dated `2026-05-31` for `D0001` and `E0001`; add `DM0001` with quantity `2`.
  2. Create a second sale dated `2026-06-01` for the same customer and salesperson; add `DM0001` with quantity `2`.
  3. Review the unit price and amount for each item.
- **Expected Result:** On `2026-05-31`, the item uses the last price effective on or before that date: 12.50 per unit and 25.00 total. On `2026-06-01`, the new effective price applies inclusively: 13.75 per unit and 27.50 total. Each sale uses its own sale date, not today's price.

## TC-03: Calculate Line Amounts and Transaction Total
- **Preconditions:** Test Data and Preconditions are satisfied; create a sale dated `2026-10-15` for `D0001` and `E0001`.
- **Steps:**
  1. Add `DM0001` (`pc`) with quantity `3`.
  2. Add `DM0005` (`mtr`) with quantity `1.25`.
  3. Add `DM0002` (`pc`) with quantity `1`.
  4. Review the item rows, sale detail total, and Sales list total.
- **Expected Result:** The line amounts are 41.25 (`3 × 13.75`), 2.94 (`1.25 × 2.35`, rounded to two decimal places), and 48.50 (`1 × 48.50`). The sale shows three items and a total of 92.69. The Sales list displays the same total.

## TC-04: Reject a Product Without a Price on the Sale Date
- **Preconditions:** Test Data and Preconditions are satisfied; create a sale dated `2026-10-15` and open its **Add Item** form.
- **Steps:**
  1. Check how `DM0006` appears in the product list.
  2. Attempt to add it using the UI if selectable. Also send an authorized request to `POST /api/sales/<transno>/items` with `{"prodcode":"DM0006","quantity":"1"}`.
  3. Review the response and sale totals.
- **Expected Result:** The UI identifies `DM0006` as having no price on the sale date and does not allow it to be selected. The server rejects the request with a clear no-price error; no item is added and the sale total remains unchanged.

## TC-05: Validate Required and Invalid Transaction Fields
- **Preconditions:** Test Data and Preconditions are satisfied. Submit invalid cases through the New Sale form or authorized `POST /api/sales` requests.
- **Steps:**
  1. Submit with the sale date, customer, or salesperson omitted; verify each missing field is identified.
  2. Submit an impossible date (for example, `2026-02-30`), a malformed customer/employee code, and a date later than today in separate attempts.
  3. Submit a sale dated `2026-01-04` with `E0001`, then one dated `2026-09-01` with `E0002` (separated on `2026-08-31`).
- **Expected Result:** Missing and malformed values are rejected with field-specific validation and no sale is created. Impossible and future dates are rejected. The server rejects `E0001` before the hire date and `E0002` after the separation date, even if client-side filtering is bypassed.

## TC-06: Validate Sale Item Inputs and Duplicate Products
- **Preconditions:** Test Data and Preconditions are satisfied; create an active sale dated `2026-10-15`.
- **Steps:**
  1. Attempt to add `DM0001` with a missing, non-numeric, zero, negative, or more-than-two-decimal-place quantity.
  2. Attempt to add `DM0001` with a fractional quantity such as `1.5`; it is counted per `pc`.
  3. Add `DM0001` once with a valid whole quantity, then try to add the same product to the sale again.
- **Expected Result:** Invalid quantities and fractional whole-unit quantities are rejected with a clear field error and do not change the sale. The duplicate product is refused with a message to edit the existing line instead; only one active line for `DM0001` remains.

## TC-07: View, Search, and Confirm Saved Transaction Data
- **Preconditions:** Complete TC-02 and TC-03 and record their transaction numbers.
- **Steps:**
  1. In the Sales list, search separately by a recorded transaction number and by `D0001` or `Acme`.
  2. Filter the list to a date range containing one test sale.
  3. Open each result, refresh the page, and compare the date, customer, item prices, line amounts, and total with the values in TC-02 and TC-03.
- **Expected Result:** Searches and the date filter return the matching active transactions. Each sale page and refreshed page retain the correct saved details and sale-date prices. The Sales list and sale page totals agree.
