 Overview:
This project analyzes online sales data using SQL. It covers revenue, order volume, product performance, yearly comparisons, and monthly sales trends.
Dataset:
Table: online_sales_orders
order_id – Unique order ID
order_date – Date of order
product_id – Product identifier
amount – Order value (revenue)
Tools:
PostgreSQL / MySQL / SQLite
Tasks
Total Revenue → SUM(amount)
Total Orders → COUNT(DISTINCT order_id)
Revenue by Product → GROUP BY product_id
Orders by Year → EXTRACT(YEAR FROM order_date)
Revenue in Date Range → WHERE order_date BETWEEN …
Monthly Sales Trend → Group by YEAR, MONTH with SUM + COUNT
 Outcome:
Learn grouping, filtering, and aggregations in SQL.
Generate insights on revenue trends and order volumes over time.
