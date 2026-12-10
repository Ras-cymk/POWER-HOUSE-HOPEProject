# Sprint 4 Full Regression Test Cases — S4-TST-05

**Tester:** Sibulo, Michael
**Sprint:** Sprint 4
**Task ID:** S4-TST-05
**Branch:** `s4-tst-05`

## Test Data and Preconditions

- Run against a test database with the current migrations applied. Prefer an isolated or resettable database: users and business records are retained, and Delete/Restore is a soft-delete workflow, not permanent cleanup. Never use production data.
- Have a seeded Superadmin account and a controlled test mailbox or mail catcher. If SMTP is not configured, approval and password-setting links are printed in the Flask terminal.
- Use a Superadmin for setup, an Admin with assigned module rights for CRUD and inactive-record checks, and a regular User with a deliberately limited rights set for access-denial checks. Superadmins bypass per-right checks and are not suitable as the only test operator.
- Generate and record unused test codes for customers (up to 5 letters/digits), products (up to 6), departments (up to 3), jobs (up to 4), and employees (up to 5). Create these records in the cases below. Use separate childless records for successful delete/restore checks and records with active children for blocked-delete checks.
- Add prices of **10.00 effective 2025-01-01** and **12.00 effective 2025-04-01** to the test product in TC-03. Create the active salesperson in TC-04 with hire date **2024-01-01** and no separation date. These dates are in the past; if using equivalent dates, record them and keep the same ordering.
- Create the two test sales in TC-06 for the test customer and product: one dated **2025-03-31** and one dated **2025-04-01**, each with quantity **2**. Expected totals are **20.00** and **24.00**, respectively. The employee's hire date precedes both sale dates.
- For HR and report checks, create two departments and two jobs in TC-04. Add job-history rows for the active employee effective **2024-01-01** and **2025-04-01** in TC-05, with salaries **60,000.00** and **70,000.00**. Also create a separate employee with a valid past separation date and add at least one job-history row before separation in TC-05.
- For deterministic Top report rankings, use an isolated database and confirm there are no other active sales in the test date range; otherwise choose an unused date range and update the test dates and expected amounts consistently.
- Capture relevant list counts and the test customer's starting balances before running cases. Generated transaction and receipt numbers are unique; record the numbers returned by the app.

## TC-01: Authentication, Approval, Rights, and Navigation
- **Preconditions:** Test users and a Superadmin are available; the tester is signed out.
- **Steps:**
  1. Register a new account with a unique email. In separate attempts, submit missing fields, a malformed email, and the same email again.
  2. Try to sign in before approval and password setup. As an Admin, attempt to approve this still-pending account and change a user's role.
  3. As Superadmin, approve the pending account and retrieve the one-time password link from the controlled inbox or local terminal. Set a valid password, then try a short password, mismatched confirmation, and reuse of the successful link.
  4. As a User, request User Management and the rights API directly.
  5. As Superadmin, assign the test User only selected Customer and Reports rights, reload the rights dialog, and sign in as that User. Then revoke one right and refresh the affected module page.
  6. While the test User is signed in, block the account as Admin and make another request using its existing session.
- **Expected Result:** Valid registration creates exactly one pending User; invalid input is rejected and a duplicate email returns a conflict. The pending user cannot sign in. Only Superadmin can approve or change roles; approval activates the account and supplies a single-use link that expires after 7 days. Invalid passwords and used/expired links are rejected. Only Admin/Superadmin can manage users or rights. Saved rights persist exactly; navigation shows only accessible modules, and direct requests without the needed module/right are denied (API 403). Removing a right takes effect on the next request. Blocking the user ends access on the next request and clears the session.

## TC-02: Customer Create, Search, Update, and Permissions
- **Preconditions:** The regression Admin has Customer add/edit/delete rights; the restricted User lacks at least one of these rights.
- **Steps:**
  1. Add a customer with a unique code, name, address, and valid pay term (`COD`, `30D`, or `45D`).
  2. Try a missing required value, an invalid code, an unsupported pay term, and a duplicate code.
  3. Search by customer code and name; filter by pay term. Edit the name, address, and pay term, then reload the customer.
  4. As the restricted User, hide or omit the edit action and call the edit API directly.
- **Expected Result:** Valid data creates one active customer. Invalid input is reported against the relevant field; duplicate codes are rejected without overwriting existing data. Search and pay-term filters return the matching customer; edits persist. The restricted User cannot edit through the UI or API (403).

## TC-03: Product and Price History
- **Preconditions:** The regression Admin has Product and price-history rights.
- **Steps:**
  1. Add a product with a unique code, description, and supported unit (`pc`, `ea`, `mtr`, `pkg`, or `ltr`). Verify the product initially has no price. Add a second active product and give it only a price effective `2025-04-01`; use it for the no-price sale check dated `2025-03-31`.
  2. Try missing/invalid product fields, an unsupported unit, and a duplicate product code. Edit the description or unit and reload it.
  3. Add the two effective-dated prices from **Test Data and Preconditions**. Search and filter the history, and inspect the product detail and current price.
  4. Try a duplicate effective date and prices that are zero, negative, have more than two decimal places, or exceed the supported maximum.
  5. One at a time, remove `products.add`, `products.edit`, `products.delete`, `products.priceAdd`, `products.priceEdit`, or `products.priceDelete` from a test User. Verify the corresponding action is hidden and call its API directly.
- **Expected Result:** Product creation and edits persist; the price is maintained separately from product details. Price history is ordered by effective date and the displayed price is the active price for the selected date. A duplicate date conflicts; invalid prices are rejected. Each action without its matching right is denied (403). The two prices resolve to 10.00 before 2025-04-01 and 12.00 starting on 2025-04-01.

## TC-04: Departments, Jobs, and Employees
- **Preconditions:** The regression Admin has HR department, job, and employee add/edit rights.
- **Steps:**
  1. Add two departments and two jobs with unique codes and valid names. Try missing/overlength values, invalid codes, and duplicate codes; edit a department name and job title and reload each.
  2. Add the active employee and the separated employee using valid required identity fields, gender, birth date, and hire date. Try missing required fields, an invalid gender, a future birth date, an under-age-at-hire birth date, an invalid date, and a duplicate employee number.
  3. Search the employee list by number/name; filter by department, job, and employment status. Open the active employee profile and confirm no current job is shown before a job-history entry is added.
  4. Set a valid past separation date on the second employee. Try a separation date before hire.
  5. One at a time, remove each department (`hr.deptAdd/Edit/Delete`), job (`hr.jobAdd/Edit/Delete`), and employee (`hr.empAdd/Edit/Delete`) right from a test User. Verify the matching action is hidden and call its API directly.
- **Expected Result:** Valid records and edits persist; invalid and duplicate inputs are rejected without partial writes. Employee numbers remain fixed after creation; hire-date edits are allowed only when consistent with job-history and separation dates. The first employee has no job until a job-history entry is added. Search and filters return the correct results. A valid separation leaves the employee record active; it is not the same as deleting the record. Separation cannot precede hire, an existing job change, or a sale. Each write without its matching right is denied (403).

## TC-05: Job History, Effective Dates, Salary, and Visibility
- **Preconditions:** TC-04's departments, jobs, and employees exist. The Admin has `hr.jhView`, `hr.jhAdd`, `hr.jhEdit`, and `hr.jhDelete`.
- **Steps:**
  1. Add job-history rows for the active employee using the two effective dates and salaries in the preconditions. Add a history row for the separated employee with an effective date before separation. Add a later effective date within the one-year scheduling limit for an employee who has no separation date. Reopen the active employee profile and confirm it now shows the job that applies today.
  2. Try an effective date before hire, after separation, more than one year ahead, an invalid date, and a second active job row for the same employee and date.
  3. Try a missing salary, a negative salary, more than two decimal places, and an amount above the maximum. Save a salary of `0.00` as a separate valid boundary check.
  4. Edit a row as a correction and verify the chronology and salary after reload. Attempt a duplicate-date correction.
  5. One at a time, remove `hr.jhAdd`, `hr.jhEdit`, or `hr.jhDelete` from a test User. Verify the matching action is hidden and call its API directly.
  6. As a User with `reports.empJobHistory` and HR employee access but without `hr.jhView`, open the employee profile, request `/hr/job-history`, the Employee Job History report, and the job-history record API directly. Then grant `hr.jhView` and repeat.
- **Expected Result:** Valid rows are saved and displayed newest first; future changes within the allowed horizon are shown as scheduled and do not become the current job early. Invalid dates, duplicate dates, and invalid salaries are rejected; zero salary is accepted. A corrected row persists without duplicating history. Each Add/Edit/Delete action without its matching right is denied (403). Without `hr.jhView`, the dedicated history screen and salary API are denied, and salary is omitted from the profile and report (including print output). With `hr.jhView`, salary is visible. The Employee Job History report still requires its separate report right.

## TC-06: Sales Transactions and Price-as-of-Date
- **Preconditions:** TC-02 through TC-05 are complete; the Admin has `sales.add`, `sales.detailView`, and `sales.detailAdd`. The test customer, product, employee, and both prices are active.
- **Steps:**
  1. Create a sale for the test customer and employee dated `2025-03-31`; record its generated transaction number. Add quantity `2` of the test product.
  2. Create a second sale dated `2025-04-01` with the same customer, employee, product, and quantity.
  3. Try a missing or invalid sale date, a future sale date, an unavailable customer or employee, and a sale dated before the employee's hire date or after separation.
  4. On a sale dated before the second product's first price, try to add that product. On the first sale, try a zero/negative quantity, a fractional quantity for a piece-counted unit, and the same product twice.
  5. Edit the first sale's quantity and verify line and transaction totals recalculate, then restore quantity `2`. Search and filter the Sales list by transaction/customer and date range; inspect both sale pages.
  6. One at a time, remove `sales.add`, `sales.detailView`, `sales.detailAdd`, `sales.detailEdit`, or `sales.detailDelete` from a test User. Verify the matching action is hidden and call its API directly; also try `sales.detailAdd` while `sales.detailView` is absent.
- **Expected Result:** Both sales are assigned unique `TR` numbers. The 2025-03-31 line uses 10.00 and totals 20.00; the 2025-04-01 line uses 12.00 and totals 24.00. Invalid headers and lines are rejected without a partial record; no-price errors identify the sale date. Piece-counted quantities must be positive whole numbers, and a product can occur only once per sale. Editing quantity recalculates the total. Sales search/date filters find the expected transactions. Each action without its matching right is denied (403); item Add/Edit/Delete also requires `sales.detailView`.

## TC-07: Payments, Balances, and Recalculation
- **Preconditions:** TC-06 created active sales totaling 20.00 and 24.00. The Admin has `sales.edit`; the test User lacks `sales.delete`.
- **Steps:**
  1. Record a 5.00 payment against the 20.00 sale, then a second payment for the remaining 15.00. Record both receipt numbers.
  2. Record a 4.00 payment against the 24.00 sale.
  3. Try payment amounts that are missing, zero, negative, over the remaining balance, over the per-payment maximum, or have more than two decimal places. Try a payment dated before its sale, in the future, on a sale with no items, and on a fully paid sale.
  4. Delete the 4.00 payment as Admin and verify the sale and customer balances; restore it. As the User without `sales.delete`, try deleting a payment directly. As a User without `sales.edit`, try recording a payment directly.
  5. Filter Sales by unpaid/partial/paid/owing status and search Customer Balances by the test customer. Check totals after each change.
- **Expected Result:** Receipts receive unique `OR` numbers and appear in oldest-first payment history. The first sale changes from Partial (5.00 paid, 15.00 balance) to Paid (20.00 paid, zero balance). The second sale is Partial (4.00 paid, 20.00 balance). Invalid payment attempts create no receipt and do not alter balances; dates must be on or after the sale date and not in the future. Deleting the second payment returns that sale to Unpaid with a 24.00 balance; restoring it returns it to Partial with a 20.00 balance. Customer Balances updates from its sales and active payments: total sales 44.00, total paid 24.00, balance 20.00 after restoration. The restricted User cannot delete a payment (403).

## TC-08: Soft Delete, Restore, Active Children, and Permissions
- **Preconditions:** Test fixtures and sales from TC-02 through TC-07 exist; the Admin has the matching Delete rights. Use an extra childless fixture of each type for successful delete/restore checks.
- **Steps:**
  1. Try to delete the customer with active sales, the product with active price history or sale lines, the department/job used by active job history, and the employee referenced by active job history or sales. Try to move the salesperson's separation date before an existing job-history row or sale.
  2. Try to delete a price used by an active sale. Try to edit, add, or delete a price in a way that would change the amount of an existing sale.
  3. Delete a childless customer, product, department, job, and employee. As Admin, find each under Inactive, restore it, and reload. As a regular User, request inactive tabs and try a restore endpoint.
  4. Try deleting a sale while it has active lines or payments. Using a separate throwaway sale, delete its payments and lines first, delete the sale, then restore the sale, its line, and its payment separately in that order.
  5. After restoring a product, verify its deleted prices remain deleted; restore a price only after its product is active. Attempt to reuse the code/date of a soft-deleted customer, product, department, job, employee, or price.
- **Expected Result:** Parent deletes with active children are refused with a conflict and a useful reason; no child rows are silently removed. Prices used by sales cannot be changed, deleted, or restored if that would reprice an existing sale. Childless rows can be soft-deleted and restored by an Admin with the relevant Delete right. Regular Users do not see deleted rows even when requesting an inactive tab and cannot restore them. A sale cannot be deleted with active items/payments; restoring a sale does not automatically restore its children. Restoring a product does not restore its prices. Deleted keys remain reserved; re-adding them is rejected. Each unauthorized delete/restore is denied server-side.

## TC-09: All Seven Reports, Filters, Rights, and Print / Save as PDF
- **Preconditions:** TC-02 through TC-07 created the test records. A report tester has the required report rights; use a separate tester without selected rights for denial checks.
- **Steps:**
  1. Verify the Reports page and direct routes for all seven independently permissioned reports: **Product Master List** (`reports.productMaster`), **Active Employees** (`reports.activeEmployees`), **All Employees** (`reports.allEmployees`), **Employee Job History** (`reports.empJobHistory`), **Top Customers** (`reports.topCustomers`), **Top Products** (`reports.topProducts`), and **Top Sales** (`reports.topSales`).
  2. For each report, remove its right, reload the Reports page, and request its URL directly; restore the right before checking that report's allowed behavior.
  3. Compare Product Master current price with the test product's current effective price. Confirm Active Employees excludes the separated employee and All Employees includes that still-active employee record as Separated.
  4. Filter Employee Job History by the test employee and each test department; clear the filters and try a value not offered by the controls.
  5. Run Top Customers, Top Products, and Top Sales for `2025-03-31` through `2025-04-01`. Also run with Top N `1`, `0`, a negative/non-numeric value, and a value above 100. Try a reversed date range, an invalid date, a range with no sales, and exact single-day ranges for each boundary date.
  6. Use **Print / Save as PDF** on each of the seven reports and inspect the browser print preview and saved PDF.
- **Expected Result:** Each report card and route is controlled by its own right; without that right, the card is absent and direct access returns 403. Product Master shows the current price. Active Employees omits the separated employee; All Employees includes them. Employee Job History filters show only the selected person/department; invalid/unoffered values are ignored.
- **Expected Result (Top reports):** The inclusive date range includes both boundary sales; each exact single-day range includes only the sale on that date. Top Customers shows 44.00 sales, 24.00 paid, and 20.00 owed for the test customer. Top Products shows quantity 4 and revenue 44.00. Top Sales ranks the 24.00 partial sale above the 20.00 paid sale and shows each sale's payment status and balance. Top N `0` becomes 1 with a warning; negative/non-numeric input uses the default 10 with a warning; a value above 100 is capped at 100 with a warning. A reversed range is read in chronological order; an invalid date is left open with a warning; an empty period shows the empty state and zero totals without an error.
- **Expected Result (Print):** Every report prints or saves as PDF with the title, run information, applicable filter summary, and report data. Navigation, filters, and action buttons are hidden. The report layout remains readable across pages. The current report UI provides browser Print / Save as PDF, not a separate CSV or Excel export.

## TC-10: Persistence, Audit Log, and Session Protection
- **Preconditions:** The Admin and User accounts have completed the preceding cases; a Superadmin can view the Audit Log.
- **Steps:**
  1. Refresh customer, product, price history, HR, sale, payment, balance, and report pages. Sign out and sign back in; revisit saved records and reports.
  2. As Superadmin, open the Audit Log and filter for the test actor, table/action, and date range. Check changes from create, edit, rights change, delete, and restore actions.
  3. As Admin and regular User, request `/audit-log` directly and inspect navigation.
  4. Sign out and request a protected record or report URL directly; then sign in again and repeat.
- **Expected Result:** Saved records, effective prices, job-history ordering, payment totals, balances, and report results persist after refresh and a new session. Audit entries identify the actor and action and can be filtered; the Audit Log is available only to Superadmin, with no link for Admin/User and direct access denied. Signed-out requests cannot access protected pages and return to sign-in; access is restored only after successful authentication.
