# Sprint 2 Test Cases — S2-TST-02 Product and Price History

- **Tester:** Sibulo, Michael
- **Sprint:** Sprint 2
- **Task ID:** S2-TST-02
- **Branch:** `s2-tst-02`

## Test Environment & Data
- Use the Sprint 2 test database and an account with the rights needed for each action: `products.add`, `products.edit`, `products.delete`, `products.priceAdd`, `products.priceEdit`, and/or `products.priceDelete`.
- Products and prices are managed separately. Adding a product creates it without a price; add the initial price from its Price history page.
- Product codes are 1–6 letters or digits, descriptions are limited to 30 characters, and supported units are `pc`, `ea`, `mtr`, `pkg`, and `ltr`.
- Prices must be greater than 0, no more than `99,999,999.99`, and have at most 2 decimal places. Effective dates must be real dates from `1900-01-01` through `2100-12-31`. A product cannot have two prices with the same effective date, including when a price at that date was deleted.
- Before testing with fixtures, confirm the baseline in `DBAdminMarkDowns/SPRINT2_TEST_DATA_ASSUMPTIONS.md`: 64 active / 1 inactive / 65 total products, and 89 active / 1 inactive / 90 total prices. Restore any fixture records changed during testing.
- For new data, confirm a unique product code is available; use a code of `T` plus five digits and a description beginning with `TEST`. Soft-deleted records remain in the database and their codes cannot be reused.
- Admin and Superadmin accounts can see Inactive/All tabs and stamps. Other roles see active products and prices only.

## TC-01: Create a Product and Add Its Initial Price
- **Preconditions:** Signed in with `products.add` and `products.priceAdd`; a unique test product code is available.
- **Steps:**
  1. Open **Products**, select **Add Product**, and enter the unused code, a `TEST` description within 30 characters, and unit `ea`.
  2. Submit the product form.
  3. Open the new product's Price history, select **Add Price**, use the default effective date (today in Philippine time), and enter `25.50`.
  4. Submit the price form and return to the product page.
- **Expected Result:** The product is created with the entered details. Before adding a price, its current price is shown as a dash. After adding the initial price, its history contains a price of `25.50` from the chosen date, and that amount is shown as the current price.

## TC-02: Reject Missing or Invalid Product Details
- **Preconditions:** Signed in with `products.add`; no product should be saved during this test.
- **Steps:**
  1. In **Add Product**, leave each required field blank in turn (product code, description, and unit), filling the others with valid data, and attempt to submit.
  2. Using an authenticated session, submit separate `POST /api/products` requests with an invalid code (`A-1`), a 31-character description, or unsupported unit `box`.
- **Expected Result:** The browser blocks blank required fields. Each invalid API request responds with HTTP 400 and a field-specific error. No invalid product appears in the list.

## TC-03: Reject Missing or Invalid Price Data
- **Preconditions:** Signed in with `products.priceAdd`; an active test product exists. Use an authenticated API client/session for values the form's input controls prevent entering.
- **Steps:**
  1. In **Add Price**, leave the effective date blank and then the unit price blank in separate attempts. On the full Price history page, also leave the product unselected and attempt to submit.
  2. Submit separate `POST /api/prices` requests omitting the effective date, unit price, or product code.
  3. Submit separate requests with invalid dates (`2026-02-30`, `1899-12-31`, or `2101-01-01`) and invalid prices (`abc`, `0`, `-1`, `1.234`, or `100000000.00`), changing one value per request.
- **Expected Result:** The UI blocks missing required values, and invalid API requests respond with HTTP 400 and an error for the relevant field. No invalid price row is created and the product's current price remains unchanged.

## TC-04: Prevent Duplicate Effective Dates
- **Preconditions:** Signed in with `products.priceAdd`; a product has an active price on a known effective date.
- **Steps:**
  1. Try to add another price for the same product using the exact same effective date, with a different amount.
  2. Repeat against a date held by a deleted price, if one is available in the test data.
- **Expected Result:** The request is rejected with HTTP 409 and explains that a price already uses the date (or that a deleted price holds it). The existing row and current price are unchanged; the user is directed to edit the existing price instead of creating a duplicate.

## TC-05: Add a Later Price and Verify the Scheduled Change
- **Preconditions:** Signed in with `products.priceAdd`; use the product and initial price from TC-01, which has no sales. The new effective date must be later than the current Philippine date and the initial price date.
- **Steps:**
  1. From the product's Price history, add a second price effective on a future date (for example, tomorrow) with amount `30.00`.
  2. View the product page and its price history.
- **Expected Result:** A second dated price row is created and has an ADD stamp for Admin/Superadmin. The original price row remains. Until the new effective date, the original amount remains the current price and the product page identifies `30.00` as the scheduled next price. On and after the effective date, `30.00` becomes the current price.

## TC-06: Edit an Unused Price and Verify the Audit Entry
- **Preconditions:** Signed in with `products.priceEdit`; an active price exists that has no sale lines using it (the future price created in TC-05 is suitable).
- **Steps:**
  1. Select **Edit** for the unused price, change its amount (for example, from `30.00` to `31.25`), and save without changing its effective date.
  2. Reload the price history and inspect the row and stamp as Admin/Superadmin.
- **Expected Result:** The existing price row is updated in place; it is not duplicated. The changed amount is reflected in the product's current or scheduled price as appropriate. The row's stamp starts with EDIT and the database audit log records the edit.

## TC-07: Keep Prices Used by Sales Locked
- **Preconditions:** Signed in with `products.priceEdit`; the price history has a row marked **Used by N sale line(s)** with N greater than zero.
- **Steps:**
  1. Try to edit that price from the history list.
  2. If checking server-side enforcement, submit an authenticated `PATCH /api/prices/<product-code>/<effective-date>` request with a changed amount.
- **Expected Result:** The UI marks the row Locked and offers no edit action. The API responds with HTTP 409 and explains that sales use the price. The price and existing sale amounts remain unchanged.

## TC-08: View and Filter Price History
- **Preconditions:** Signed in with access to the Product module; fixtures are at their documented starting state. Use Admin/Superadmin for deleted-price tabs and stamps.
- **Steps:**
  1. Open Price history and search for `DM0001`; then open the product-specific history from the product page.
  2. Inspect the dates, amounts, and Applies labels for `DM0001`. Also search for `widget` and a term with no matches such as `zzzz`.
  3. In the product-specific history, inspect `DM0007` on the Active and Inactive tabs.
  4. As a non-admin role, try requesting the inactive status.
- **Expected Result:** Search matches product code or description and is case-insensitive; no-match search shows an empty-results message. With the documented fixtures and before `2027-01-01`, DM0001 has `12.50` from `2026-01-01` marked Earlier, `13.75` from `2026-06-01` marked Today/current, and `14.50` from `2027-01-01` marked Scheduled. On or after `2027-01-01`, `14.50` is current. For DM0007, Admin/Superadmin sees active prices `10.00`, `11.00`, and `12.00` on the Active tab and the deleted `99.00` row on Inactive; other roles cannot see deleted rows.

## TC-09: Archive a Product Without Losing Its Price History
- **Preconditions:** Signed in with `products.delete` and `products.priceDelete`; use the test product and its price from TC-01. It has no sales.
- **Steps:**
  1. Attempt to delete the product while its price is active.
  2. Confirm the price's deletion through its Price history, then confirm the product's deletion.
  3. As Admin/Superadmin, locate the product on Inactive and open its product-specific Price history on the Inactive tab.
  4. After verification, if cleaning up the test data, restore the product first, then restore its price.
- **Expected Result:** The first product deletion is refused with a clear message that active prices or sale lines remain. After its price is soft-deleted, product deletion succeeds and both records remain stored with DELETE stamps. Admin/Superadmin can still find the archived price row and its details in price history; the record has not been hard-deleted. Restoring follows the required product-then-price order.

## TC-10: Protect a Product with Existing Sales and Price History
- **Preconditions:** Signed in with `products.delete`; fixture data is at its documented starting state. Product NB0005 has 26 active sale lines and 1 active price.
- **Steps:**
  1. Attempt to delete NB0005 and confirm the action.
  2. Check that the product and its price-history rows are still present.
- **Expected Result:** Deletion is refused with a clear reason that 26 active sale lines and 1 active price still exist. The product remains active and its price history is unchanged.
