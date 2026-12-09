# Salary Visibility and HR Permission Test Cases — S3-TST-04

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 3
- **Task ID:** S3-TST-04
- **Branch:** `s3-tst-04`

## Scope and Test Data

Verify that salary is visible only with View Job History and that HR pages and write actions enforce the corresponding per-right permissions in both the UI and server routes.

- Use an isolated test database with current migrations. Before fixture-based tests, compare records and counts with [SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md](../DBAdminMarkDowns/SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md).
- Use `E0001` for distinctive salary checks: `31,000.00`, `38,500.55`, and `41,250.25`. Use test-only records for writes. Reset the database to its fixture snapshot after testing and restore all rights changed during testing.
- Configure regular User accounts through the Rights dialog, granting only the rights named in each precondition. Superadmins always hold every right and are useful as an allowed-access control, not as a restricted account.
- The catalogue has one HR module with 13 rights: Job Add/Edit/Delete, Department Add/Edit/Delete, Employee Add/Edit/Delete, and Job History View/Add/Edit/Delete. There are no separate View Employee, View Department, or View Job rights. Any HR right opens the Employees, Departments, and Jobs screens; `hr.jhView` is required for the Job History screen and salary.
- The Employee list has no salary column. Employee profiles show the salary-bearing job timeline only with `hr.jhView`. The Employee Job History report has its own `reports.empJobHistory` access right; salary in that report is separately controlled by `hr.jhView`.
- Restore uses the relevant Delete right and is additionally restricted to Admin/Superadmin roles. Use unreferenced records for successful delete checks so child-record guards do not confuse permission results.

## Test Cases

### TC-01: Verify salary visibility across HR pages and APIs

- **Preconditions:** Create a User with `hr.jhView` and no HR Add/Edit/Delete rights, a second User with one non-View HR right but no `hr.jhView`, and a Superadmin control. Fixture `E0001` has its documented three active job-history rows.
- **Steps:**
  1. As the User with `hr.jhView`, open `/hr/employees`, open E0001's profile, and open `/hr/job-history?employee=E0001`.
  2. Request `GET /api/job-history/E0001/DJ01/2026-01-05`.
  3. As the User without `hr.jhView`, open the employee list and E0001's profile. Inspect the rendered page/source for `Salary`, `31,000.00`, `38,500.55`, and `41,250.25`.
  4. As that User, request `/hr/job-history?employee=E0001` and the same job-history API endpoint directly.
  5. Repeat the allowed views as Superadmin.
- **Expected Result:**
  - The User with `hr.jhView` and Superadmin can open the Job History page and salary-bearing API; E0001's timeline and API show the fixture salaries with two decimals.
  - The User without `hr.jhView` can view employee details if they have another HR right, but the profile timeline and salary values are absent; the employee list contains no salary.
  - The Job History page and salary-bearing GET API return HTTP `403` without `hr.jhView`; no salary is present in the denied response.
  - `hr.jhView` alone grants viewing, not Add/Edit/Delete controls or write access.

### TC-02: Verify Employee Job History report access and salary masking

- **Preconditions:** Prepare a User with `reports.empJobHistory` but without `hr.jhView`, another User with both rights, and a User with `hr.jhView` but without `reports.empJobHistory`. Use E0001's distinctive salary rows.
- **Steps:**
  1. As the report-only User, open `/reports/employee-job-history` and select E0001.
  2. Inspect the page and its print/PDF preview for a Salary heading, salary values, or salary data attributes.
  3. Repeat with the User who has both rights.
  4. As the User with `hr.jhView` but no report right, request `/reports/employee-job-history` directly.
- **Expected Result:**
  - `reports.empJobHistory` allows the report to open, but without `hr.jhView` the Salary column and salary values are omitted from the page and print/PDF output.
  - With both rights, the report displays salary values only for active job-history rows.
  - Without `reports.empJobHistory`, the report route returns HTTP `403`, even if the user has `hr.jhView`.

### TC-03: Verify HR module access and View restrictions

- **Preconditions:** Prepare a User with no HR rights and a User with exactly one non-View HR right, such as `hr.empEdit`. Both are signed in; the accounts may have unrelated non-HR rights.
- **Steps:**
  1. As the User with no HR rights, check the home-page/sidebar for Human Resources.
  2. Directly request `/hr/employees`, `/hr/departments`, `/hr/jobs`, and `/api/employees/E0001`.
  3. As the User with only `hr.empEdit`, open the three HR list pages and request `/api/employees/E0001`, `/api/departments/DP1`, and `/api/jobs/DJ01`.
  4. As that User, request `/hr/job-history` and `GET /api/job-history/E0001/DJ01/2026-01-05`.
- **Expected Result:**
  - With no HR right, the HR module is absent and direct page/API requests are denied with HTTP `403`.
  - Any one HR right grants access to the Employees, Departments, and Jobs screens and their module-protected GET APIs; their action buttons remain controlled by their individual rights.
  - Without `hr.jhView`, Job History pages and salary-bearing GET APIs remain denied with HTTP `403`.

### TC-04: Verify Employee Add/Edit/Delete rights individually

- **Preconditions:** An Admin/Superadmin can configure a regular test User's rights. Use a unique valid employee payload for Add, an active test employee for Edit, and fixture `E0004` for Delete only when it has no active child records.
- **Steps:**
  1. Grant only `hr.empAdd`. Check the Employees screen and submit a valid `POST /api/employees`; then attempt `PATCH /api/employees/<empno>` and `DELETE /api/employees/<empno>`.
  2. Replace the grant with only `hr.empEdit`. Check the screen, submit a valid `PATCH`, and attempt Add and Delete requests.
  3. Replace the grant with only `hr.empDelete`. Check the screen, delete eligible `E0004`, and attempt Add and Edit requests.
  4. As a regular User with `hr.empDelete`, try to restore a deleted employee; then restore it using an Admin/Superadmin with the same right.
- **Expected Result:**
  - `hr.empAdd` shows Add and permits POST (`201`) only; Edit and Delete requests return `403`.
  - `hr.empEdit` shows Edit and permits PATCH; Add and Delete requests return `403`.
  - `hr.empDelete` shows Delete and permits DELETE for an eligible employee; Add and Edit requests return `403`.
  - A User cannot restore a record even with the Delete right; restore requires both that right and an Admin/Superadmin role. Admin/Superadmin can restore it.
  - Reloading after each rights change updates the visible buttons; a hidden button is not the only restriction, because direct requests are also denied.

### TC-05: Verify Department and Job Add/Edit/Delete rights individually

- **Preconditions:** Admin/Superadmin can change a test User's rights. Prepare unique valid codes for Add, active records for Edit, and unreferenced `DP3`/`DJ04` records for successful Delete/Restore checks.
- **Steps:**
  1. Grant only `hr.deptAdd`, then only `hr.deptEdit`, then only `hr.deptDelete`. For each configuration, inspect `/hr/departments` and try the corresponding POST, PATCH, or DELETE request under `/api/departments`.
  2. Repeat with only `hr.jobAdd`, `hr.jobEdit`, and `hr.jobDelete` on `/hr/jobs` and the matching `/api/jobs` POST, PATCH, or DELETE requests.
  3. For each configuration, directly try the two non-granted write actions.
  4. Restore any deleted fixture row using an Admin/Superadmin with the relevant Delete right.
- **Expected Result:**
  - Department POST, PATCH, and DELETE are allowed only by `hr.deptAdd`, `hr.deptEdit`, and `hr.deptDelete`, respectively.
  - Job POST, PATCH, and DELETE are allowed only by `hr.jobAdd`, `hr.jobEdit`, and `hr.jobDelete`, respectively.
  - Each screen shows only the action buttons the User is granted; non-granted API writes return HTTP `403` and leave records unchanged.
  - Successful Delete soft-deletes the chosen unreferenced record. Restore requires Admin/Superadmin role plus the module's Delete right.

### TC-06: Verify Job History View/Add/Edit/Delete rights and salary-bearing writes

- **Preconditions:** Prepare test Users with (a) only `hr.jhView`, (b) `hr.jhView` plus exactly one of `hr.jhAdd`, `hr.jhEdit`, or `hr.jhDelete`, and (c) an action right without `hr.jhView` if the Rights dialog permits it. Use a disposable employee and history row for writes.
- **Steps:**
  1. With only `hr.jhView`, open the history page and GET a record. Verify Add/Edit/Delete buttons are absent; try POST, PATCH, and DELETE requests.
  2. Grant `hr.jhView` plus `hr.jhAdd`; add a valid history row. Revoke Add and retry the POST.
  3. Grant `hr.jhView` plus `hr.jhEdit`; edit a test row. Revoke Edit and retry the PATCH.
  4. Grant `hr.jhView` plus `hr.jhDelete`; delete a test row. Revoke Delete and retry the DELETE.
  5. In the Rights dialog, select `hr.jhAdd`, `hr.jhEdit`, or `hr.jhDelete` without `hr.jhView`; note any dependency warning and attempt to save. If it saves, directly try the matching API action.
- **Expected Result:**
  - `hr.jhView` alone permits history viewing and salary reads, but no writes; each denied write returns HTTP `403`.
  - Each Job History write succeeds only with its matching action right and `hr.jhView`; after revocation, the direct API request returns `403` and data remains unchanged.
  - Restore of a deleted history row also requires `hr.jhDelete` and an Admin/Superadmin role.
  - An action right without `hr.jhView` must not enable the page or a salary-bearing response. If the Rights dialog only warns and saves the combination, or POST/PATCH succeeds or returns salary without `hr.jhView`, record a permission/security defect with the response and unchanged/changed data noted.

### TC-07: Verify direct access denial and rights persistence

- **Preconditions:** Prepare a User with one permitted HR action and an Admin/Superadmin who can update that User's rights. Have an authenticated session for the User and a unique test record.
- **Steps:**
  1. While signed in as the User, call one allowed API action and confirm it succeeds.
  2. Call a different Add/Edit/Delete endpoint without its corresponding right, bypassing the UI.
  3. Have Admin revoke the allowed right. Reload the page and retry the previously allowed request without signing out.
  4. Sign out and back in, then verify the module/menu and actions match the saved rights. As a separate anonymous request, retry one protected API.
- **Expected Result:**
  - The allowed action persists and is visible after reloading.
  - Each non-granted direct write is rejected with HTTP `403` and changes no data.
  - Revoking a right takes effect on the next request, including an already-authenticated session; the action control is hidden after reload.
  - Anonymous API requests return HTTP `401`; they never return protected HR or salary data.
