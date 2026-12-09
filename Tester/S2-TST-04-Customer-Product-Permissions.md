# Sprint 2 Test Cases — S2-TST-04 Customer and Product Permissions

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-04
- **Branch:** `s2-tst-04`

## Test Environment & Data
- Use an active test account with role **User**, not Superadmin (Superadmins hold every right). Have an Admin or Superadmin prepare the account and assign rights in **User Management → Rights**.
- Before each case, use **None**, select only the specified right, save, and sign in as the test User. The account must have a password and be active. A user with no rights in a module must not be used to test a specific action.
- Use unique `TEST` customer/product records and unused price dates prepared for testing. Use no-sale test data for Delete Price. Have an Admin clean up or restore test data after each case.
- Verify both UI behavior and server enforcement. For denied operations, use an authenticated request with otherwise valid data and confirm HTTP 403 with no data change. APIs return “You do not have this right.” for action-right denials.
- The rights are `customers.add`, `customers.edit`, `customers.delete`, `products.add`, `products.edit`, `products.delete`, `products.priceAdd`, `products.priceEdit`, and `products.priceDelete`.
- There is no separate Price View right: any one Product-module right grants access to the Product and Price history screens. Each price-changing action still requires its own price right.

## TC-01: Deny Access When No Customer or Product Rights Are Granted
- **Preconditions:** Test User is active and has no Customer or Product rights.
- **Steps:**
  1. Sign in as the test User and inspect the sidebar.
  2. Try opening `/customers`, `/products`, and `/prices`.
  3. Try `GET /api/customers/<customer-number>`, `GET /api/products/<product-code>`, and `GET /api/prices/<product-code>/<effective-date>` using the authenticated session.
- **Expected Result:** Customer and Product modules are absent from the sidebar. Module pages and read APIs are denied (HTTP 403); no customer, product, or price data is exposed.

## TC-02: Customer Add Right Grants Add Only
- **Preconditions:** Test User has only `customers.add`; a unique customer number is available.
- **Steps:**
  1. Open **Customers** and confirm **Add Customer** is available while Edit/Delete actions are absent.
  2. Add a valid `TEST` customer with the unique number.
  3. Using the same User session, submit valid `PATCH /api/customers/<customer-number>` and `DELETE /api/customers/<customer-number>` requests for a suitable test record.
- **Expected Result:** Customer list access and Add are allowed, and the customer is created. Edit and Delete actions are not shown; both requests return HTTP 403 and do not change data. Have an Admin clean up the new customer.

## TC-03: Customer Edit Right Grants Edit Only
- **Preconditions:** Test User has only `customers.edit`; an active disposable customer exists.
- **Steps:**
  1. Open **Customers** and confirm Edit is available for the test record while Add/Delete are absent.
  2. Change a customer detail and save.
  3. Submit valid `POST /api/customers` and `DELETE /api/customers/<customer-number>` requests as the test User.
- **Expected Result:** The edit succeeds and the list shows the updated value. Add and Delete requests return HTTP 403; no extra customer is created and no record is deleted.

## TC-04: Customer Delete Right Grants Delete Only
- **Preconditions:** Test User has only `customers.delete`; an active disposable customer with no active sales exists.
- **Steps:**
  1. Open **Customers** and confirm Delete is available while Add/Edit are absent.
  2. Delete the test customer and verify it is no longer on the Active list.
  3. Submit valid `POST /api/customers` and `PATCH /api/customers/<customer-number>` requests. As the User, try the deleted-record list and `POST /api/customers/<customer-number>/restore`.
- **Expected Result:** Delete succeeds. Add/Edit requests and Restore return HTTP 403; the User cannot view deleted rows or restore them. An Admin can verify and restore the test customer for cleanup.

## TC-05: Product Add Right Grants Add Only
- **Preconditions:** Test User has only `products.add`; a unique product code is available.
- **Steps:**
  1. Open **Products** and confirm **Add Product** is available while Edit/Delete are absent.
  2. Add a valid `TEST` product.
  3. Open its Price history and verify it is viewable. Confirm Add Price/Edit Price/Delete Price are absent.
  4. Submit valid product `PATCH`/`DELETE` and price `POST`/`PATCH`/`DELETE` requests as the test User.
- **Expected Result:** Product list and Price history viewing are allowed, and Product Add succeeds. Other Product and all Price mutations return HTTP 403; no denied request changes data. Have an Admin clean up the new product.

## TC-06: Product Edit Right Grants Edit Only
- **Preconditions:** Test User has only `products.edit`; an active disposable product exists.
- **Steps:**
  1. Open **Products** and confirm Edit is available while Add/Delete are absent.
  2. Change the test product's description or unit and save.
  3. Open its Price history, then submit valid Product `POST`/`DELETE` and Price `POST`/`PATCH`/`DELETE` requests as the test User.
- **Expected Result:** Product Edit succeeds and its updated detail is displayed. Product Add/Delete and all Price mutations return HTTP 403. Price history remains viewable because the User has a Product-module right.

## TC-07: Product Delete Right Grants Delete Only
- **Preconditions:** Test User has only `products.delete`; an active disposable product with no active sale lines or prices exists.
- **Steps:**
  1. Open **Products** and confirm Delete is available while Add/Edit are absent.
  2. Delete the test product and verify it is no longer in the Active list.
  3. Submit valid Product `POST`/`PATCH` requests as the test User. Try to view the Inactive list and call `POST /api/products/<product-code>/restore`.
- **Expected Result:** Product Delete succeeds. Add/Edit and Restore return HTTP 403; the User cannot view or restore the deleted product. An Admin can verify and restore it for cleanup.

## TC-08: Price Add Right Grants Add Price Only and Allows History Viewing
- **Preconditions:** Test User has only `products.priceAdd`; an active test product and unused effective date are available.
- **Steps:**
  1. Open **Products** and **Price history**. Confirm both are accessible, Add Price is available, and Product Add/Edit/Delete plus Edit Price/Delete Price are absent.
  2. Add a valid price for the test product.
  3. Submit valid Product `POST`/`PATCH`/`DELETE` and Price `PATCH`/`DELETE` requests as the test User.
- **Expected Result:** The history is viewable and the new price is added. All denied actions return HTTP 403 and leave the records unchanged. An Admin can clean up the added price.

## TC-09: Price Edit Right Grants Edit Price Only
- **Preconditions:** Test User has only `products.priceEdit`; an active, unused test price with no sales is available.
- **Steps:**
  1. Open the product's Price history and confirm Edit Price is available while Add Price/Delete Price are absent.
  2. Edit the price amount or effective date to a valid, unused value and save.
  3. Submit valid Price `POST` and `DELETE` requests as the test User.
- **Expected Result:** The price update succeeds and is reflected in the history. Add/Delete requests return HTTP 403; the price is not added or deleted by either denied request.

## TC-10: Price Delete Right Grants Delete Price Only
- **Preconditions:** Test User has only `products.priceDelete`; an active test price that has no sale lines using it is available.
- **Steps:**
  1. Open the product's Price history and confirm Delete Price is available while Add Price/Edit Price are absent.
  2. Delete the test price.
  3. Submit valid Price `POST` and `PATCH` requests as the test User. Try to view its Inactive row and restore it as the User.
- **Expected Result:** Price Delete succeeds. Add/Edit and Restore requests return HTTP 403; the User cannot view or restore the deleted price. The price remains in the database, and an Admin can verify and restore it for cleanup.

## TC-11: Price Use by Sales Restricts Edit/Delete Despite Granted Rights
- **Preconditions:** Price history contains an active row marked **Used by N sale line(s)** with N greater than zero. Run once with a test User who has only `products.priceEdit`, and separately with a test User who has only `products.priceDelete`.
- **Steps:**
  1. Open the price history for the product and inspect the action for the used price.
  2. If checking server-side enforcement, submit a valid authenticated `PATCH /api/prices/<product-code>/<effective-date>` request for the edit-right User, and `DELETE /api/prices/<product-code>/<effective-date>` for the delete-right User.
- **Expected Result:** The row is marked Locked and has no Edit/Delete button. The API returns HTTP 409 with a clear explanation that changing or deleting the price would affect existing sales. The price and sale amounts remain unchanged.

## TC-12: Verify Rights Changes Take Effect
- **Preconditions:** An Admin can edit the test User's rights; the User currently has one Customer, Product, or Price right.
- **Steps:**
  1. As Admin, open the test User's Rights dialog, select **None**, and save.
  2. Sign in again as the test User and retry the previously allowed module/action.
  3. Grant exactly one different right and repeat the check for its corresponding action.
- **Expected Result:** Revoked rights remove the corresponding action and server access. The newly granted right enables only its action; unrelated action buttons remain absent and their APIs remain denied.
