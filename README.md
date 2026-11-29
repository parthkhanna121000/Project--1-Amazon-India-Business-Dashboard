# Amazon India Sales Dashboard

**Tool used:** Microsoft Excel

## 1. Project overview
This project analyzes 10,000 Amazon India order records to help sales and operations teams monitor revenue, profitability, order outcomes, product/category performance, payment methods, fulfilment channels and state-level sales. The workbook includes an interactive dashboard with dropdown filters that update KPI calculations and supporting summary tables/charts.

## 2. Dataset
- **Rows:** 10,000 orders
- **Columns:** 13 fields
- **Date range:** 01 Jan 2024 to 30 Aug 2026
- **Coverage:** Order ID/date, category, product, quantity, unit price, discount, total sales, profit, payment method, fulfilment, order status and shipping state.
- The unedited source copy is stored at `data/Amazon_Sales_Data_India.xlsx`. The source workbook's `Raw Data` sheet is retained in the dashboard workbook for formula references.

## 3. Data preparation
- Checked the source for blank cells: **0 missing values** were found.
- Checked `Order_ID` for duplicates: **0 duplicate IDs** were found.
- Confirmed `Order_Date` is stored as a date and numeric measures are numeric.
- Preserved the original 13 source fields and date values. No rows were removed or overwritten.
- Monthly grouping is derived in the dashboard summary using month-start dates; it does not alter the source dataset.
- Cancelled and returned orders remain in the overall order count and recorded sales totals so the dashboard reflects the supplied data. The source records show zero profit for these two statuses in aggregate. Return and cancellation rates are calculated as their respective order counts divided by all filtered orders. Interpret recorded sales for cancelled/returned orders with caution because the dataset does not provide a separate realized/net-revenue field or refund amount.

## 4. KPI definitions
- **Total Sales** = `SUM(Total_Sales_INR)` for orders matching the selected filters. Includes all recorded statuses, including Cancelled and Returned.
- **Total Profit** = `SUM(Profit_INR)` for the same filtered records.
- **Total Orders** = count of nonblank `Order_ID` values for the same filters.
- **Units Sold** = `SUM(Quantity)` for the same filters.
- **Average Order Value** = Total Sales / Total Orders.
- **Profit Margin %** = Total Profit / Total Sales.
- **Return Rate %** = Returned order count / total orders matching the Category, Ship state, Payment method and Fulfilment filters. The Order status dropdown is excluded from this rate so selecting a status does not force the rate to 0% or 100%.
- **Cancellation Rate %** = Cancelled order count / the same filtered order population. The Order status dropdown is excluded from this rate for the same reason.

## 5. Dashboard preview
![Dashboard preview](screenshots/dashboard.png)

The working Excel dashboard is in `dashboard/Amazon_India_Dashboard.xlsx`. Select values in the blue dropdown cells for Category, Order status, Ship state, Payment method and Fulfilment; the KPI cards and summary tables recalculate. The original four analysis sheets are retained alongside the new dashboard sheet.

## 6. Key findings
1. Recorded total sales are **₹15.58 Cr** across **10,000 orders**, with **₹3.32 Cr** profit and a **21.29%** profit margin.
2. **Electronics & Mobiles** contributes **₹12.36 Cr**, or **79.3%** of recorded sales, making it the dominant category.
3. **Laptop Backpack** is the highest-sales product at **₹2.65 Cr**.
4. There are **485 returned orders (4.85%)** and **500 cancelled orders (5.00%)**. Delivered orders account for **8,147 (81.5%)**.
5. **UPI** is the leading payment method at **₹7.85 Cr**; **Amazon (FBA)** is the largest fulfilment channel at **₹10.75 Cr**. **Maharashtra** leads state sales at **₹2.96 Cr**. The highest recorded sales month is **Jul 2026**.

## 7. Recommendations
1. Prioritize assortment, inventory availability and campaign planning for **Electronics & Mobiles**, while monitoring its concentration in the sales mix (79.3%).
2. Investigate return and cancellation reasons by product, category, state and fulfilment channel; use the dashboard filters to identify where the 4.85% return rate and 5.00% cancellation rate are concentrated.
3. Review the customer and operational experience for **UPI** and **Amazon (FBA)**, and compare conversion/fulfilment outcomes by state before reallocating resources. Sales volume alone does not establish that one method or channel is more efficient.

## 8. How to use the dashboard
- Open `dashboard/Amazon_India_Dashboard.xlsx` in Microsoft Excel.
- Go to the first sheet, **Dashboard**.
- Use the dropdowns for Category, Order status, Ship state, Payment method and Fulfilment. Choose **All** to remove a filter. Return and cancellation rates respond to Category, Ship state, Payment method and Fulfilment; they intentionally ignore the Order status dropdown.
- KPI cards, monthly sales/profit trend, category sales/profit, order-status counts, payment, fulfilment, state and top-product summaries are formula-linked to the `Raw Data` sheet. Excel may take a moment to recalculate after changing filters.
- The four original analysis sheets are included for reference.

## 9. Limitations
- The dataset is an order-level sample covering Jan 2024–Aug 2026; it should not be assumed to represent all Amazon India activity.
- No customer identifiers, refund amounts, shipping costs, tax breakdown, inventory levels or reason codes are provided.
- Recorded `Total_Sales_INR` is used as supplied. Because cancelled and returned rows also contain sales values, this metric is not a verified net-revenue or cash-collected measure.
- The dataset ends in August 2026, so 2026 is a partial year and should not be compared with full years without adjusting for the shorter period.
- Dropdown filters are implemented with Excel data validation and formula-based summaries; they are not native PivotTable slicers.
