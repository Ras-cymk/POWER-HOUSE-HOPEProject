# Sprint 1 Regression Test Cases — S2-TST-05

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-05
- **Branch:** `s2-tst-05`

## Scope

Verify the Sprint 1 account, user-management, rights, and navigation workflows still work after Sprint 2 changes. Customer, product, price-history, and other later-sprint CRUD behavior is outside this regression scope.

## Test Environment and Data

- Run the application against an isolated test database with the current migrations and seeded Superadmin and Admin accounts.
- Use disposable test accounts with unique addresses (for example, `test_s2tst05_<case>@example.com`); do not use real customer or employee data.
- When SMTP is not configured, retrieve set-password and reset links from the local Flask terminal. Keep tokens within the test environment.
- Use a separate browser or private window for the account under test when checking blocking, permissions, and logout.
- Restore test users' roles and rights after testing. The application does not provide a user-delete action.

## Test Cases

### TC-01: Register an account and validate registration fields

- **Preconditions:** The landing page is open without a signed-in session. The test email address is not already registered.
- **Steps:**
  1. Register with a first name, last name, and valid unique email address.
  2. Try to sign in before the account is approved.
  3. Try registering with a missing name, a malformed email address, and the same email address again (including a case variation).
- **Expected Result:**
  - Valid registration succeeds and creates a `user` account in `pending` status without a password.
  - The page explains that the account is waiting for approval. The pending account cannot access `/home`.
  - Missing or malformed values are rejected with a clear validation message. A duplicate address is rejected and does not create another account.

### TC-02: Approve a pending account and set its first password

- **Preconditions:** A pending account from TC-01 exists. A Superadmin can access User Management.
- **Steps:**
  1. Sign in as Superadmin, open User Management, find the pending account, and approve it.
  2. Retrieve its one-time set-password link from the test email or local Flask terminal.
  3. Open the link. Submit a password that is too short and then a pair of passwords that do not match.
  4. Submit a valid matching password, then try using the same link again.
  5. Sign in as the new user with the saved password.
- **Expected Result:**
  - Approval activates the account and issues a set-password link; the account remains a regular `user`.
  - Invalid password submissions are rejected with a useful message and do not set a password.
  - A valid password is accepted and the user is sent to the sign-in flow. The one-time link cannot be used again.
  - The new user can sign in and reaches `/home`.

### TC-03: Sign in, reject invalid credentials, and log out

- **Preconditions:** An active, unblocked test account has a password.
- **Steps:**
  1. Sign in with the correct email and password.
  2. Sign out using the navigation control.
  3. Try again with a wrong password and with an unknown email.
  4. After signing out, open `/home` and request `/api/me/rights`.
- **Expected Result:**
  - Correct credentials start a session and redirect to `/home`.
  - Wrong credentials do not start a session and return the same generic login failure as an unknown email.
  - Logout clears the session. `/home` returns the browser to the sign-in flow, and the API request returns `401` without exposing account data.

### TC-04: Reset a password using a one-time link

- **Preconditions:** An active, unblocked test account has a password. A local email capture method is available.
- **Steps:**
  1. Submit the account email on the Forgot Password page and note the confirmation.
  2. Submit an unknown test email and compare the confirmation.
  3. Open the reset link for the active account and submit mismatched passwords, then a valid matching password.
  4. Try the reset link again. Sign in with the new password, then try the old password.
- **Expected Result:**
  - The confirmation is the same for known and unknown emails; only an eligible account receives a reset link.
  - The link can be used once within its 30-minute validity period. Invalid password submissions are rejected.
  - After a successful reset, the new password works, the old password fails, and reusing the link is rejected.

### TC-05: Admin adds, edits, blocks, and unblocks a user

- **Preconditions:** An Admin account and a separate active test user are available. The Admin is signed in.
- **Steps:**
  1. Open User Management and add a new user with valid names and a unique email address.
  2. Search for the new user by email, edit the first and last names, and verify the email remains read-only.
  3. Sign in as the test user in a separate browser, then block that user from the Admin session.
  4. In the test user's browser, make another request; then try signing in again while blocked.
  5. Unblock the user and sign in again.
- **Expected Result:**
  - The added account is active with the `user` role and receives a one-time set-password link.
  - Name changes are saved; the sign-in email cannot be changed through Edit User.
  - Blocking prevents a new sign-in and clears the existing session on the user's next request.
  - After unblocking, the user can sign in again.

### TC-06: Superadmin role changes and account safeguards

- **Preconditions:** A Superadmin, an active test user, and a pending test user are available.
- **Steps:**
  1. As Superadmin, change the active test user's role from `user` to `admin`, then change it back.
  2. Try to make the pending test user an Admin before approval.
  3. Try changing the signed-in Superadmin's own role or blocking their own account.
  4. Sign in as Admin and try to use the role-change action on a user.
- **Expected Result:**
  - Superadmin can promote an active user to Admin and return that account to User.
  - A pending account cannot be promoted until it is active.
  - A Superadmin cannot change or block their own account; the account remains active with its original role.
  - An Admin cannot change roles; the action is unavailable in the UI and a direct request is denied.

### TC-07: Save rights and verify module navigation follows them

- **Preconditions:** A regular test user and an Admin or Superadmin who can manage that user's rights are available.
- **Steps:**
  1. In User Management, open the test user's Rights dialog, select **None**, and save.
  2. Sign in as the test user, open `/home`, request `/api/me/rights`, and try opening `/modules/customer` directly.
  3. Grant the user one Customer right (for example, `customers.add`) and save.
  4. Reload `/home`, request `/api/me/rights` again, and follow the Customer tile or sidebar link.
  5. As Superadmin, verify the home page still provides access to all available modules.
- **Expected Result:**
  - With no rights, the user sees the no-modules message, the rights API reports no granted rights, and direct access to the Customer module is denied with `403`.
  - After a Customer right is saved, the Customer navigation appears, the API reports the granted right, and the module route opens its screen.
  - Superadmin access is not reduced by changes to another user's rights.

### TC-08: Restrict User Management to Admin and Superadmin roles

- **Preconditions:** Active User, Admin, and Superadmin test accounts are available.
- **Steps:**
  1. Sign in as the regular User and check the home-page navigation for User Management.
  2. Try opening `/users` and requesting `/api/users` directly.
  3. Repeat the navigation check as Admin and Superadmin.
- **Expected Result:**
  - A regular User has no User Management navigation and receives `403` for both direct requests; no user records are disclosed.
  - Admin and Superadmin can open User Management and retrieve only the accounts their roles are allowed to manage.
