# SQL practice: Sysco-Dashboard

Status: **not written yet.** This folder holds the SQL side of the project: one query per question below, run against the same schema the Power BI report uses.

## Checklist

- [ ] **Q1.** For each category, rank products by total sales and return the top 3 per category (`ROW_NUMBER` over `fact_sales` and `dim_product`).
- [ ] **Q2.** Monthly sales with the change against the previous month (`LAG`) and a running year-to-date total (`SUM ... OVER`) using `dim_order.order_date` and `dim_date`.
- [ ] **Q3.** Fulfilment by carrier: on-time rate, average ship days (`CC Ship Days`) and freight as a share of sales for each `ship_via`.
- [ ] **Q4.** Data-quality check: `fact_sales` rows whose `product_key` or `order_key` has no match in the dimensions, and orders in `dim_order` with no sales lines.
- [ ] **Q5.** Customer concentration: each customer's share of total sales, with a running cumulative share to show how few accounts make up most of the revenue.

## Where the schema lives

The tables are the workbooks in [`../Data/`](../Data), one table per file. Load them as-is into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) so the questions can be answered without reshaping anything.

| Table | Columns |
| :--- | :--- |
| `dim_category` | `category_key`, `category_name`, `description`, `picture` |
| `dim_customer` | `customer_key`, `company_name`, `customer_name`, `title`, `address`, `city`, `region`, `postal_code`, `country`, `phone`, `fax` |
| `dim_date` | `Date`, `Year`, `Quarter`, `Month`, `Day`, `Month Name`, `Day Name` |
| `dim_employee` | `employee_key`, `title`, `title_of_courtesy`, `birth_date`, `hire_date`, `address`, `city`, `region`, `postal_code`, `country`, `home_phone`, `extension`, `photo`, `notes`, `reports_to`, `photo_path`, `full_name` |
| `dim_order` | `order_key`, `customer_key`, `employee_key`, `order_date`, `required_date`, `ship_via`, `freight`, `ship_name`, `ship_address`, `ship_city`, `ship_region`, `ship_postal_code`, `ship_country`, `CC Ship Days`, `CC Ship Via`, `CC Required Date`, `ship_date` |
| `dim_product` | `product_key`, `product_name`, `supplier_key`, `category_key`, `quantity_per_unit`, `unit_price`, `units_in_stock`, `units_on_order`, `reorder_level`, `discontinued`, `Need Reorder`, `CC Discontinued` |
| `dim_supplier` | `supplier_key`, `company_name`, `supplier_name`, `title`, `address`, `city`, `region`, `postal_code`, `country`, `phone`, `fax`, `home_page` |
| `fact_sales` | `order_key`, `product_key`, `unit_price`, `quantity`, `discount`, `CC Total Sales` |

## Conventions for the queries

- One query per question, numbered to match this checklist.
- Each query starts with a comment naming the question and what the result should show.
- Join the fact tables to the dimensions on their `*_key` columns; do not hard-code dimension values.
- Include at least one query that checks data quality (a fact row with no matching dimension row), not only reporting queries.
