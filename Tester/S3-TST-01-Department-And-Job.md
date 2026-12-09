# Department and Job Test Cases — S3-TST-01

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 3
- **Task ID:** S3-TST-01
- **Branch:** `s3-tst-01`

## Scope and Test Data

Verify department and job list, create, edit, soft-delete, and restore workflows, including validation, duplicate codes, and their references from job history.

- Use an isolated test database with current migrations. Before fixture-based tests, compare records and counts with [SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md](../DBAdminMarkDowns/SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md).
- The expected starting counts are 10 active, 1 inactive, 11 total departments; and 18 active, 1 inactive, 19 total jobs.
- Use a Superadmin/Admin for create, edit, delete, and restore tests. Use a regular User to verify active-only visibility.
- The database does not have a direct Department-to-Job master link. An employee's job-history row references both a department and a job; active job-history references prevent either parent from being soft-deleted.
- Department and Job codes are keys and cannot be edited or reused after soft deletion. Restore test records and return demo rows to their initial active/deleted state.

## Test Cases

### TC-01: Create a department and validate required fields

- **Preconditions:** Superadmin/Admin is signed in and has the HR Department Add right. Choose a unique, unused department code.
- **Steps:**
  1. Add a department using a 1-to-3-character alphanumeric code and a name of 20 characters or fewer.
  2. Verify the code is saved in uppercase and the new department appears in the list.
  3. Submit the form with the code missing, then with the name missing.
  4. Try a four-character or non-alphanumeric code and a 21-character name.
  5. Repeat a missing-field and invalid-code submission with authenticated `POST /api/departments` requests.
- **Expected Result:**
  - Valid data creates one active department and the list can find it by its code.
  - Missing and invalid fields show clear validation errors and create no record.
  - Codes are normalized to uppercase; overlength and invalid codes are rejected. Direct API submissions return `400` with field errors and do not create a record.

### TC-02: View, search, and edit a department

- **Preconditions:** An active department exists and the tester has HR access plus the Department Edit right.
- **Steps:**
  1. Open `/hr/departments` and search by a department code, then by part of its name using different letter case.
  2. Sort by Code, Name, and Employees today; verify the Job history rows count is visible.
  3. Edit the department name and save.
  4. Attempt to save a blank name. Check that the department code is read-only and unchanged.
- **Expected Result:**
  - Search matches code or name regardless of letter case; sorting updates the displayed order.
  - A valid name change is saved and reflected in search results.
  - A blank name is rejected. The department code cannot be changed.

### TC-03: Prevent reuse of active or deleted department codes

- **Preconditions:** `DP1` is active and `DP2` is soft-deleted. Superadmin has Department Add and Delete rights.
- **Steps:**
  1. Try to add a department using `DP1` and then using a different letter case of `DP1`.
  2. Try to add a department using the deleted code `DP2`.
  3. Inspect the Active and Inactive lists.
- **Expected Result:**
  - Both active-code attempts are rejected as duplicates; case differences do not create a second code.
  - The deleted code is rejected with a message directing the tester to restore the existing department.
  - Duplicate attempts return `409`; no duplicate rows are created and `DP2` remains inactive.

### TC-04: Soft-delete and restore an unused department

- **Preconditions:** Superadmin/Admin has Department Delete rights; a regular User has at least one HR right. `DP3` is active and has no active job-history rows.
- **Steps:**
  1. Delete `DP3` and confirm the dialog.
  2. Verify the row is inactive for Admin and no longer appears in the active list for User.
  3. Restore `DP3` from the Inactive tab.
  4. Verify its active status and stamp, and confirm the User can see it again.
- **Expected Result:**
  - Delete soft-deletes the department; the record remains available to Admin on the Inactive tab.
  - Restore returns it to the active list and the stamp starts with `RESTORE`.
  - The department is not physically removed and its code remains reserved.

### TC-05: Block department deletion while active job history references it

- **Preconditions:** Superadmin/Admin has Department Delete rights. `DP1` is referenced by active demo job-history rows; `IT` has seven active job-history rows.
- **Steps:**
  1. Attempt to delete `DP1` and record the displayed reason.
  2. Attempt to delete `IT`.
  3. Capture the delete request status for each attempt.
  4. Check both records in the Active and All views.
- **Expected Result:**
  - Both deletes are refused with HTTP `409` and a plain-language explanation in the UI.
  - The `IT` explanation reports seven active job-history rows. Both departments remain active and their stamps do not change to `DELETE`.

### TC-06: Create a job and validate required fields

- **Preconditions:** Superadmin/Admin is signed in and has the HR Job Add right. Choose a unique, unused job code.
- **Steps:**
  1. Add a job using a 1-to-4-character alphanumeric code and a title of 20 characters or fewer.
  2. Verify the code is saved in uppercase and the job appears in the list.
  3. Submit the form with the code missing, then with the title missing.
  4. Try a five-character or non-alphanumeric code and a 21-character title.
  5. Repeat a missing-field and invalid-code submission with authenticated `POST /api/jobs` requests.
- **Expected Result:**
  - Valid data creates one active job and the list can find it by its code.
  - Missing and invalid fields show clear validation errors and create no record.
  - Codes are normalized to uppercase; overlength and invalid codes are rejected. Direct API submissions return `400` with field errors and do not create a record.

### TC-07: View, search, and edit a job

- **Preconditions:** An active job exists and the tester has HR access plus the Job Edit right.
- **Steps:**
  1. Open `/hr/jobs` and search by a job code, then by part of its title using different letter case.
  2. Sort by Code, Title, and Employees today; verify the Job history rows count is visible.
  3. Edit the job title and save.
  4. Attempt to save a blank title. Check that the job code is read-only and unchanged.
- **Expected Result:**
  - Search matches code or title regardless of letter case; sorting updates the displayed order.
  - A valid title change is saved and reflected in search results.
  - A blank title is rejected. The job code cannot be changed.

### TC-08: Prevent reuse of active or deleted job codes

- **Preconditions:** `DJ01` is active and `DJ03` is soft-deleted. Superadmin has Job Add and Delete rights.
- **Steps:**
  1. Try to add a job using `DJ01` and then using a different letter case of `DJ01`.
  2. Try to add a job using the deleted code `DJ03`.
  3. Inspect the Active and Inactive lists.
- **Expected Result:**
  - Both active-code attempts are rejected as duplicates; case differences do not create a second code.
  - The deleted code is rejected with a message directing the tester to restore the existing job.
  - Duplicate attempts return `409`; no duplicate rows are created and `DJ03` remains inactive.

### TC-09: Soft-delete and restore an unused job

- **Preconditions:** Superadmin/Admin has Job Delete rights; a regular User has at least one HR right. `DJ04` is active and has no active job-history rows.
- **Steps:**
  1. Delete `DJ04` and confirm the dialog.
  2. Verify the row is inactive for Admin and no longer appears in the active list for User.
  3. Restore `DJ04` from the Inactive tab.
  4. Verify its active status and stamp, and confirm the User can see it again.
- **Expected Result:**
  - Delete soft-deletes the job; the record remains available to Admin on the Inactive tab.
  - Restore returns it to the active list and the stamp starts with `RESTORE`.
  - The job is not physically removed and its code remains reserved.

### TC-10: Verify job-history relationships block deletion of both parent records

- **Preconditions:** Superadmin/Admin has Department and Job Delete rights and View Job History. Fixture `E0001` has an active history row for job `DJ01` in department `DP1`.
- **Steps:**
  1. Open E0001's job history and verify the row dated `2026-01-05` references `DJ01` and `DP1`.
  2. Check that the Department list shows active job-history rows for `DP1` and the Jobs list shows active job-history rows for `DJ01`.
  3. Attempt to delete `DP1`, then attempt to delete `DJ01`.
  4. Capture each delete request status, then reload the job-history view and both lists.
- **Expected Result:**
  - The same active job-history row references both parent records; the Department and Job lists report their respective active history usage.
  - Both deletes are refused with `409` and a reason identifying active job-history rows.
  - `DP1`, `DJ01`, and E0001's history remain active and unchanged.

### TC-11: Verify User and Admin visibility of departments and jobs

- **Preconditions:** `DP2` and `DJ03` are inactive. A regular User with at least one HR right and an Admin/Superadmin can sign in.
- **Steps:**
  1. As User, open `/hr/departments` and `/hr/jobs`; also try adding `?status=all` to each URL.
  2. As Admin/Superadmin, open each screen and select Active, Inactive, and All.
  3. Search for `DP2` and `DJ03` on the Inactive tab.
- **Expected Result:**
  - User sees active records only and cannot expose deleted rows by changing the URL.
  - Admin/Superadmin can view the status tabs, deleted records, and their Status and Stamp columns.
  - The documented starting counts are 10/1/11 for departments and 18/1/19 for jobs, unless prior tests have changed the fixtures.
