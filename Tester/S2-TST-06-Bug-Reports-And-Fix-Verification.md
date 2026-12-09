# Sprint 2 Bug Reports and Fix Verification — S2-TST-06

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-06
- **Branch:** `s2-tst-06-clean`

## Purpose and Test Data

Use this document to record reproducible Sprint 2 defects and verify fixes for the customer list/forms, product list/forms, soft delete/restore, price history, current-price display, and per-action rights (S2-DEV-01 to S2-DEV-08).

The scenarios below are investigation candidates based on the current routes, UI, and documented test fixtures. They are not confirmed defects. Record an actual result only after executing a scenario; do not file a candidate as a bug if it passes.

**History note:** The earlier S2-TST-06 PR [#224](https://github.com/Ras-cymk/POWER-HOUSE-HOPEProject/pull/224) is closed and unmerged, with no test-file changes. Its closure is not evidence that any candidate below is a confirmed defect.

- Use an isolated test database with the current migrations. Before running fixture-based cases, compare the starting counts and records with [SPRINT2_TEST_DATA_ASSUMPTIONS.md](../DBAdminMarkDowns/SPRINT2_TEST_DATA_ASSUMPTIONS.md).
- Prefer the documented demo records. Restore changed rows and their original active/deleted state when a case finishes. Soft-deleted data is not physically removed.
- Use a Superadmin/Admin for deleted-row and write tests, and a separate User account for access-control tests. Grant only the rights named in each case.
- For direct API checks, keep the test account signed in and record the HTTP status and response. Do not include passwords, reset links, or tokens in bug evidence.

## Severity and Priority

- **Severity:** Critical = security breach or unrecoverable data loss; High = data integrity or core workflow blocked; Medium = incorrect behavior with a workable alternative; Low = cosmetic or minor usability issue.
- **Priority:** P1 = fix before relying on the affected workflow; P2 = fix in the next planned work; P3 = schedule when capacity allows.
- Candidate severity and priority are provisional. Confirm them during triage based on reproducibility, impact, and scope.

## Bug Report Template

Copy this entry for each confirmed defect. Replace every prompt with observed information; attach screenshots or sanitized request/response evidence where useful.

### BR-XXX: [Short, specific title]

- **Status:** New / Reproduced / In Fix / Ready for Retest / Verified / Reopened
- **Reporter and date:**
- **Environment:** Branch/build, browser, database fixture, and account role
- **Related task / issue / PR:**
- **Severity / priority:**
- **Preconditions and test data:**
- **Reproduction steps:**
  1. ...
- **Expected behavior:**
- **Actual behavior:** Record the exact result observed, including messages, HTTP status, and whether data changed.
- **Evidence:** Sanitized screenshot, response, or log reference
- **Fix commit / PR:**
- **Fix verification case IDs and result:** Pass / Fail / Blocked / Not run, with date and evidence
- **Regression case IDs and result:**

## Sprint 2 Reproduction Candidates

These entries define where to look for defects. Their actual-result fields are intentionally unfilled until a tester runs them.

### BR-01: Customer search interprets `%` or `_` as wildcards

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-01 and S2-DEV-04
- **Severity / priority:** Medium / P2 (provisional)
- **Preconditions:** Test database has the documented `100% Fresh Foods` and `A_B Trading Co` customer records.
- **Reproduction steps:**
  1. Open Customers and search for `%`.
  2. Repeat with `_`, `inc`, and a no-match term such as `zzzz`.
  3. Repeat a query with a pay-terms filter selected.
- **Expected behavior:** `%` and `_` are literal search characters and each returns only its matching customer; `inc` is case-insensitive; a no-match query shows the empty state. The search and pay-terms filter work together.
- **Actual behavior:** Not yet observed. Record the result count, returned records, and whether the filter was retained.
- **Fix verification:** FV-01
- **Regression checks:** RG-01

### BR-02: Customer with active sales is deleted or receives no useful refusal

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-03
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Superadmin/Admin has `customers.delete`; fixture `C0001` has three active sales.
- **Reproduction steps:**
  1. Open Customers and request Delete for `C0001`.
  2. Confirm the action and record the UI message and API response.
  3. Reload the Active list and inspect the customer's status.
- **Expected behavior:** Deletion is refused with a plain-language explanation that three active sales remain. The customer stays active and its stamp does not change to `DELETE`.
- **Actual behavior:** Not yet observed. Record the exact message/status and whether the row or stamp changed.
- **Fix verification:** FV-02
- **Regression checks:** RG-02

### BR-03: Product delete bypasses active-child protection or cascades to prices

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-06
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Superadmin/Admin has Product and Price delete rights. Fixture `DM0002` has an active price; `DM0008` has one active price and no sale lines.
- **Reproduction steps:**
  1. Try to delete `DM0002` without first deleting its active price.
  2. Inspect the product and price status after the refusal.
  3. For `DM0008`, delete its price first, then delete the product. Restore the product and inspect the price status before restoring the price separately.
- **Expected behavior:** `DM0002` deletion is refused with the active-price count and both rows remain active. `DM0008` can be deleted after its price is soft-deleted; deleting or restoring the product does not silently delete or restore the price.
- **Actual behavior:** Not yet observed. Record the message and both record statuses after each step.
- **Fix verification:** FV-03
- **Regression checks:** RG-02

### BR-04: Price change alters sales that already used the price

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-07
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Superadmin has price add/edit/delete rights. Fixture `NB0005` has a price used by 26 active sale lines.
- **Reproduction steps:**
  1. Open the price history for `NB0005` and identify the row marked Locked / Used by sale lines.
  2. Attempt to edit or delete that row through the UI.
  3. If permitted by the test setup, submit the equivalent direct API request and record the response.
- **Expected behavior:** The UI identifies the row as locked. The server refuses the edit/delete with a conflict response and explains that sales use the price; the price and related sale amounts remain unchanged.
- **Actual behavior:** Not yet observed. Record the response, price before/after, and sale-line count.
- **Fix verification:** FV-05
- **Regression checks:** RG-03

### BR-05: Per-action rights are enforced only by hiding buttons

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-08
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** A regular User has only `products.priceEdit`; the account has no `products.edit`, `products.priceAdd`, or `products.priceDelete` rights.
- **Reproduction steps:**
  1. Sign in as the User and open Products and a product's price history.
  2. Inspect the available Product and Price actions.
  3. Attempt `PATCH /api/products/<prodcode>`, `POST /api/prices`, and `DELETE /api/prices/<prodcode>/<effdate>` directly.
- **Expected behavior:** The user may open the Product module because they hold a Product right, but cannot edit product details, add prices, or delete prices. Those controls are hidden and each unauthorized write is denied with `403`; no data changes.
- **Actual behavior:** Not yet observed. Record visible controls, HTTP statuses, and before/after values.
- **Fix verification:** FV-06
- **Regression checks:** RG-03

### BR-06: Current-price displays include future or deleted prices

- **Status:** Candidate; not yet reproduced
- **Related work:** S2-DEV-08
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Test date is before 2027-01-01 in Philippine time; fixtures `DM0001` and `DM0007` are unchanged.
- **Reproduction steps:**
  1. Compare `DM0001`'s current price in the Products list, product detail, and price history.
  2. Compare `DM0007`'s current price with its Active and Inactive price-history tabs.
- **Expected behavior:** All screens agree on the price effective today. Future-dated and soft-deleted prices do not affect today's price.
- **Actual behavior:** Not yet observed. Record each displayed value, the applicable date, and any discrepancy.
- **Fix verification:** FV-04
- **Regression checks:** RG-01

## Fix Verification Cases

After a developer links a fix commit/PR, run the matching case against that build. Record Pass/Fail/Blocked, the build/commit, date, and sanitized evidence in the bug report.

### FV-01: Verify customer search and filter behavior

- **Preconditions:** Isolated fixture data matches the assumptions document; signed-in user has a Customer right.
- **Steps:**
  1. Search Customers for `%`, `_`, `acme`, `san diego`, and `zzzz`.
  2. Select a pay-terms filter and repeat one matching search.
  3. Sort the results and move between pages if the result set spans more than one page.
- **Expected Result:** `%` returns only `100% Fresh Foods`; `_` returns only `A_B Trading Co`; `acme` returns `D0001`; `san diego` returns three matches; `zzzz` shows no matches. Search, filter, sort, and paging remain consistent and do not treat wildcard characters specially.

### FV-02: Verify active-child customer deletion is refused safely

- **Preconditions:** Superadmin/Admin has `customers.delete`; fixture `C0001` still has three active sales.
- **Steps:**
  1. Request deletion of `C0001` in the UI and confirm.
  2. Record the message and inspect the row in the Active and All views.
  3. Check that the row's status and stamp did not change.
- **Expected Result:** The UI explains that three active sales prevent deletion. `C0001` remains active, no `DELETE` stamp is written, and its related sales remain unchanged.

### FV-03: Verify product deletion guards and independent price history

- **Preconditions:** Superadmin/Admin has Product and Price delete/restore rights; fixture `DM0002` and `DM0008` have not been changed by another test.
- **Steps:**
  1. Attempt to delete `DM0002` while its price is active.
  2. Verify the product and price remain active after the refusal.
  3. Delete the one active price of `DM0008`, then delete `DM0008`.
  4. Restore `DM0008`; verify its price is still deleted. Restore the price separately.
- **Expected Result:** The product with an active price cannot be deleted and the refusal names the child record. `DM0008` can be deleted only after the price is deleted. Product delete/restore does not cascade to the price. After cleanup, both fixture records are active as before.

### FV-04: Verify current price ignores future and deleted prices

- **Preconditions:** Test date is before 2027-01-01 in Philippine time; fixtures `DM0001` and `DM0007` are unchanged.
- **Steps:**
  1. Compare `DM0001`'s current price in the Products list, product detail, and price history.
  2. Inspect its scheduled price dated 2027-01-01.
  3. Compare `DM0007`'s current price with its Active and Inactive price-history tabs.
- **Expected Result:** `DM0001` shows 13.75 as current and 14.50 as scheduled for 2027-01-01 across its screens. `DM0007` shows 12.00 as current; its deleted 99.00 row appears only in Inactive and does not affect the current price. If testing on or after 2027-01-01, update the expected `DM0001` current value using the fixture assumptions.

### FV-05: Verify sales-locked prices and deleted effective dates

- **Preconditions:** Superadmin has Price add/edit/delete rights; fixtures `NB0005` and `DM0007` are unchanged.
- **Steps:**
  1. Confirm the `NB0005` price used by 26 active sale lines is marked Locked.
  2. Attempt to edit and delete that price through the UI; then submit equivalent authenticated API requests.
  3. Attempt to add a `DM0007` price using the deleted fixture date `2026-11-01`.
  4. Reopen price history and compare the affected rows and current prices with their pre-test values.
- **Expected Result:** The UI provides no usable Edit/Delete action for the locked row. The server rejects edits/deletes that would change existing sale amounts with `409` and an explanatory message. The deleted effective date cannot be reused; the response explains that the deleted price must be restored. No failed request changes a price or sale.

### FV-06: Verify per-action authorization at the UI and API

- **Preconditions:** A regular User has only `products.priceEdit`; an Admin/Superadmin can manage the test user's rights. Use an active product and an editable price row.
- **Steps:**
  1. Sign in as the User and open Products and the selected product's price history.
  2. Confirm Product Edit, Add Price, and Delete Price controls are unavailable; confirm Edit Price is shown for the unlocked row without saving a change.
  3. Submit the direct API requests listed in BR-05 while authenticated as that User.
  4. Compare the product and price rows with their pre-test values.
- **Expected Result:** The User can reach the module and sees Edit Price for an eligible row, but cannot edit product details, add a price, or delete a price. Unauthorized requests return `403`, and no unauthorized data changes occur.

## Regression Checks After a Fix

Run the applicable checks even when the reported defect appears isolated. These protect adjacent Sprint 2 behavior.

### RG-01: Customer and product list regression

- **Preconditions:** Starting fixtures are restored; Admin and User accounts have the intended module rights.
- **Steps:**
  1. As User, open Customers and Products and verify only active records are shown, including when `?status=all` is added to the URL.
  2. Search Customers for `D000` and Products for `usb`; apply a valid filter and sort.
  3. As Admin, open the status tabs and verify inactive records are available there.
- **Expected Result:** Searching Customers for `D000` returns seven rows for User and eight on Admin's All tab; `usb` returns one product. Filters and sort remain applied, and a User cannot expose deleted rows by changing the URL.

### RG-02: Soft-delete and restore regression

- **Preconditions:** Admin has delete/restore rights; fixtures `D0001` and `DM0006` are active and have no active children.
- **Steps:**
  1. Soft-delete `D0001` and `DM0006`.
  2. Verify they disappear from the User's active lists and appear as inactive to Admin.
  3. Restore both records and reload the lists.
- **Expected Result:** Both records return to the active lists with a `RESTORE` stamp. Their related data is unchanged and no duplicate key is created.

### RG-03: Authorization and failed-write regression

- **Preconditions:** User holds one Product right but not the specific write right under test. Record target values before testing.
- **Steps:**
  1. Verify the module is accessible while unrelated action controls remain hidden.
  2. Try direct API writes without the corresponding right.
  3. Reload the relevant lists and compare target values.
- **Expected Result:** Each unauthorized action remains denied server-side with `403`; legitimate module access still works and no target record is altered.
