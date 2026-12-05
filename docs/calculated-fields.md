# Calculated fields

The dashboard runs on eleven custom fields in the Data Studio (formerly Looker Studio) data source `Tush_Textiles_Clean_Sales_Data`. This file lists each one with its formula as it exists in the data source and what it does.

## Source fields

The cleaned sales data supplies 15 fields: Order ID, Transaction Date, Item, Category, Quantity Sold, Unit Price (NGN), Total Amount (NGN), Order Status, Payment Status, Payment Method, Sales Channel, Salesperson, Customer Name, Customer Type and Recorded Stock Level. Record Count is a default metric. All amounts are in naira.

## Revenue

**Gross Revenue.** Value of every order, whatever its status.

    SUM(Total Amount (NGN))

**Completed Revenue.** Order value for orders with status Completed. This is order value, not cash collected, because completed orders with payment still pending are included.

    CASE WHEN Order Status = "Completed" THEN Total Amount (NGN) ELSE 0 END

**Revenue at Risk.** Order value in two cases: cancelled orders still marked as paid, which raise a refund question, and completed orders with payment still pending, which are a collections problem.

    CASE WHEN (Order Status = "Cancelled" AND Payment Status = "Paid") OR (Order Status = "Completed" AND Payment Status = "Pending") THEN Total Amount (NGN) ELSE 0 END

Completed Revenue and Revenue at Risk overlap on completed orders with pending payment, so the two should not be added together.

## Orders

**Total Orders.** Number of orders.

    COUNT(Order ID)

**Units Sold.** Total quantity sold.

    SUM(Quantity Sold)

**AOV (Completed).** Average value of a completed order.

    SUM(Completed Revenue) / COUNT(CASE WHEN Order Status = "Completed" THEN Order ID END)

**Cancellation Rate.** Share of orders cancelled, by count.

    COUNT(CASE WHEN Order Status = "Cancelled" THEN Order ID END) / COUNT(Order ID)

## Customers

**Named Customer Order Count.** Returns the customer name for named customers and nothing otherwise, so counting this field gives the number of orders from named customers.

    CASE WHEN Customer Type = "Named" THEN Customer Name END

**Unique Customers (Named).** Number of distinct named customers.

    COUNT_DISTINCT(CASE WHEN Customer Type = "Named" AND Customer Name != "Unknown Customer" THEN Customer Name END)

**% Unidentified Customers.** Share of orders with no identifiable customer, by count.

    COUNT(CASE WHEN Customer Type = "Unidentified" OR Customer Name = "Unknown Customer" THEN Order ID END) / COUNT(Order ID)

Unique Customers (Named) and % Unidentified Customers both treat the placeholder name Unknown Customer as unidentified, even when Customer Type says Named.

## Inventory

**Zero-Stock Flags.** Number of orders recorded against a stock level of zero. Recorded Stock Level is a spot-check and not a running inventory ledger, so this is a flag and not an inventory count.

    COUNT(CASE WHEN Recorded Stock Level = 0 THEN Order ID END)

## Known limits

- Status and payment values are matched as exact text. A new or misspelled value falls through to 0 in the revenue fields with no warning.
- Completed Revenue is order value, not collected cash.
- Named Customer Order Count checks Customer Type only. It does not apply the Unknown Customer check used by the other two customer fields, so the three could disagree for an order labeled Named with the placeholder name.
- Cancellation Rate and % Unidentified Customers count orders, not value.
