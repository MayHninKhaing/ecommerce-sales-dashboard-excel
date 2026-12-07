# E-commerce Analysis Dashboard

An Excel project that answers business questions about an e-commerce store, with an interactive dashboard you can filter by year, quarter and category.

![E-commerce Dashboard](https://github.com/MayHninKhaing/ecommerce-sales-dashboard-excel/blob/9e54f1007021bbe44632dcc8cb5df782c35580d3/Dashboard.png)

## What this project does

I took a raw e-commerce dataset (customers, products, orders and reviews), cleaned it, and answered 9 business questions with pivot tables and charts. I then built one dashboard that shows everything on one page.

## Business questions

1. What is the trend of average order value?
2. What is the proportion of the age group and gender of the customers?
3. How is the customer growth trend over time?
4. Which countries contribute the most to the business over time?
5. Who are the top 10 customers over time?
6. What are the successful, pending and unsuccessful order rates over time?
7. What is the year-over-year revenue growth for each quarter?
8. What is the revenue contribution percentage of each product category over time?
9. How are the customers' ratings for each product category?

## Dashboard

The dashboard has:

- 6 headline numbers: revenue, orders, average order value, customers, delivered and shipped rate, average rating
- 9 charts that match the questions above
- 3 slicers: Year, Quarter and Category. Click one and every number and chart changes.

Open the file and go to the **Dashboard** sheet.

## Data

- 30,000 rows in one table. Each row is a signup, an order or a review.
- 4,327 customers, 15 products, 6 categories, 10 countries
- Orders run from 2022 to 2025. Customer signups start in 2020.

Revenue counts delivered and shipped orders only. Orders and average order value count all orders.

## Files

| File | What it is |
| `E-commerce_Analysis_Dashboard.xlsx` | 

## Sheets in the workbook

- **Modified Dataset**: the cleaned data table
- **Customers, Products, Orders, Review**: the data split by topic
- **Q-1 to Q-10**: one sheet per business question, with pivot tables and charts
- **Dashboard**: the final one-page view with slicers
- **Calc**: the tables behind the dashboard charts. Please do not delete it.

## How the dashboard works

The slicers filter the Modified Dataset table. The Calc sheet reads which rows are visible and recalculates the numbers. The charts read from the Calc sheet. This is why one set of slicers can change all charts.

## Tools

Excel: pivot tables, Power Pivot data model, slicers, formulas (SUMIFS, COUNTIFS, SUBTOTAL, INDEX/MATCH)

## Notes

- Customers are counted once, on their first signup record.
- Please do not use **Refresh All**. It can break the older pivot tables.
- Q-8 has no chart yet.

## Author

May Hnin Khaing
HDip Data Analytics, Dublin Business School
