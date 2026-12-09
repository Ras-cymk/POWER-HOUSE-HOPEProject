# Sprint 4 Test Cases — S4-TST-03

**Tester:** Sibulo, Michael
**Sprint:** Sprint 4
**Task ID:** S4-TST-03
**Branch:** `s4-tst-03`

## Test Data and Preconditions

- Use an isolated or resettable test database. Do not change the original sample records; record generated transaction numbers for the Top reports.
- Use an account with the appropriate report right for each report. Top-report fixture setup needs `sales.add`, `sales.detailView`, `sales.detailAdd`, and `sales.edit` to create sales, add sale details, and record one payment.
- Confirm these active fixtures are present: products `DM0001` (13.75 effective 2026-06-01), `DM0002` (48.50 effective 2026-02-01), `DM0005` (2.35 effective 2026-10-05); customers `D0001`, `D0002`, and `D0003`; employee `E0001` (hired 2026-01-05). `DM0004` is deleted, `DM0006` has no price, `E0002` is separated, and `E0003` is deleted.
- For Top report ranking tests, use a period with no other sales and create these active transactions for `E0001`:
  - Sale A: `D0001`, `2026-10-15`, `DM0002` quantity 2 = 97.00; record a 10.00 payment dated `2026-10-15`.
  - Sale B: `D0002`, `2026-10-15`, `DM0002` quantity 2 = 97.00.
  - Sale C: `D0001`, `2026-10-16`, `DM0001` quantity 4 = 55.00.
  - Sale D: `D0002`, `2026-10-16`, `DM0001` quantity 4 = 55.00.
  - Sale E: `D0003`, `2026-10-18`, `DM0002` quantity 1 and `DM0005` quantity 20.64. Each line is 48.50 after rounding, so the sale total is 97.00.
- Create the transactions in A-to-E order, record their generated transaction numbers, and confirm no other sales fall within `2026-10-15` to `2026-10-18`. The standard sample data predates this period; if the test database has additional sales, choose a clean period or reset the test data.

## TC-01: Product Master List
- **Preconditions:** Test Data and Preconditions are satisfied; the user has `reports.productMaster`.
- **Steps:**
  1. Open **Product Master List**.
  2. Find `DM0001`, `DM0004`, and `DM0006`.
  3. Compare active products and current prices with Product / Price History.
- **Expected Result:** The report lists active products in product-code order, shows each unit and the price effective on the report run date, and shows a dash for `DM0006`, which has no price. Deleted product `DM0004` is absent. This report has no date-range filter.

## TC-02: Active Employees
- **Preconditions:** The HR demo fixtures are present; the user has `reports.activeEmployees`.
- **Steps:**
  1. Open **Active Employees**.
  2. Search visually for employees `E0001`, `E0002`, `E0003`, and `E0004`.
  3. Compare employment and current-job information with the employee and job-history records.
- **Expected Result:** The report includes currently employed, non-deleted employees in last-name order. It includes `E0001` and `E0004` (shown with no job yet), excludes separated `E0002`, and excludes deleted `E0003`. Current job and department match the job effective today. This report has no date-range filter.

## TC-03: All Employees
- **Preconditions:** The HR demo fixtures are present; the user has `reports.allEmployees`.
- **Steps:**
  1. Open **All Employees**.
  2. Find `E0001`, `E0002`, `E0003`, and `E0004`.
  3. Review employment status, hire/separation dates, and current or last job.
- **Expected Result:** All non-deleted employees are listed, including separated `E0002` with status **Separated** and separation date `2026-08-31`. Active employees show **Active**; `E0003` remains excluded because it is deleted. This report has no date-range filter.

## TC-04: Employee Job History and Salary Visibility
- **Preconditions:** The HR demo fixtures are present; the user has `reports.empJobHistory`. Use accounts with and without `hr.jhView` for the salary checks.
- **Steps:**
  1. Open **Employee Job History** with no filters and verify employee groups and job rows.
  2. Filter by employee `E0001`, then by department `DP1`, and then by both.
  3. Sign in as a user with the report right but without `hr.jhView`; inspect the page and print preview.
  4. Grant `hr.jhView` and repeat.
- **Expected Result:** Active history rows are shown newest first within each employee. `E0001` shows its job records (including the future-effective `DJ05` row), and employee/department filters return only matching records. Without `hr.jhView`, no salary column or salary values appear on screen or in print. With `hr.jhView`, the salary column is visible. This report has employee and department filters, not a date-range filter.

## TC-05: Top Customers, Top Products, and Top Sales
- **Preconditions:** The controlled Top report transactions in Test Data and Preconditions are present; the user has the respective report right.
- **Steps:**
  1. Run **Top Customers** for `2026-10-15` through `2026-10-16`.
  2. Run **Top Products** for the same dates.
  3. Run **Top Sales** for the same dates, then for `2026-10-15` through `2026-10-18`.
  4. Run **Top Products** for `2026-10-18` only.
- **Expected Result:** On October 15–16, Top Customers shows `D0001` and `D0002` with 152.00 sales and two transactions each; `D0001` shows 10.00 paid and 142.00 balance, while `D0002` shows 0.00 paid and 152.00 balance. Top Products ranks `DM0002` first at 194.00 revenue / quantity 4, then `DM0001` at 110.00 / quantity 8. Top Sales includes A–D and excludes E; the two 97.00 sales rank ahead of the 55.00 sales, and A precedes B for their same-date tie. For October 15–18, Sale E ranks ahead of A and B because it has the same total and a later sale date. On October 18 only, `DM0002` and `DM0005` each show 48.50 revenue; `DM0005` ranks first because its total quantity is higher. Top Sales shows Sale A as **Partial** with balance 87.00 and the other unpaid sales as **Unpaid**.

## TC-06: Date-Range Boundaries, Inverted and Invalid Dates, and Empty Results
- **Preconditions:** Controlled Top report transactions are present; repeat these checks in all three Top reports.
- **Steps:**
  1. Set From to `2026-10-15` and To to `2026-10-16`; then test From only (`2026-10-18`) and To only (`2026-10-15`).
  2. Submit the inverted range From `2026-10-16` / To `2026-10-15`.
  3. Submit an invalid From date (`2026-02-30`) with a valid To date, and repeat with an invalid To date.
  4. Search the empty period `1900-01-01` through `1900-01-02`.
  5. Add date parameters to each of the first four reports.
- **Expected Result:** Both ends of a valid range are inclusive; open ends include all dates on the open side. An inverted range is swapped and returns the same results as the equivalent ascending range. An invalid date is treated as an open bound and a clear warning says that bound was left open. An empty period shows the no-results message without a results table. The first four reports do not apply date-range parameters.

## TC-07: Top N Limits, Ranking, and Ties
- **Preconditions:** Controlled Top report transactions are present. For any final tie-break not represented by these fixtures, ask the DB Admin to seed matching report rows in the isolated test database.
- **Steps:**
  1. On a Top report, leave Top N blank, then submit `1`, `0`, `-1`, non-numeric text, `101`, and a value larger than the number of matching rows.
  2. For Top Customers, set Top N to `1` for October 15–16. For Top Sales, do the same range and Top N. For Top Products, use October 18 only and Top N `1`.
  3. If equal Top Products rows can be seeded for both revenue and quantity, submit Top N `1` to exercise the final product-code tie-break.
- **Expected Result:** Blank Top N defaults to 10. `1` returns one row. `0` is normalized to 1 with a warning; negative or non-numeric input uses 10 with a warning; values over 100 are capped at 100 with a warning. A limit larger than the matching row count shows all matching rows. Ties are deterministic: Top Customers sorts equal sales and transaction counts by customer number ascending (`D0001` before `D0002`); Top Sales sorts equal amounts by sale date descending, then transaction number ascending; Top Products sorts equal revenue by quantity descending, then product code ascending when revenue and quantity are also tied. A tie at the Top N boundary does not increase the requested row count.

## TC-08: Per-Report Rights and Direct-URL Enforcement
- **Preconditions:** An Admin or Superadmin can configure a test User's rights. Use one report right at a time.
- **Steps:**
  1. For each row below, grant the listed right to a User, sign in as that User, and open **Reports**.
  2. Verify only the authorized report appears in the report list and its direct URL opens.
  3. Request each of the other six report URLs directly; then remove the granted right and retry the previously allowed URL.
  4. For Employee Job History, test separately with and without `hr.jhView`; also test an account with `hr.jhView` but without `reports.empJobHistory`.
  5. Sign in as a User with no report rights and request `/reports`.
- **Expected Result:** The report-specific right grants access to only its report, and every unauthorized direct request returns HTTP 403 even if the link is hidden or the URL is known. Removing the right denies access. `/reports` is also denied when the user has no report rights. `hr.jhView` controls salary visibility but does not grant access to Employee Job History by itself.

| Report | Required report right | Direct URL |
|---|---|---|
| Product Master List | `reports.productMaster` | `/reports/product-master` |
| Active Employees | `reports.activeEmployees` | `/reports/active-employees` |
| All Employees | `reports.allEmployees` | `/reports/all-employees` |
| Employee Job History | `reports.empJobHistory` | `/reports/employee-job-history` |
| Top Customers | `reports.topCustomers` | `/reports/top-customers` |
| Top Products | `reports.topProducts` | `/reports/top-products` |
| Top Sales | `reports.topSales` | `/reports/top-sales` |

## TC-09: Print, Save as PDF, and Export Availability
- **Preconditions:** The user can open each of the seven reports. Have a multi-page result set available for at least one report.
- **Steps:**
  1. Open each report and select **Print / Save as PDF**.
  2. In print preview, review the title, summary, run date/time and user, filters, and report data.
  3. Choose **Save as PDF** in the browser's print dialog and inspect the saved file.
  4. Check whether a separate CSV, Excel, or other export action is offered.
  5. Repeat Employee Job History printing with and without `hr.jhView`.
- **Expected Result:** In a supported browser such as Chrome or Edge, print preview and PDF retain the report title, run information, applicable period/filter summary, and report rows; navigation, report sub-menu, filters, buttons, and notes are hidden. All report columns are printable, table headers repeat across pages, and page numbers appear. Salary is absent from both preview and PDF without `hr.jhView`. The print dialog's **Save as PDF** works; there is no separate CSV/Excel export in the current UI.
