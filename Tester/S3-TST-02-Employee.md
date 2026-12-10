# Employee Test Cases — S3-TST-02

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 3
- **Task ID:** S3-TST-02
- **Branch:** `s3-tst-02`

## Scope and Test Data

Verify employee creation, validation, search and profile views, editing, employment status, and soft-delete/restore behavior. Department and job assignments are derived from job-history records; they are not editable on the Employee form.

- Use an isolated test database with current migrations. Before fixture-based tests, compare records and counts with [SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md](../DBAdminMarkDowns/SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md).
- Expected starting counts are 39 active, 1 inactive, and 40 total employees. A regular User sees active employees only; Admin/Superadmin can select Active, Inactive, and All.
- Employee numbers are 1–5 alphanumeric characters, normalized to uppercase, immutable, and reserved even after soft deletion. Last and first names are each limited to 15 characters. Gender is Female or Male. Birth date and hire date are required; an employee must be at least 15 on the hire date. Hire and separation dates cannot be more than one year in the future.
- Leaving the company is not deleting the employee. Set an optional separation date for someone who left; the employee remains an active record with their job history and sales. Deletion is for a record entered by mistake and is blocked by active job history, sales, or a linked active user account.
- The Employee form does not set job or department. To assign or change either, use Job History; the employee list and profile show the job-history entry effective today. Job-history tests also require the View Job History and corresponding Job History rights.
- Use a unique `TEST` employee number for new records. Records cannot be hard-deleted. Restore fixture records and return demo rows to their initial active/deleted state after testing.

## Test Cases

### TC-01: Create an employee with valid details

- **Preconditions:** Superadmin/Admin is signed in, has HR access and the Employee Add right, and has selected an unused employee number.
- **Steps:**
  1. Open `/hr/employees` and select **Add Employee**.
  2. Enter a 1-to-5-character alphanumeric employee number, valid last and first names, Female or Male, a real birth date, and a hire date on or after the employee's 15th birthday.
  3. Use a lowercase letter in the employee number, submit, and search for the new employee.
  4. Open the employee profile.
- **Expected Result:**
  - The employee is created once and the employee number is saved in uppercase.
  - The record appears in the active list and profile with the submitted details.
  - A new employee has no job or department until a job-history record is added; the list/profile indicate no job yet.

### TC-02: Reject missing and invalid employee fields

- **Preconditions:** Superadmin/Admin has Employee Add rights. Use an unused employee number and do not save invalid test data.
- **Steps:**
  1. Submit the Add Employee form with each required field omitted in turn: employee number, last name, first name, gender, birth date, and hire date.
  2. Try an employee number containing punctuation or more than five characters; a 16-character name; and a gender other than Female or Male.
  3. Try an impossible date, a future birth date, a hire date before the employee turns 15, and a hire date more than one year ahead.
  4. Repeat representative missing-field and invalid-value submissions using authenticated `POST /api/employees` requests to verify server-side validation.
- **Expected Result:**
  - The form prevents missing required values or shows clear field-level validation messages.
  - Invalid dates, formats, and boundary values are rejected without creating a record.
  - Direct API submissions return HTTP `400` with field errors; no invalid employee is saved.

### TC-03: Prevent duplicate employee numbers, including deleted numbers

- **Preconditions:** `E0001` is active and `E0003` is deleted. Superadmin/Admin has Employee Add rights.
- **Steps:**
  1. Try to create an employee with `E0001`, then try the same number in lowercase.
  2. Try to create an employee with `E0003`.
  3. Check the active and inactive employee lists for duplicates.
- **Expected Result:**
  - Both attempts using `E0001` are rejected as duplicates, regardless of letter case.
  - `E0003` is rejected as a deleted employee number with guidance to restore the existing record.
  - The API returns HTTP `409`; no duplicate employee is created, and the original records remain unchanged.

### TC-04: Search, filter, and view employee records

- **Preconditions:** Fixture data matches the documented starting assumptions. A regular User with HR access and an Admin/Superadmin can sign in.
- **Steps:**
  1. As User and then Admin, open `/hr/employees`; search by employee number, last name, and first name using different letter cases.
  2. Search `reyes`, `smith`, `ana`, `o'brien`, `%`, and `_`; compare results with the fixture assumptions.
  3. Search `cruz` and `e000` as each role.
  4. Filter by department, job, **No job yet**, **Still employed**, and **Left the company**. Open a result's profile.
  5. Try `?status=all` as User; as Admin, view the Active, Inactive, and All tabs.
- **Expected Result:**
  - Search matches employee number, last name, or first name without case sensitivity. Special characters such as apostrophes, `%`, and `_` do not break or broaden the search unexpectedly.
  - With the fixture unchanged, `cruz` finds no active User result and finds deleted employee `E0003` for Admin; `e000` finds 7 active User results and 8 Admin results across All.
  - Filters use the employee's job and department effective today. `E0004` appears under **No job yet**; `E0002` appears as Left the company but remains an active record.
  - User cannot expose deleted records by changing the URL. Admin can view status and stamp information on the status tabs.
  - The profile shows employee details, current job/department or no job, separation status, and job-record/sales counts. Salary is shown only when the tester has the View Job History right.

### TC-05: Edit employee details and validate date rules

- **Preconditions:** An active test employee exists and the tester has the Employee Edit right. Keep the employee's original values to restore after the test.
- **Steps:**
  1. Open the employee's Edit form, change the last name, first name, and gender, then save.
  2. Verify the updated values in the list and profile. Confirm the employee number is disabled/read-only.
  3. Try a blank or 16-character name and a birth date that would make the employee younger than 15 on the hire date.
  4. On `E0001`, try otherwise-valid dates: a hire date later than its first active job-history date and a separation date earlier than its latest active job-history date.
  5. Try a valid separation date, save, then clear the date and save again.
  6. Restore the test employee's original name and gender, save, and verify the original values.
- **Expected Result:**
  - Valid details are saved; the employee number cannot be changed.
  - Invalid names and age/date combinations are rejected with field-level errors and do not overwrite saved values. The `E0001` hire/separation changes are rejected because of its job-history dates.
  - A valid separation date is saved. Clearing it returns the employee to the no-separation-date state.
  - The test employee's original details are restored after verification.

### TC-06: Verify department and job assignment through job history

- **Preconditions:** An active test employee has no job history and has a hire date on or before the test date. Tester has View Job History and Job History Add rights, plus Job History Delete rights for cleanup. Choose active job and department values.
- **Steps:**
  1. Open `/hr/job-history?employee=<empno>` and confirm the employee has no job record.
  2. Add a job-history record with the employee, an active job, an active department, a valid effective date on or after hire, and a valid salary.
  3. Open the employee list and profile and verify the job and department shown for today.
  4. Open the Employee Edit form and confirm it has no job or department fields; verify that saving a name change does not change the job-history assignment.
  5. Soft-delete the test job-history record after verification so it no longer assigns a current job; restore the test employee's original name if it was changed.
- **Expected Result:**
  - The job-history record is created and the employee list/profile reflect its job and department while it is effective.
  - Job/department assignment is managed through Job History, not by editing the Employee record.
  - After the test record is soft-deleted, the employee returns to **No job yet**. Use the test employee from TC-01, not fixture employee `E0004`, which is reserved for TC-08. Do not hard-delete test data.

### TC-07: Block employee deletion while active child records exist

- **Preconditions:** Superadmin/Admin has the Employee Delete right. In the fixture, employee `00001` has two active job-history rows and no active sales or linked account; confirm the account count before testing.
- **Steps:**
  1. Attempt to delete employee `00001` and confirm the delete dialog.
  2. Capture the delete request status and inspect the displayed reason.
  3. Check the employee in the active list/profile.
- **Expected Result:**
  - The request is refused with HTTP `409` and a plain-language explanation identifying the active child records. With the stated fixture, the detail reports 2 active job-history rows, 0 active sales, and 0 active accounts.
  - `00001` remains active and its employee details and related records are unchanged.

### TC-08: Soft-delete and restore an eligible employee

- **Preconditions:** Superadmin/Admin has the Employee Delete right; `E0004` is active and has no active job history, sales, or linked account. A regular User has HR access.
- **Steps:**
  1. Delete `E0004` and confirm the dialog.
  2. As Admin, verify `E0004` appears on the Inactive tab with an inactive status and a `DELETE` stamp. As User, verify it is absent from the list and its profile is unavailable.
  3. As Admin, restore `E0004`.
  4. Verify it returns to the active list, its stamp starts with `RESTORE`, and the User can see it again.
  5. Restore the already-deleted, separated employee `E0003`; verify its separation date remains `2025-12-31`, then delete it again to return it to the initial fixture state.
- **Expected Result:**
  - Delete soft-deletes the employee; the record is not physically removed.
  - Restore reactivates the same employee without changing its employee number or details.
  - Restoring `E0003` retains its separation date; re-deleting it returns the fixture to its starting status.
  - The user cannot expose deleted employees by requesting an inactive/all status directly.
