# Task 3: SQL for Data Analysis

## Internship
**Program:** Data Analyst Internship  
**Task:** Task 3 – SQL for Data Analysis  
**Dataset:** Small sample e-commerce database  
**Tool:** SQLite (free)

## Objective
Use SQL queries to extract, organize, and analyze data from a relational database.

## Project contents
- `task3_ecommerce_analysis.sql` – complete SQL script. It creates the tables, inserts sample data, and runs the analysis queries.
- `data/` – CSV copies of the sample tables.
- `outputs/` – result files from selected analysis queries.
- `screenshots/` – screenshots/images showing selected query outputs.

## Database tables
1. **customers** – customer details and city.
2. **products** – product names, categories, and prices.
3. **orders** – order date, customer, and order status.
4. **order_items** – products and quantities included in each order.

## SQL concepts demonstrated
- `SELECT`, `WHERE`, and `ORDER BY`
- `GROUP BY` and `HAVING`
- Aggregate functions: `SUM`, `AVG`, and `COUNT`
- `INNER JOIN`, `LEFT JOIN`, and `RIGHT JOIN`
- Subqueries
- Creating and using a view
- Creating indexes
- Handling missing values with `COALESCE`

## How to run the project (beginner steps)
1. Download and install **DB Browser for SQLite** (free): https://sqlitebrowser.org/
2. Open DB Browser for SQLite.
3. Select **Open Database** and create a new database, for example `ecommerce.db`.
4. Open the **Execute SQL** tab.
5. Open `task3_ecommerce_analysis.sql`, copy its contents, and paste them into the SQL editor.
6. Click **Execute all** (or run the script).
7. Select and run individual `SELECT` queries to view their results. The script contains multiple queries, so run them one at a time if you want to capture separate screenshots.
8. Save your database if prompted.

**Note about RIGHT JOIN:** The script uses `RIGHT JOIN`, supported by SQLite 3.39.0 and later. If your SQLite version is older, use the equivalent `LEFT JOIN` query in section 9.

## Key findings from the sample data
- The sample database contains 7 customers, 6 products, 7 orders, and 12 order-item records.
- Cancelled orders are excluded from revenue calculations.
- The highest-value products and customers can be identified using sorting and aggregate queries.
- The customer summary view provides each customer's order count and revenue in one reusable result.

## Learning outcome
This project demonstrates how SQL can be used to retrieve data, combine related tables, calculate sales measures, summarize customer activity, and make queries more efficient with indexes.

## Dataset note
This is a small, fictional practice dataset created for learning and demonstration. It is not real company or customer data.

## Author
**Name:** Add your name here  
**Internship:** Data Analyst Internship
