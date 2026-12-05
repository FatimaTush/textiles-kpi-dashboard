# Tush Textiles KPI Dashboard

A two-page Data Studio (formerly Looker Studio) dashboard built from six months of raw sales and inventory data from Tush Textiles, a fabric retail business. The source was an imperfect export with blank fields and inconsistent labels, so most of the work was cleaning decisions and metric definitions, not charting. This repository documents those decisions, the eleven calculated fields and what the numbers show.

This is real business data, not a demo dataset. Customer names are removed from everything published here.

## The problem

The raw export mixed completed, cancelled and pending orders, left payment fields blank on some rows, and listed some customers by name and others only as "Walk-in Customer" or "WhatsApp Customer". A single revenue total from it would count cancelled orders as sales and say nothing about money not yet collected.

## What was built

Revenue is split three ways instead of one: gross, completed and at risk. Customers are split into named and unidentified, and the unidentified share is reported on its own line.

- **Revenue & Orders:** ten KPI tiles, completed revenue by month, by category and by sales channel, and the payment status split.
- **Customers & Inventory:** units sold by item, orders per named customer, and items by last recorded stock level.

## What the data shows

February to July 2026, 330 orders, amounts in naira.

| Order status | Orders | Order value |
| --- | --- | --- |
| Completed | 224 | 11,770,750 |
| Pending | 48 | 2,287,000 |
| Cancelled | 58 | 1,559,000 |
| Gross | 330 | 15,616,750 |

- **Revenue at risk is 2,938,000 across 73 orders.** 29 cancelled orders are still marked as paid (683,000), and 44 completed orders have payment still pending (2,255,000). The second group sits inside Completed Revenue, so that figure is order value and not cash collected.
- **Completed revenue dipped in March** to 1,273,250, then rose every month after, from 1,786,250 in April to 2,324,750 in July. February was 2,239,500.
- **Lace is 34% of completed revenue** (3,989,750). The next three categories, Chiffon, Senator and Ankara, each hold 13% to 15%.
- **No sales channel dominates.** Phone leads at 2,649,250 and Instagram is lowest at 2,029,500 among recorded channels. 219,000 of completed revenue has no recorded channel.
- **Twelve named customers placed 265 of 330 orders (80.3%).** The other 65 orders (19.7%) have no identifiable customer.
- **The average completed order is 52,548.** 58 of 330 orders were cancelled, a rate of 17.58%.
- **82 orders were recorded against a stock level of zero.** Stock levels are a spot-check, so this is a flag and not an inventory count.

## Screenshots

![Revenue and Orders page](assets/01-dashboard-revenue-and-orders%20%281%29.png)

Revenue & Orders. Ten KPI tiles above completed revenue by month, by category and by sales channel, with the payment status split.

![Customers and Inventory page](assets/02-dashboard-customers-and-inventory.png)

Customers & Inventory. Units sold by item, orders per named customer and items by last recorded stock level. Customer names are covered.

## Cleaning decisions

The full log is in `docs/cleaning-log.md`. The decisions that shape the numbers:

- **Unidentified customers are labeled, not guessed.** A new Customer Type column marks 47 orders as Unidentified (WhatsApp Customer, Walk-in Customer or blank). The original Customer Name values are unchanged.
- **Blank payment fields are labeled Unrecorded.** 8 payment statuses, 37 payment methods and 5 sales channels stay visible as their own slice and are not assumed to be Paid, Pending or any channel.
- **Three products were moved out of a catch-all category.** Crepe Fabric, Tulle and Organza were grouped under "Fabric" and now have their own categories.
- **Prices were kept as entered.** Every item shows a five-tier spread from its standard price. That is a pricing-consistency finding, reported and not corrected. Total Amount is a live formula, Quantity x Unit Price.
- **Stock levels were left as they are,** including 53 blanks.
- **Nothing was removed or merged.** All 330 source rows are present.

18 orders carry the customer name "Unknown Customer" but were labeled Named. Counted as named, they would have added a customer who does not exist and understated the unidentified share. The Unique Customers (Named) and % Unidentified Customers formulas treat them as unidentified, which moves the unidentified share from 14.2% (47 of 330) to 19.7% (65 of 330).

## Checks before publishing

The dashboard was reconciled against the source export before this repository was written. Five Order IDs in the working sheet were wrong: one was blank and four had shifted up by one row. COUNT(Order ID) skips blanks, so Total Orders, Cancellation Rate, % Unidentified Customers and Zero-Stock Flags were each one order short. The IDs were restored from the original export. Revenue figures were not affected. The tiles now read 330 orders, 17.58%, 19.70% and 82.

## What this does not show

- No cost or margin data, so there is no profit view.
- Completed Revenue is order value, not cash collected.
- One business over six months, with no year-on-year comparison.
- Stock levels are not an inventory ledger and cannot support turnover or stockout analysis.
- The live report and the source data are not published, because they contain customer names.

## Known limits

- Status and payment values are matched as exact text. A new or misspelled value falls through to 0 in the revenue fields without a warning.
- Named Customer Order Count does not apply the Unknown Customer exclusion used by the other customer fields, so the three could disagree.
- Cancellation Rate and % Unidentified Customers count orders, not value.

Formulas and the field-by-field notes are in `docs/calculated-fields.md`.

## What a next version would add

- Cost data, to move from revenue to margin.
- A cash-collected measure, separate from order value.
- The Unknown Customer exclusion in every customer formula.

## Repository contents

- `docs/calculated-fields.md`: the eleven calculated fields with formulas and notes
- `docs/cleaning-log.md`: the cleaning decisions in full
- `assets/`: dashboard screenshots with customer names covered

## Tools

Google Sheets, Data Studio (formerly Looker Studio)
