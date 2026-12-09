# Sprint 2 Test Cases — S2-TST-03 Soft Delete and Restore

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-03
- **Branch:** `s2-tst-03`

## Test Environment & Data
- Use the Sprint 2 test database and an account with the relevant customer/product delete rights. Restoring requires an Admin or Superadmin account with the same delete right.
- Confirm the baseline in `DBAdminMarkDowns/SPRINT2_TEST_DATA_ASSUMPTIONS.md` before using fixture counts: customers are 89 Active / 1 Inactive / 90 All; products are 64 Active / 1 Inactive / 65 All.
- Admin and Superadmin users can view the Active, Inactive, and All tabs, including status and stamp. Other roles see active records only.
- Deletion is a soft delete; it does not physically remove a record. Do not hard-delete or reuse its key. Restore records changed during testing so the fixture data is left as found.

## TC-01: Soft-Delete an Eligible Customer
- **Preconditions:** Signed in as Admin/Superadmin with the customer delete right; fixture data is at baseline. Customer D0001 has no active sales.
- **Steps:**
  1. Open **Customers** and find D0001 on the Active tab.
  2. Select **Delete**, verify the confirmation names D0001, and confirm.
  3. Open the Inactive tab and search for D0001.
- **Expected Result:** D0001 disappears from Active and appears on Inactive with a DELETE stamp. The delete succeeds without removing the record. Restore D0001 after verification.

## TC-02: Block Customer Deletion While Active Sales Exist
- **Preconditions:** Signed in with the customer delete right; fixture data is at baseline. Customer C0001 has 3 active sales (C0015 is an alternative fixture with 1 active sale).
- **Steps:**
  1. Find C0001 on the Active customer list and select **Delete**.
  2. Confirm the deletion.
- **Expected Result:** The request is refused with a clear message that 3 active sales still exist. The confirmation shows the reason, C0001 remains Active, and its details and related sales are unchanged.

## TC-03: Soft-Delete an Eligible Product
- **Preconditions:** Signed in as Admin/Superadmin with the product delete right; fixture data is at baseline. Product DM0006 has no active prices or sale lines.
- **Steps:**
  1. Open **Products** and find DM0006 on the Active tab.
  2. Select **Delete**, verify the confirmation names DM0006, and confirm.
  3. Search for DM0006 on the Inactive tab.
- **Expected Result:** The delete succeeds. DM0006 disappears from Active and appears on Inactive with a DELETE stamp. Its record is retained. Restore DM0006 after verification.

## TC-04: Block Product Deletion While an Active Price Exists
- **Preconditions:** Signed in with the product delete right; fixture data is at baseline. DM0002 has no active sale lines and has 1 active price.
- **Steps:**
  1. Attempt to delete DM0002 from the Active product list and confirm.
  2. Check DM0002 on the Active list and open its price history.
- **Expected Result:** Deletion is refused with a clear reason and detail equivalent to “0 active sale line(s) and 1 active price(s) still exist for this product.” DM0002 remains active and its price history is unchanged.

## TC-05: Block Product Deletion While Active Sale Lines Exist
- **Preconditions:** Signed in with the product delete right; fixture data is at baseline. NB0005 has 26 active sale lines and 1 active price.
- **Steps:**
  1. Attempt to delete NB0005 from the Active product list and confirm.
  2. Check the product and its price history after the refusal.
- **Expected Result:** Deletion is refused with a clear reason and detail equivalent to “26 active sale line(s) and 1 active price(s) still exist for this product.” NB0005 and its related records remain unchanged.

## TC-06: Allow Product Deletion After Active Children Are Resolved
- **Preconditions:** Signed in with product and price delete rights; fixture data is at baseline. DM0008 has 1 active price, no active sale lines, and no active sales using the price.
- **Steps:**
  1. Attempt to delete DM0008 before resolving its active price.
  2. Open DM0008's price history, soft-delete its price dated `2026-03-01`, and confirm the price deletion.
  3. Return to Products and delete DM0008.
  4. As Admin/Superadmin, verify DM0008 is Inactive and the price is still present on the Inactive price-history tab.
- **Expected Result:** The first product deletion is blocked because an active price remains. After the price is soft-deleted, product deletion succeeds. Both records remain stored with DELETE stamps; the price row remains available in price history and is not hard-deleted. Restore the product and price in TC-08.

## TC-07: Restore Previously Deleted Customer and Product
- **Preconditions:** Signed in as Admin/Superadmin with customer and product delete rights. The baseline fixtures D0004 and DM0004 are Inactive.
- **Steps:**
  1. Open the Inactive customer tab, select **Restore** for D0004, and confirm.
  2. Open the Inactive product tab, select **Restore** for DM0004, and confirm.
  3. Check both records on their Active tabs.
- **Expected Result:** Each record becomes Active, retains its original details, and has a RESTORE stamp. Each disappears from Inactive and appears on Active. Soft-delete D0004 and DM0004 again after verification to restore the baseline.

## TC-08: Restore a Product Before Its Deleted Price
- **Preconditions:** TC-06 has soft-deleted DM0008's price and product; signed in as Admin/Superadmin with the product and price delete rights.
- **Steps:**
  1. On the Inactive price-history tab, try to restore DM0008's price before restoring the product.
  2. Restore DM0008 from the Inactive product tab.
  3. Confirm the price is still Inactive, then restore its `2026-03-01` price from the Inactive price-history tab.
- **Expected Result:** Restoring the price while its product is deleted is refused with a clear “restore the product first” message. Restoring the product does not automatically restore the price. After restoring the product, restoring the price succeeds; both records appear Active with RESTORE stamps.

## TC-09: Verify Active and Deleted List Visibility by Role
- **Preconditions:** At least one customer and product are soft-deleted (for example, D0004 and DM0004 before TC-07); have Admin/Superadmin and a non-admin account with access to the relevant lists.
- **Steps:**
  1. As Admin/Superadmin, view Active, Inactive, and All for Customers and Products. Check the status, stamp, counts, and available Restore actions.
  2. As a non-admin, search for the deleted records and request `status=inactive` in the list URL.
  3. If checking restore authorization, attempt the restore endpoint as the non-admin.
- **Expected Result:** Admin/Superadmin sees deleted rows only on Inactive/All, with DELETE stamps and Restore actions; restored rows return to Active with RESTORE stamps. Non-admin users see active rows only, cannot reveal deleted rows by URL, and cannot restore them.
