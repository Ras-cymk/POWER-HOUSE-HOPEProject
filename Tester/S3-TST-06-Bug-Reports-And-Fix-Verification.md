# Sprint 3 Bug Reports and Fix Verification — S3-TST-06

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 3
- **Task ID:** S3-TST-06
- **Branch:** `s3-tst-06`

## Purpose and Test Data

Use this document to record reproducible defects and verify fixes for Sprint 3 Human Resources features: departments, jobs, employees, job history, separation dates, salaries, and per-right permissions.

The scenarios below are investigation candidates based on the current routes, screens, and documented fixtures. They are **not confirmed defects**. Record an actual result only after executing a scenario; do not file a candidate as a bug if it passes.

- Use an isolated test database with the required migrations. Before fixture-based cases, compare the data with the [Sprint 3 test-data assumptions](../DBAdminMarkDowns/SPRINT3_TEST_DATA_ASSUMPTIONS_S3-DBA-05.md).
- Confirm the baseline before changes: Employees 39 active / 1 inactive / 40 total; Departments 10 / 1 / 11; Jobs 18 / 1 / 19; Job history 63 / 2 / 65.
- Use a Superadmin or Admin for setup and inactive-record checks, and approved User accounts configured with only the rights under test.
- Restore changed fixtures to their original values and active/deleted state. Records are soft-deleted, not physically removed; use a resettable database for tests that create records.
- For direct API checks, record the test account's granted rights, HTTP status, sanitized response, and whether data changed. Do not include passwords, tokens, or real employee salary data in evidence; use only the documented fictional fixtures.

## Severity and Priority

- **Severity:** Critical = confirmed sensitive-data exposure or unrecoverable data loss; High = material data-integrity, authorization, or core-workflow failure; Medium = incorrect behavior with a workable alternative; Low = cosmetic or minor usability issue.
- **Priority:** P1 = fix before relying on the affected workflow; P2 = fix in the next planned work; P3 = schedule when capacity allows.
- Candidate severity and priority are provisional. Confirm them during triage based on reproducibility and impact.

## Bug Report Template

Copy this entry for each confirmed defect. Replace every prompt with observed information; attach sanitized evidence where useful.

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

## Sprint 3 Reproduction Candidates

### BR-01: Parent record deletion bypasses active job-history protections

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-01, S3-DEV-02, S3-DEV-05, S3-DBA-04
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Admin or Superadmin has `hr.deptDelete`, `hr.jobDelete`, and `hr.empDelete`. Fixtures match the assumptions: `IT` has 7 active job-history rows, `SA1` has 13, and employee `00001` has 2 active job-history rows.
- **Reproduction steps:**
  1. Attempt to delete department `IT`; record the UI message and API response.
  2. Attempt to delete job `SA1`.
  3. Attempt to delete employee `00001`.
  4. Reload the records and verify their status, stamps, and related job-history rows.
- **Expected behavior:** Each delete is refused with a clear reason and active-child count. Each parent remains active, its stamp does not change to `DELETE`, and its job-history rows remain unchanged.
- **Actual behavior:** Not yet observed. Record the exact message/status and before/after record states.
- **Fix verification:** FV-01
- **Regression checks:** RG-01

### BR-02: Separation-date changes conflict with hire dates or scheduled job history

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-04, S3-DEV-05, S3-DBA-01
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** User has `hr.empEdit`. Fixture `E0001` has a job-history change dated 2027-02-01; `E0002` has a separation date of 2026-08-31 but remains an active employee record.
- **Reproduction steps:**
  1. Edit `E0001` and set its separation date to 2027-01-31, before the scheduled job change.
  2. Save and record the validation message and API status.
  3. Reopen `E0001` and verify whether the attempted date persisted.
  4. In the employee list, compare `E0002` under the employment filter and the Active/Inactive record tabs.
- **Expected behavior:** The separation date before the later job-history change is rejected with a clear explanation and is not saved. `E0002` is still an active record even though the employee has left; employment status and soft-delete status remain distinct.
- **Actual behavior:** Not yet observed. Record the displayed status, message/status code, and saved date.
- **Fix verification:** FV-02
- **Regression checks:** RG-02

### BR-03: Job-history dates or salary values produce an incorrect current-job timeline

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-06, S3-DEV-07, S3-DBA-01, S3-DBA-02
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** User has `hr.jhView` and the required job-history action right. Fixtures `E0001`, `E0006`, `E0007`, and `E0008` match the assumptions.
- **Reproduction steps:**
  1. Try to add a different job for `E0001` on its already-used effective date, 2026-07-01.
  2. Try a job-history date before an employee's hire date and a date after a separated employee's separation date.
  3. Try a negative salary and a salary with more than two decimal places. Verify that zero salary remains valid.
  4. Open `E0001`'s timeline and compare its current and scheduled jobs with the Manila date and effective dates.
  5. Check `E0008`'s deleted 2026-10-01 row on the Inactive tab and verify that it does not determine the current job.
- **Expected behavior:** A duplicate employee/effective date is rejected even when the job differs; dates outside the employee's hire/separation bounds are rejected. Negative, malformed, over-precision, or over-limit salaries are rejected; zero is accepted. Future changes remain scheduled until their effective date, and deleted rows do not affect the current job.
- **Actual behavior:** Not yet observed. Record messages, HTTP statuses, date ordering, current-job result, and whether invalid data persisted.
- **Fix verification:** FV-03
- **Regression checks:** RG-03

### BR-04: Salary appears in a screen or response without View Job History

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-06, S3-DEV-07, S3-DEV-08
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Use an approved User with an HR right such as `hr.empEdit`, but without `hr.jhView`. For write-response checks, use separate test accounts with `hr.jhAdd` or `hr.jhEdit` but without `hr.jhView`. Use the fictional salary fixtures only.
- **Reproduction steps:**
  1. Open the employee list and profile for `E0001`; inspect the rendered page and response for salary values or a visible job timeline.
  2. Request `/hr/job-history` and the job-record API for a documented fixture while signed in as the User.
  3. If testing a write right, submit a valid job-history Add or Edit request and inspect the response body for salary fields.
  4. If the account also has `reports.empJobHistory`, open and print the Employee Job History report without `hr.jhView`.
- **Expected behavior:** Without `hr.jhView`, no screen, response body, page source, or print view exposes salary data. Job-history read pages and APIs are denied; any independently permitted write response must not disclose salary values. The report may show job-history details but omits the salary column and values.
- **Actual behavior:** Not yet observed. Record the tested rights, HTTP status, and whether any salary field/value appeared; redact salary values from shared evidence.
- **Fix verification:** FV-04
- **Regression checks:** RG-04

### BR-05: HR action rights are enforced only in the interface

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-01 through S3-DEV-08
- **Severity / priority:** High / P1 (provisional)
- **Preconditions:** Admin or Superadmin can configure an approved User. A disposable test record is available for write attempts.
- **Reproduction steps:**
  1. Grant the User only one action right at a time: `hr.deptAdd`, `hr.deptEdit`, `hr.deptDelete`, `hr.jobAdd`, `hr.jobEdit`, `hr.jobDelete`, `hr.empAdd`, `hr.empEdit`, or `hr.empDelete`.
  2. Verify the matching UI action is available and unrelated action controls are absent.
  3. Revoke the action right and submit its corresponding direct API request; also try a different action whose right is absent.
  4. Separately test `hr.jhView` without job-history write rights, then test each of `hr.jhAdd`, `hr.jhEdit`, and `hr.jhDelete` with `hr.jhView` retained for the UI workflow.
  5. Attempt a job-history write with its specific action right removed.
- **Expected behavior:** UI controls match the granted right, and the server independently refuses every ungranted write with HTTP 403 and no data change. `hr.jhView` controls access to job-history viewing; it does not grant Add/Edit/Delete. Restore uses the corresponding Delete right and a role allowed to view deleted records.
- **Actual behavior:** Not yet observed. Record the right set, control visibility, endpoint, response status, and before/after values.
- **Fix verification:** FV-05
- **Regression checks:** RG-04

### BR-06: Employee search or filters confuse employment status with deleted-record status

- **Status:** Candidate; not yet reproduced
- **Related work:** S3-DEV-03, S3-DEV-05, S3-DBA-06
- **Severity / priority:** Medium / P2 (provisional)
- **Preconditions:** Active and deleted demo employees match the test-data assumptions. User has any HR right; Admin or Superadmin can view inactive records.
- **Reproduction steps:**
  1. Search for `o'brien`, `%`, `_`, `reyes`, `cruz`, and `e000`.
  2. Filter for employees who have left and then inspect the Active/Inactive status tabs.
  3. As User, request `?status=all` or `?status=inactive` directly and search for `E0003`.
- **Expected behavior:** Search is case-insensitive, treats `%` and `_` literally, and safely handles the apostrophe. `E0002` appears as an active record with employment status Left; deleted `E0003` appears only in Admin/Superadmin inactive/all views. A User cannot reveal deleted records by changing the URL.
- **Actual behavior:** Not yet observed. Record result counts, returned employee numbers, selected filters, and status codes.
- **Fix verification:** FV-06
- **Regression checks:** RG-02

## Fix Verification Cases

After a developer links a fix commit or PR, run the matching case against that build. Record Pass / Fail / Blocked / Not run, the tested commit, date, and sanitized evidence in the related bug entry.

### FV-01: Verify department, job, and employee delete guards

- **Preconditions:** Isolated test data matches the assumptions; account has the corresponding Delete rights.
- **Steps:**
  1. Attempt to delete `IT`, `SA1`, and employee `00001`.
  2. Record each response and inspect the parent and child rows afterward.
  3. Confirm no parent stamp or status changed.
- **Expected Result:** Each deletion is refused with HTTP 409 and a plain-language reason identifying the active child type/count. All three parent records remain active and their active job-history rows remain unchanged.

### FV-02: Verify employee hire/separation date validation

- **Preconditions:** Account has `hr.empEdit`; fixtures `E0001` and `E0002` are unchanged.
- **Steps:**
  1. Set `E0001`'s separation date to 2027-01-31 while its later job change remains dated 2027-02-01.
  2. Try a hire date later than the employee's first active job date.
  3. Verify `E0002` remains an active record and is returned by the employment filter for employees who have left.
- **Expected Result:** Inconsistent dates are rejected with a field-specific explanation and no invalid value is saved. An employee's separation date does not itself soft-delete the employee record.

### FV-03: Verify job-history validation and as-of behavior

- **Preconditions:** Account has `hr.jhView` and the write rights used. Fixtures are restored before the test.
- **Steps:**
  1. Try to add a different job for `E0001` on 2026-07-01, which is already occupied.
  2. Try a date before hire, after separation, and beyond the allowed one-year scheduling window.
  3. Try negative, malformed, over-precision, and over-limit salary values; verify that salary zero remains valid.
  4. Compare the current job and scheduled entry on `E0001`'s history and profile, using Philippine time to determine which date applies.
  5. Verify the deleted `E0008` row is excluded from active history and current-job calculations.
- **Expected Result:** Invalid or duplicate entries are rejected without changing history; salary zero is accepted and invalid salary values are refused. The timeline is chronological and its current/scheduled labels agree with the effective dates. Deleted history never determines the current job.

### FV-04: Verify salary confidentiality across HR screens and responses

- **Preconditions:** Prepare separate approved Users with `hr.empEdit` only, `hr.jhAdd` only, or `hr.jhEdit` only, as applicable; none has `hr.jhView`. Optionally grant `reports.empJobHistory` for the report check.
- **Steps:**
  1. Open `E0001`'s employee list row and profile; inspect the page source and network response.
  2. Request `/hr/job-history` and a documented job-history record API.
  3. Exercise a permitted Add/Edit operation only in a disposable database and inspect its success response.
  4. If available, inspect the Employee Job History report and its print view.
- **Expected Result:** No salary appears in any response or rendered output without `hr.jhView`. Job-history reads are denied; permitted write actions either return no salary data or are denied according to the approved access design. The report omits salary values and its salary column.

### FV-05: Verify every HR per-right control and endpoint

- **Preconditions:** Admin or Superadmin can update rights; approved User accounts and disposable test records are available.
- **Steps:**
  1. For Department, Job, and Employee, grant each Add/Edit/Delete right individually and verify only that action is available.
  2. For Job History, verify `hr.jhView` grants read access but not write actions.
  3. Grant `hr.jhView` plus one of `hr.jhAdd`, `hr.jhEdit`, or `hr.jhDelete` at a time and verify only that write action is available.
  4. Revoke each action right and retry its API operation directly; test a User with no HR rights against an HR page and API.
- **Expected Result:** Each granted action succeeds only for its intended right. Ungranted writes and access without any HR right return 403 without changing data. Job-history viewing and salary visibility require `hr.jhView`; write rights do not grant other actions.

### FV-06: Verify employee search, employment filters, and record status

- **Preconditions:** The employee fixtures and baseline counts match the assumptions document; one User and one Admin/Superadmin account are available.
- **Steps:**
  1. Search for `reyes`, `smith`, `ana`, `o'brien`, `%`, `_`, `cruz`, `e000`, and `zzzz`.
  2. Compare results with the documented counts and apply employment and department/job filters.
  3. As Admin, locate `E0003` under Inactive; as User, try to expose it with status query parameters.
- **Expected Result:** Searches return the documented counts, special characters are treated literally, and filters remain consistent. Employment status (left) is distinct from record status (deleted); Users cannot access deleted employees.

## Regression Checks After a Fix

Run the applicable checks even when the reported defect appears isolated.

### RG-01: Department/job hierarchy and soft-delete regression

- **Preconditions:** Department/job fixtures are restored; Admin and User accounts have the intended HR rights.
- **Steps:**
  1. Search and sort the Department and Job lists.
  2. Verify active history counts for `IT` and `SA1`, and inspect the inactive tabs for `DP2` and `DJ03` as Admin.
  3. As User, try inactive status query parameters.
- **Expected Result:** Search and counts remain consistent with active job history. Admin can view inactive records; User sees active records only. Parent records with active history remain protected from deletion.

### RG-02: Employee list/profile and separation regression

- **Preconditions:** Employee fixtures are restored; User has an HR right and Admin can view inactive records.
- **Steps:**
  1. Search and filter employees, including `E0002`, `E0003`, and `E0004`.
  2. Open `E0004`'s profile and verify its no-job state.
  3. Verify `E0002` is left but active and `E0003` is left and deleted.
- **Expected Result:** Search, filters, profile links, and current job/department display remain correct. A missing job shows as no job; leaving does not delete a record; deleted records remain hidden from User accounts.

### RG-03: Job-history timeline and salary regression

- **Preconditions:** Job-history fixtures are restored; test account has `hr.jhView`.
- **Steps:**
  1. Compare `E0001`'s current and future job entries on the history page and employee profile.
  2. Check the zero-salary and maximum-salary fixtures and `E0008`'s inactive row.
  3. Compare the current job with the date-effective history row.
- **Expected Result:** Timeline values, effective dates, and current/scheduled labels agree. Zero and maximum allowed salaries render correctly to an authorized viewer; deleted history is excluded from active/current results.

### RG-04: HR permission and salary-privacy regression

- **Preconditions:** User accounts are configured with a known set of HR rights; no-right and restricted-right accounts are available.
- **Steps:**
  1. Compare UI controls with each account's granted HR rights.
  2. Attempt direct API actions without their corresponding rights.
  3. Check employee profile, job-history page/API, and the optional job-history report for salary data when `hr.jhView` is absent.
- **Expected Result:** Server authorization matches the UI; unauthorized requests return 403 and do not modify data. Salary remains unavailable everywhere without View Job History.
