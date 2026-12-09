# Sprint 2 Test Cases — S2-TST-01 Customer Module

- **Tester:** Not specified
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-01
- **Branch:** `s2-tst-01-clean`

## Test Environment & Data
- Run the application against the Sprint 2 test database and sign in with an account that has the customer rights needed for each action (`customers.add`, `customers.edit`, and/or `customers.delete`).
- Admin and Superadmin accounts can see the Active / Inactive / All tabs. Other roles see active customers only.
- Confirm the starting data matches `DBAdminMarkDowns/SPRINT2_TEST_DATA_ASSUMPTIONS.md` before relying on its expected counts. Restore changed fixture records after testing.
- For create/edit/delete tests, use a unique customer number of 1–5 letters or digits and a name beginning with `TEST`. Confirm the number is unused first. Customer deletion is a soft-delete; deleted numbers remain reserved, so do not reuse them.
- Customer number is limited to 5 characters, name to 20, address to 50, and pay terms to `COD`, `30D`, or `45D`.

## TC-01: Create a Customer with Valid Data
- **Preconditions:** Signed in with `customers.add`; the customer list is accessible; a unique test customer number is available.
- **Steps:**
  1. Open **Customers** and select **Add Customer**.
  2. Enter the unique customer number, a name beginning with `TEST`, an address, and one supported pay term (for example `30D`).
  3. Select **Add Customer**.
- **Expected Result:** The customer is created, the list searches for its customer number, and a success note is shown. The row displays the submitted customer number, name, address, and pay terms. No duplicate row is created.

## TC-02: Reject Missing Required Customer Fields
- **Preconditions:** Signed in with `customers.add`; **Add Customer** is open.
- **Steps:**
  1. For each required field (customer number, name, address, and pay terms), fill the other fields with valid data, leave that field blank, and attempt to submit.
  2. If verifying server-side validation, repeat with an authenticated `POST /api/customers` request, omitting one required field from the JSON body each time.
- **Expected Result:** The browser blocks an empty required field, or the API responds with HTTP 400 and a field-specific validation error. No customer is created and the list remains unchanged.

## TC-03: Reject Invalid or Over-Limit Customer Data
- **Preconditions:** Signed in with `customers.add`; use an authenticated API client/session for values the form's input limits prevent entering.
- **Steps:**
  1. Submit separate `POST /api/customers` requests using otherwise valid data but change one field per request to an invalid value: customer number `A-1` (non-alphanumeric), a 21-character name, a 51-character address, or pay term `60D`.
  2. Optionally enter a customer number longer than 5 characters in the UI and attempt submission.
- **Expected Result:** Each invalid API request responds with HTTP 400 and an error for the relevant field. The UI prevents entering more than the displayed maximum. No invalid customer is saved.

## TC-04: View, Search, and Filter Customers
- **Preconditions:** Signed in with access to the customer list; Sprint 2 fixture data is at its documented starting state. For exact counts, select the Active tab when signed in as Admin/Superadmin.
- **Steps:**
  1. Open **Customers** and confirm the list, customer details, and result count are displayed.
  2. Search `acme`; then search `san diego`; then search `zzzz`.
  3. Search `inc`, then `INC`; search `%` and `_`.
  4. Clear the search, choose a pay term, and submit the filter.
  5. As Admin/Superadmin, compare the Active, Inactive, and All tabs; as a non-admin role, try requesting the inactive status.
- **Expected Result:** Search matches customer number, name, or address without case sensitivity. With documented fixtures, `acme` returns D0001, `san diego` returns 3 active customers, `inc` and `INC` each return 10 active customers, and `zzzz` returns no customers. `%` returns only `100% Fresh Foods`, and `_` returns only `A_B Trading Co`. A pay-term filter shows only matching rows. Admin/Superadmin can switch status tabs; other roles see active rows only, even when requesting inactive status.

## TC-05: Update Customer Details
- **Preconditions:** Signed in with `customers.edit`; an active test customer exists (the customer created in TC-01 may be used).
- **Steps:**
  1. Find the test customer and select **Edit**.
  2. Change its name, address, and pay terms to other valid values, then select **Save changes**.
  3. Reopen **Edit** for the same row.
- **Expected Result:** A success note is shown and the list displays the updated values. Reopening Edit shows the saved values. The customer number remains unchanged and cannot be edited.

## TC-06: Reject Invalid Customer Updates
- **Preconditions:** Signed in with `customers.edit`; an active test customer exists. Record its current values.
- **Steps:**
  1. In the UI, clear a required field and attempt to save.
  2. Using an authenticated API client/session, submit separate `PATCH /api/customers/<customer-number>` requests with an invalid pay term and a 21-character name.
  3. Reload or reopen the customer.
- **Expected Result:** The UI blocks missing required values; each invalid API update responds with HTTP 400 and a field-specific error. The customer retains its original values and remains active.

## TC-07: Delete (Deactivate) a Customer Without Sales
- **Preconditions:** Signed in with `customers.delete`; an active test customer exists and has no sales.
- **Steps:**
  1. On the Active customer list, select **Delete** for the test customer.
  2. Confirm the dialog names the intended customer, then confirm **Delete**.
  3. As Admin/Superadmin, open the Inactive tab and search for the customer. As a non-admin, search the active list.
- **Expected Result:** The customer is removed from the active list and a success note is shown. Admin/Superadmin can find it on Inactive with a DELETE stamp; non-admin roles cannot see the deleted row. The record is deactivated, not physically removed.

## TC-08: Block Deletion When a Customer Has Active Sales
- **Preconditions:** Signed in with `customers.delete`; fixture data is at its documented starting state. Customer C0001 has 3 active sales.
- **Steps:**
  1. Find C0001 and select **Delete**.
  2. Confirm the deletion.
- **Expected Result:** Deletion is refused with a clear message that 3 active sales still exist. C0001 remains active and its details are unchanged.

## TC-09: Restore a Deleted Customer
- **Preconditions:** Signed in as Admin/Superadmin with `customers.delete`; an inactive test customer exists (for example, the customer deleted in TC-07).
- **Steps:**
  1. Open the Inactive tab and select **Restore** for the test customer.
  2. Confirm the restore, then search for the customer on the Active tab.
- **Expected Result:** The customer becomes active and appears on the Active tab with its saved details. The audit stamp starts with RESTORE. The customer number remains the same.
