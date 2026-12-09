# Job History Test Cases — S3-TST-03

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 3
- **Task ID:** S3-TST-03
- **Branch:** `s3-tst-03`

## Scope and Test Data

Verify job-history entry creation and correction, effective-date rules, salary validation, chronological views, future scheduling, and the behavior of deleted history rows.

- Use an isolated test database with current migrations. Before fixture-based tests, compare records and counts with [SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md](../DBAdminMarkDowns/SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md).
- Expected starting counts are 63 active, 2 inactive, and 65 total job-history rows. A regular User sees active rows only; Admin/Superadmin can select Active, Inactive, and All. Job-history pages and responses containing salary require the View Job History right (`hr.jhView`); Add/Edit/Delete require their corresponding rights.
- A job-history row applies from its effective date until the next active row. A future-dated row is scheduled and does not change today's job until its date arrives. The employee's job/department today and profile timeline are derived from active job history.
- Effective dates must be real dates on or after hire, on or before a separation date (if present), and no more than 365 days ahead. An employee may have only one active job-history row on a date. A deleted row frees its date for a different job, but its same employee/job/date key cannot be added again; restore or edit the deleted row instead.
- Salary is required, may be zero, must be non-negative with at most two decimal places, and cannot exceed `99,999,999.99`. It is displayed with two decimal places and thousands separators.
- Use a disposable active `TEST` employee with no job history for new-row cases. Do not hard-delete records; test-created rows remain in the database, so reset the isolated test database to its fixture snapshot after testing. Restore fixture rows to their initial statuses.

## Test Cases

### TC-01: Add a valid first job-history record

- **Preconditions:** Superadmin/Admin has View Job History and Job History Add rights. An active test employee has no job history, an established hire date, and no separation date. Select an active job and department.
- **Steps:**
  1. Open `/hr/job-history?employee=<empno>` and confirm there is no job record.
  2. Add a record using the employee, active job, active department, an effective date on or after hire and no later than today, and salary `35000.00`.
  3. Reopen the employee's job-history page and profile.
- **Expected Result:**
  - The record is created once; the add API returns HTTP `201`.
  - The row shows the correct employee, job, department, effective date, and salary `35,000.00`.
  - The row is identified as the employee's first/current job, and the employee's current job and department update accordingly.
  - The saved row remains after reloading the page.

### TC-02: Validate required fields and salary values

- **Preconditions:** Superadmin/Admin has View Job History and Job History Add/Edit rights. Use an active test employee and an unused effective date.
- **Steps:**
  1. Submit the Add Job Record form with each required field omitted in turn: employee, job, department, effective date, and salary.
  2. Repeat representative missing-field submissions using authenticated `POST /api/job-history` requests.
  3. Try salary values `abc`, `-0.01`, `1.234`, and `100000000.00`.
  4. Add a valid record with salary `0`; verify the displayed amount.
  5. Edit that record's salary to `99999999.99`; then try an invalid negative, over-precision, and over-maximum salary.
- **Expected Result:**
  - Missing and malformed values show clear field-level validation messages; direct API submissions return HTTP `400` with field errors and do not create a record.
  - Negative salary, more than two decimal places, non-numeric text, and values above the maximum are rejected without changing the saved record.
  - Salary `0` is accepted and displayed as `0.00`; `99999999.99` is accepted and displayed as `99,999,999.99`.

### TC-03: Enforce hire, separation, and future-date limits

- **Preconditions:** Superadmin/Admin has Job History Add rights. Fixture employees `E0001` and `E0002` are unchanged, and an active test employee is available. Select active job and department values.
- **Steps:**
  1. For `E0001`, submit a job record dated `2026-01-04`, one day before the hire date `2026-01-05`.
  2. For `E0002`, submit a job record dated `2026-09-01`, after the separation date `2026-08-31`.
  3. For the active test employee, try an impossible date, a date exactly 365 days after today's Philippine date, and a date 366 days after today.
  4. Capture the API response for each attempt and check the employee's history.
- **Expected Result:**
  - The before-hire and after-separation entries are rejected with a clear explanation and HTTP `400`.
  - An impossible date or a date 366 days ahead is rejected with a field error and HTTP `400`; the date exactly 365 days ahead is accepted and marked Scheduled.
  - No rejected entry appears in the active history or changes the employee's current job.

### TC-04: Accept backdated entries and schedule a future change

- **Preconditions:** Superadmin/Admin has View Job History and Job History Add rights. A test employee has been employed for at least 60 days, has no job-history rows, and has no separation date. At least one active job and department are available.
- **Steps:**
  1. Add a record effective 30 days ago.
  2. Add another record effective 60 days ago, entering it after the newer record.
  3. Add a third record effective 30 days in the future, within the 365-day limit.
  4. Open the employee's history and profile today; verify the row order and current job.
  5. Verify the future row is not current before its effective date; rerun the check on/after that date (or use the test environment's supported time control).
- **Expected Result:**
  - Both backdated entries are accepted if each is on or after hire and uses a distinct date.
  - History is ordered by effective date, not entry order; the future row is marked Scheduled.
  - Before the future date, the most recent past row remains the current job. On/after that date, the future row becomes current.

### TC-05: View the chronological fixture timeline and verify persistence

- **Preconditions:** Fixture `E0001` has the documented three active rows and tester has View Job History.
- **Steps:**
  1. Open `/hr/job-history?employee=E0001` and verify all three rows appear newest first; sort by Effective date in both directions.
  2. Open E0001's profile and compare its job timeline, job/department names, effective dates, and salary amounts with the history list.
  3. Reload both pages and verify the same records, order, and values remain.
  4. Review the current and scheduled labels using today's Philippine date.
- **Expected Result:**
  - The rows are dated `2026-01-05`, `2026-07-01`, and `2027-02-01`, with salaries `31,000.00`, `38,500.55`, and `41,250.25`.
  - The history list sorts by effective date as selected, and the profile timeline orders the newest record first.
  - Before `2027-02-01`, Team Lead (`DJ02`) remains current and Department Head (`DJ05`) is Scheduled. On/after that date, Department Head is current.
  - Reloading does not duplicate or lose entries. The profile and history list agree on the active job and department.

### TC-06: Prevent two active rows on one employee/date and handle deleted twins

- **Preconditions:** Superadmin/Admin has View Job History and Job History Add/Delete rights; Admin/Superadmin also has the role needed to view deleted rows. Fixture `E0001` has an active row dated `2026-07-01`; fixture `E0008` has a deleted `DJ01` row dated `2026-10-01`.
- **Steps:**
  1. Try to add a different job for `E0001` on `2026-07-01`.
  2. Try to add the same `E0008`/`DJ01`/`2026-10-01` combination as its deleted row.
  3. Add a different active job for `E0008` on `2026-10-01`, then try to restore the deleted `DJ01` row while the new row is active.
  4. Soft-delete the new row, restore the original `DJ01` row, then soft-delete it again to return it to its initial status.
- **Expected Result:**
  - A second active row for the same employee/date is rejected with HTTP `409` and a clear duplicate-date message.
  - The same employee/job/date as a deleted row is rejected with HTTP `409` and guidance to restore or edit the deleted row.
  - A different job may use the date freed by a deleted row, but restoring the original while that date is occupied is refused with HTTP `409`.
  - After the competing row is deleted, the original can be restored. The fixture row is returned to its original deleted state.

### TC-07: Edit a history row and confirm the correction persists

- **Preconditions:** Superadmin/Admin has View Job History and Job History Edit rights. A test employee has at least two active history rows on distinct dates.
- **Steps:**
  1. Edit the newer row's salary only and save.
  2. Reload the employee's history and profile timeline; inspect the changed row and the change description.
  3. Correct the row's effective date to another unused date that satisfies the employee's hire/separation and future-date rules.
  4. Reload the page and verify the row at its new date. Attempt to load the former employee/job/date key.
- **Expected Result:**
  - A salary-only edit updates the existing row and is described as a salary change; no duplicate row is created.
  - The corrected salary and effective date persist in the history list and profile timeline after reload.
  - When the effective date changes, the row is shown at the new date and the former key no longer returns an active record.
  - Any rejected correction leaves the original saved row unchanged.
