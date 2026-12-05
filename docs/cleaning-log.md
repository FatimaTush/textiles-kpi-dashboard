# Data cleaning log

Source file: Tush_Textiles_Raw_Sales_Inventory_History.xlsx, 330 transaction rows, February 1 to July 31, 2026. This is the cleaning log from the working Google Sheet, with one addendum at the end. It contains no customer names.

## Decisions

**Customer Type column added.** A new column was added instead of altering Customer Name. Rows where Customer Name was "WhatsApp Customer" (19), "Walk-in Customer" (23) or blank (5) are labeled Unidentified: 47 of 330 rows, 14.2%. All other rows are labeled Named. Original Customer Name values were not changed, guessed or merged. Customer-based KPIs such as Unique Customers should filter to Customer Type = Named, with the unidentified share reported as its own line and not folded into either metric.

**Payment Status, 8 blank rows.** Left blank in the source with no recorded value. Labeled "Unrecorded" instead of assumed Paid or Pending, so they remain visible in their own slice in the Payment Status Breakdown KPI.

**Payment Method, 37 blank rows.** Same treatment: labeled "Unrecorded".

**Sales Channel, 5 blank rows.** Same treatment: labeled "Unrecorded".

**Category normalization.** Crepe Fabric, Tulle and Organza were previously grouped under a single catch-all "Fabric" category, while every other item had its own single-product-type category (Senator, Aso-Oke, Cotton, Ankara, Chiffon, Lace). Each was reassigned to its own category: Crepe Fabric to Crepe, Tulle to Tulle, Organza to Organza. No other category groupings were changed.

**Unit Price and Total Amount.** Recorded prices were kept exactly as entered, even though Tush Textiles has a standard price per category. Every item in the dataset shows a 5-tier price spread from its expected standard price. This is a real finding, not cleaned or normalized away. It is documented in the written narrative as a pricing-consistency gap and was not corrected in the data. Total Amount is a live formula (Quantity x Unit Price), so it recalculates if any source value is corrected later.

**Recorded Stock Level.** Left exactly as is, including 53 blank entries. This field is a spot-check, not a running inventory ledger: it does not decrement consistently against Quantity Sold. It is used only for the Zero-Stock Flags KPI (last recorded check), explicitly caveated, and not for inventory turnover or stockout-duration metrics.

**Order ID.** No duplicates found, 330 unique IDs. No changes made.

**Rows removed or merged.** None. All 330 source rows are present in the clean sheet. Nothing was deleted or combined.

## Addendum: Unknown Customer rows

18 rows have the Customer Name "Unknown Customer" and are labeled Named in the Customer Type column, because that name was not one of the three placeholders handled above. In the current sheet these rows are still labeled Named. The Unique Customers (Named) and % Unidentified Customers formulas handle the name directly. With those rows counted as unidentified, 65 of 330 orders (19.7%) have no identifiable customer, against 14.2% from the Customer Type column alone. Named Customer Order Count does not apply this exclusion. See `calculated-fields.md`.
