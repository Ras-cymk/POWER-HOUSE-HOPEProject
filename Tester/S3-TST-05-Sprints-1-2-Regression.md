# Sprint 1–2 Regression Test Cases — S3-TST-05

**Tester:** Sibulo, Michael  
**Sprint:** Sprint 3  
**Task ID:** S3-TST-05  
**Branch:** `s3-tst-05`  
**Target:** `main`

## 1. Scope & Objective

Verify that Sprint 1 authentication, navigation, and access controls and Sprint 2 customer, product, price-history, soft-delete, and per-right permission workflows still work after Sprint 3 changes.

## 2. Test Environment & Data

- Use the application and database configured for the regression run, with the Sprint 1–2 migrations and demo data applied.
- Use a Superadmin or Admin account for setup and fixture checks. Use separate approved User accounts for permission tests.
- Before changing fixtures, confirm the Sprint 2 baseline: Customers 89 active / 1 inactive / 90 total; Products 64 / 1 / 65; Price rows 89 / 1 / 90.
- Use the fixtures in the [Sprint 2 test-data guide](../DBAdminMarkDowns/SPRINT2_TEST_DATA_ASSUMPTIONS.md). If the starting counts or fixture states differ, restore the test database before continuing.
- Test-created records cannot be hard-deleted. Use unique `TEST`-prefixed identifiers in a disposable/resettable environment, and restore changed fixture records after testing.
- Today’s price is evaluated in Philippine time. `DM0001` has a scheduled price of 14.50 from 2027-01-01; before that date, the expected current price is 13.75.

## 3. Test Cases

### TC-01: Registration, approval, login, navigation, and logout

- **Preconditions:** The public landing page is available. An Admin or Superadmin can approve users. The test email is not already registered.
- **Steps:**
  1. Register a new account with valid first name, last name, and email.
  2. Try to sign in before approval.
  3. Approve the account as a Superadmin, set its password using the provided link, then sign in.
  4. Open the Home page and each module available to the account; sign out and revisit a protected page.
  5. Try signing in with an incorrect password.
- **Expected Result:** Registration creates a pending account; pending sign-in is refused with a clear message. After approval and password setup, sign-in succeeds and navigation reflects the account’s granted access. Sign-out ends the session and protected pages require sign-in again. Invalid credentials are rejected without exposing whether an account exists or crashing the application.

### TC-02: Customer search, view, and edit

- **Preconditions:** Sign in with `customers.edit`. Active Sprint 2 demo data is present.
- **Steps:**
  1. Search for `acme`, then search for `%` and `_`.
  2. Filter customers by pay terms and sort by customer number or name.
  3. Open Edit for `D0001`; change its name, address, or pay terms and save.
  4. Reload/search for `D0001`, verify the change, then restore its original values.
- **Expected Result:** Search is case-insensitive, matches the customer number/name/address, and treats `%` and `_` as literal characters (`acme` and `%` each return only their matching demo customer; `_` returns only `A_B Trading Co`). Filters and sorting show the matching rows. The edit persists, the customer number remains unchanged, and restoring the original values leaves the fixture ready for later cases.

### TC-03: Customer creation and validation

- **Preconditions:** Sign in with `customers.add`. Use a disposable/resettable database and a unique, unused customer number (1–5 letters or digits).
- **Steps:**
  1. Create a customer with a valid number, name, address, and pay term (`COD`, `30D`, or `45D`).
  2. Search for the new customer and verify its saved values.
  3. Submit the form with required fields blank, a number containing punctuation or more than 5 characters, a name over 20 characters, an address over 50 characters, and an unsupported pay term.
  4. Try creating a duplicate of the new customer number, including a different letter case.
- **Expected Result:** Valid data creates one customer and it can be found in search. Invalid or missing values show field-level validation and do not create or alter a record. The duplicate is rejected with a clear message; identifiers are normalized consistently. The test-created record remains in the database, so reset/restore the test environment rather than attempting a hard delete.

### TC-04: Product search, view, create, and edit

- **Preconditions:** Sign in with `products.add` and `products.edit`. Sprint 2 demo data is present.
- **Steps:**
  1. Search for `widget`, `usb`, and a non-matching term such as `zzzz`; filter by unit and sort by description.
  2. Open `DM0001` and verify its current price and recent price history.
  3. Using `products.add`, create a unique test product with a valid code (1–6 letters or digits), description (up to 30 characters), and allowed unit (`pc`, `ea`, `mtr`, `pkg`, or `ltr`).
  4. Edit its description and unit; attempt to submit with a missing description/unit or an unsupported unit.
- **Expected Result:** Search and filters return the expected products (`widget` returns `DM0001`; `usb` returns one match; `zzzz` returns none). The product view agrees with the product list. A new product is created without a price (shown as a dash); valid edits persist, and invalid or missing fields are rejected without changing the saved record. Product code is not editable.

### TC-05: Price history, current price, and validation

- **Preconditions:** Sign in with `products.priceAdd` and `products.priceEdit`. An Admin has prepared two active test products with no existing prices or sales.
- **Steps:**
  1. Open the price history for `DM0001`; verify its entries are ordered by effective date and marked past/current/scheduled appropriately.
  2. Verify the product list/detail shows the price effective today: 13.75 before 2027-01-01, or 14.50 on/after that date.
  3. Add a valid future-dated price to a disposable test product and verify it appears as scheduled without changing today’s price. Add a valid price for today or a past date on another disposable product and verify the current price updates according to the effective date.
  4. Try a missing or invalid date, missing/non-numeric/zero/negative price, more than two decimal places, and a duplicate effective date for the same product.
  5. Open `DM0007` and verify its deleted 99.00 price is excluded from active history/current price and appears on the Inactive tab for an Admin or Superadmin.
- **Expected Result:** Active price rows display in chronological order with the correct effective period; the current price is consistent between product list, product detail, and price history. Future prices do not take effect early. Invalid values and duplicate dates are rejected with clear validation and do not change history. Deleted prices do not affect the current price and are visible only in the appropriate inactive view.

### TC-06: Soft delete, restore, and active-child protections

- **Preconditions:** Use an Admin or Superadmin with the relevant Add and Delete rights; confirm the named fixtures are in their expected active/inactive states.
- **Steps:**
  1. Delete customer `D0001`, verify it leaves the Active list and appears on the Inactive tab, then restore it.
  2. Attempt to delete customer `C0001` (three active sales).
  3. Attempt to delete product `DM0002` (one active price) and `NB0005` (active sale lines).
  4. Delete product `DM0006` (no price or sales), verify it appears inactive, then restore it.
  5. Attempt to create a customer using deleted customer number `D0004` and a product using deleted product code `DM0004`.
- **Expected Result:** Successful deletes/restores are soft state changes: rows move between Active/Inactive views and can be restored without losing their data. `C0001` deletion is refused with the active-sales reason; product deletion is refused while active prices or sale lines remain, with a clear reason. Restored fixtures are active again. A deleted identifier cannot be reused as a new record; the user is directed to restore it instead.

### TC-07: Customer per-right enforcement

- **Preconditions:** As an Admin or Superadmin, configure an approved User account with exactly one Customer right at a time. Use disposable test data for add/edit/delete actions.
- **Steps:**
  1. Grant only `customers.add`; sign in as the User and verify Add Customer is available. Create a valid test customer.
  2. Remove that right and grant only `customers.edit`; verify Edit is available and update an existing test customer.
  3. Remove that right and grant only `customers.delete`; verify Delete is available and delete an eligible test customer. Sign in as an Admin or Superadmin with `customers.delete` and restore it.
  4. For each action, revoke its right and replay the direct API request; also try another write action whose right is not granted.
- **Expected Result:** Only the action matching the granted right is offered and succeeds. Each action without its right is refused server-side (403) and does not change data. The Customer list is accessible when the User has at least one Customer right; with no Customer rights, the module/page is denied. Restore requires the Delete right and a role allowed to see deleted records.

### TC-08: Product per-right enforcement

- **Preconditions:** Configure an approved User with exactly one Product right at a time. Use disposable test data and a product with no active dependent records for deletion.
- **Steps:**
  1. Grant only `products.add`; verify Add Product works, while Edit and Delete controls/actions are unavailable.
  2. Grant only `products.edit`; verify an existing product can be edited but not added or deleted.
  3. Grant only `products.delete`; verify an eligible product can be deleted but not added or edited. Sign in as an Admin or Superadmin with `products.delete` and restore it.
  4. For each action, revoke its right and replay the direct API request; also try another write action whose right is not granted.
- **Expected Result:** UI controls and server enforcement match the granted right. Calls without the corresponding right return 403 and preserve data. Product and price-history pages are accessible only when the User has at least one Product-module right; with no Product rights, direct page/API access is denied. Restore requires the Delete right and a role allowed to see deleted records.

### TC-09: Price Add/Edit/Delete per-right enforcement

- **Preconditions:** Configure an approved User with exactly one of `products.priceAdd`, `products.priceEdit`, or `products.priceDelete` at a time, retaining another Product right so the User can access the module. Use a disposable product and prices not used by sales.
- **Steps:**
  1. With only `products.priceAdd`, add a valid price; attempt to edit and delete a price.
  2. With only `products.priceEdit`, edit a price; attempt to add and delete a price.
  3. With only `products.priceDelete`, delete an eligible price; sign in as an Admin or Superadmin with `products.priceDelete` to restore it. Attempt to add and edit a price.
  4. For each action, revoke its right and replay the direct API request; also try each other write action whose right is not granted.
- **Expected Result:** Only the matching price action is available and succeeds. Each ungranted Add/Edit/Delete request is denied server-side (403) without changing the history. Price-history viewing has no separate view right: it is available to users with access to the Product module. A price used by active sales remains locked even when the User has the relevant write right.

## 4. Exit Criteria

- All cases pass, or each failure is logged with the case ID, test data, reproduction steps, actual result, and expected result.
- Fixture records changed during testing are restored, and any test-created records are documented for the database reset/cleanup.
