# 🍽️ SYSCO Sales & Operations Analytics Dashboard

<p align="center">
  <b>Executive Sales Intelligence, Wholesale Foodservice Distribution, Order Fulfillment & Supply Chain Analytics in Power BI</b>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI" />
  <img src="https://img.shields.io/badge/DAX-Time_Intelligence_&_YoY-blue?style=for-the-badge" alt="DAX" />
  <img src="https://img.shields.io/badge/Data_Modeling-Star_Schema-success?style=for-the-badge" alt="Star Schema" />
  <img src="https://img.shields.io/badge/Supply_Chain-95.54%25_On--Time-orange?style=for-the-badge" alt="Fulfillment" />
  <img src="https://img.shields.io/badge/YoY_Growth-+158.71%25_Benchmark-brightgreen?style=for-the-badge" alt="YoY Growth" />
</p>

---

## What this answers

- Which categories and SKUs drive sales across 51,302 units shipped and $1,265,339.00 in gross revenue.
- How reliably orders ship: a 95.54% on-time rate, transit days by carrier and $64,942.69 in freight spend.
- Where order value concentrates across corporate customers, employees and suppliers, and which products need reordering.

## Data

> **Data:** the dataset in this repository is a training dataset, not real SYSCO data. The figures in this README and in the report are illustrative and do not represent actual SYSCO financial or operational performance. This project is not affiliated with, endorsed by, or sponsored by SYSCO.

### 🏗️ Data Architecture & Star Schema

The enterprise semantic model is engineered as an optimized **Star Schema**:

- **Fact Table:**
  - `fact_sales` — Grain: individual order line items. Contains `Order Key`, `Product Key`, `Unit Price`, `Quantity`, `Discount`, and calculated monetary column `CC Total Sales`.
- **Dimension Tables:**
  - `dim_order` — Order master table containing `Order Key`, `Customer Key`, `Employee Key`, `Order Date`, `Required Date`, `Ship Date`, `Freight`, `Ship Via`, and calculated `CC Ship Days`.
  - `dim_product` — SKU catalog containing `Product Key`, `Product Name`, `Category Key`, `Supplier Key`, `Unit Price`, `Units In Stock`, and reorder thresholds.
  - `dim_category` — Category hierarchy storing `Category Key`, `Category Name`, and descriptions.
  - `dim_customer` — Commercial accounts with `Customer Key`, `Company Name`, address, city, region, postal code, and country.
  - `dim_employee` — Regional commercial sales representatives with `Employee Key`, `Full Name`, title, and territory.
  - `dim_supplier` — Global vendor network with `Supplier Key`, `Company Name`, contact, and country of origin.
  - `dim_date` — Calendar dimension supporting continuous time intelligence (`Year`, `Quarter`, `Month`, `Day`).
  - `DAX` — Dedicated calculation group table holding all centralized DAX measures.

#### 📐 Star Schema Architecture Diagram
```
                      +-------------------+
                      |     dim_date      |
                      +-------------------+
                               | 1
                               | 
                               | *
+------------------+ 1       * +-------------------+ *       1 +------------------+
|   dim_customer   |-----------|    fact_sales     |-----------|   dim_product    |
+------------------+           +-------------------+           +------------------+
                               | *               | *                    | *
                               |                 |                      | 1
                               | 1               | 1           +------------------+
                      +-------------------+      |             |   dim_category   |
                      |     dim_order     |      |             +------------------+
                      +-------------------+      |                      | *
                               | *               |                      | 1
                               | 1               |             +------------------+
                      +-------------------+      +-------------|   dim_supplier   |
                      |   dim_employee    |                    +------------------+
                      +-------------------+
```

## Getting Started

1. Open `Sysco.pbix` in Power BI Desktop. The report was built with a recent Power BI Desktop version.
2. The source workbooks are the `.xlsx` files in `Data/`. If Power BI asks for the source location, point it at that folder and refresh the model.
3. `Dashboard Previews/` holds a screenshot of every report page, so the report can be followed without opening the file.

What is in the repository: the `.pbix` report, the `Data/` workbooks (one table per file), the `Dashboard Previews/` screenshots, the `Assets/` images used in the report, and `sql/` with the SQL practice questions.

### 🛠️ Tools & Technologies

- 📊 **Power BI Desktop:** Executive KPI cards, gauge benchmarks, geographic maps, and cross-report drill-throughs.
- 📐 **DAX (Data Analysis Expressions):** Time Intelligence (`SAMEPERIODLASTYEAR`, `TOTALYTD`), distinct counts, and ratio metrics.
- 🗄️ **Power BI Project (PBIP) & TMDL:** Modern source-control versioning for Tabular Model Definitions.
- ⚡ **Power Query (M):** Multi-source Excel ETL pipelines, key harmonization, and shipping date derivations.
- 🏗️ **Dimensional Data Modeling:** 1-to-many single-direction star schema architecture.

## Dashboard Preview

### 🖼️ Dashboard Visual Tour & Storytelling

#### 1. Landing & Navigation Hub
Executive portal enabling rapid navigation across operational domains with integrated status highlights.
<p align="center">
  <img src="./Dashboard%20Previews/Landing%20Page.png" alt="SYSCO Sales & Operations — Landing Hub" width="95%">
</p>

#### 2. Sales & Orders Performance Page
Executive dashboard featuring the **YoY % card (+158.71%)**, **Sales Performance Gauge ($1.27M actual vs. $489.10K target)**, carrier distributions, order map locations, and monthly timelines.
<p align="center">
  <img src="./Dashboard%20Previews/1-%20Sales%20%26%20Orders%20Page.png" alt="SYSCO Sales & Operations — Sales & Orders Overview" width="95%">
  <img src="./Dashboard%20Previews/2-%20Sales%20%26%20Orders%20Page.png" alt="SYSCO Sales & Operations — Sales & Orders Details" width="95%">
</p>

#### 3. Categories & Products Deep Dive
Catalog analytics highlighting category market share, SKU sales rankings, stock status (69 active / 8 discontinued), and reorder alerts.
<p align="center">
  <img src="https://raw.githubusercontent.com/Kerelos-Nakhla/Sysco-Dashboard/7076c7ea64287e7d25e3530fdba8f91961c4aeab/Dashboard%20Previews/Categories%20%26%20Products%20Page.png" alt="SYSCO Sales & Operations — Categories & Products" width="95%">
</p>

#### 4. Customers, Employees & Supplier Ecosystem
Stakeholder management view assessing top enterprise accounts, sales rep quota attainment, and international supplier lead reliability.
<p align="center">
  <img src="https://raw.githubusercontent.com/Kerelos-Nakhla/Sysco-Dashboard/7076c7ea64287e7d25e3530fdba8f91961c4aeab/Dashboard%20Previews/Customers%20%26%20Employees%20%26%20Suppliers.png" alt="SYSCO Sales & Operations — Customers, Employees & Suppliers" width="95%">
</p>

#### 5. Enterprise Star Schema Data Model
<p align="center">
  <img src="https://raw.githubusercontent.com/Kerelos-Nakhla/Sysco-Dashboard/7076c7ea64287e7d25e3530fdba8f91961c4aeab/Dashboard%20Previews/Model.png" alt="SYSCO Sales & Operations Analytics — Power BI Data Model" width="95%">
</p>

## Analysis

### 📌 Executive Overview

The **SYSCO Sales & Operations Analytics Dashboard** is an enterprise-grade commercial intelligence system built in Power BI to monitor B2B foodservice wholesale operations. Serving as an executive decision-support and logistics monitoring platform, it synthesizes transactional line items, carrier transit timelines, catalog hierarchies, and corporate client accounts.

The platform monitors **51,302 units shipped** across **2,154 line transactions** and **830 validated purchase orders**, establishing visibility over **$1,265,339.00 in gross sales revenue**, **$64,942.69 in freight logistics investments**, and an outstanding **95.54% on-time fulfillment efficiency**.

### 📊 Commercial Financial Summary & Core KPIs

| Metric | Portfolio Value | Description / Business Impact |
| :--- | :---: | :--- |
| **Gross Commercial Revenue** | **$1,265,339.00 (~$1.27M)** | Total gross sales volume across all completed commercial delivery orders |
| **Portfolio YoY Growth Rate** | **+158.71%** | Growth outperformance relative to prior-year baseline benchmark ($489.10K target) |
| **Total Orders Fulfilled** | **830 Orders** | Validated corporate, institutional, and restaurant customer deliveries |
| **Distinct Order Line Items** | **2,154 Lines** | Individual product line items processed through distribution centers |
| **Average Order Value (AOV)** | **$1,524.50** | Mean order ticket size (`Total Revenue / Total Orders`) |
| **Order Basket Density** | **2.60 Lines / Order** | Average multi-line product complexity per commercial invoice |
| **Total Units Shipped** | **51,302 Units** | Gross food, beverage, and dry goods units distributed |
| **Total Freight Logistics Cost** | **$64,942.69** | Cumulative commercial shipping costs managed across global carriers |
| **Average Shipping Transit** | **7.45 Days (~8 Days)** | Mean cycle time from order creation to client dock delivery |
| **On-Time Delivery Rate** | **95.54%** | 793 of 830 orders arrived strictly on or before the client's required delivery date |
| **Active Corporate Accounts** | **91 Client Accounts** | Enterprise restaurants, hospitality venues, and institutional buyers |
| **Active Product Catalog** | **77 SKUs (8 Categories)** | 69 active products in circulation; 8 discontinued; 18 active reorder alerts |
| **Commercial Stakeholders** | **29 Suppliers & 9 Sales Reps** | Global vendor relationships coordinated through regional sales teams |

### 📈 Product Category Contribution & Performance

The foodservice inventory comprises 8 distinct food and dry-good categories driving commercial turnover:

| Product Category | Units Sold | Line Items | Total Revenue ($) | Revenue Share % | Average Ticket / Line |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Beverages** | 9,532 | 404 | $267,868.18 | **21.17%** | $663.04 |
| **Dairy Products** | 9,149 | 366 | $234,413.24 | **18.53%** | $640.47 |
| **Confections** | 7,906 | 334 | $167,357.23 | **13.23%** | $501.07 |
| **Meat/Poultry** | 4,199 | 173 | $163,022.36 | **12.88%** | $942.33 |
| **Seafood** | 7,681 | 330 | $131,261.74 | **10.37%** | $397.76 |
| **Condiments** | 5,298 | 216 | $106,047.09 | **8.38%** | $490.96 |
| **Produce** | 2,975 | 135 | $99,624.58 | **7.87%** | $737.96 |
| **Grains/Cereals** | 4,562 | 196 | $95,744.59 | **7.57%** | $488.49 |
| **Total / Portfolio** | **51,302** | **2,154** | **$1,265,339.00** | **100.0%** | **$587.44** |

### 🏆 Top SKUs & Commercial Demand Leaders

The top 10 revenue-generating products account for over **38% of total gross sales**:

| SKU Name | Category | Units Sold | Total Revenue ($) | Portfolio Share % | Commercial Profile |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Côte de Blaye** | Beverages | 623 | $141,396.74 | **11.17%** | Premium imported French wine; highest revenue SKU in catalog |
| **Thüringer Rostbratwurst** | Meat/Poultry | 746 | $80,368.67 | **6.35%** | Specialty meat product commanding strong pricing power |
| **Raclette Courdavault** | Dairy Products | 1,496 | $70,977.85 | **5.61%** | Leading gourmet cheese staple across hospitality clients |
| **Camembert Pierrot** | Dairy Products | 1,577 | $46,825.50 | **3.70%** | High-velocity specialty dairy item |
| **Tarte au sucre** | Confections | 1,083 | $47,234.97 | **3.73%** | Premium bakery dessert driving confectionary margins |
| **Gnocchi di nonna Alice** | Grains/Cereals | 1,263 | $42,593.06 | **3.37%** | Top-performing grain/pasta SKU |
| **Manjimup Dried Apples** | Produce | 886 | $41,819.65 | **3.31%** | Specialty dried fruit leader |
| **Alice Mutton** | Meat/Poultry | 978 | $32,698.38 | **2.58%** | High-ticket protein item |
| **Carnarvon Tigers** | Seafood | 539 | $29,171.87 | **2.31%** | Premium frozen seafood leader |
| **Rössle Sauerkraut** | Produce | 640 | $25,696.64 | **2.03%** | Traditional European condiment leader |

### 🚚 Logistics, Fulfillment & Carrier Distribution

Orders are routed through three primary shipping partners, demonstrating reliable transit metrics:

| Carrier | Orders Handled | Freight Investment ($) | Avg Transit Time | Order Share % | Operational Role |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Speedy Express** | 326 Orders | $24,196.34 | **7.20 Days** | **39.28%** | Primary express partner; fastest delivery turnaround |
| **United Package** | 255 Orders | $21,999.07 | **7.60 Days** | **30.72%** | Medium-to-heavy freight carrier; dependable regional hub reach |
| **Federal Shipping** | 249 Orders | $18,747.28 | **7.71 Days** | **30.00%** | Bulk logistics and long-haul transport specialist |
| **Total / Weighted** | **830 Orders** | **$64,942.69** | **7.45 Days** | **100.0%** | **95.54% On-Time Fulfillment** |

### 💡 In-Depth Financial Analysis & Key Insights

1. **Verified Year-over-Year (YoY) Run-Rate Pacing:**
   - On the **Sales & Orders Page**, the KPI card displays **+158.71%**, which is mathematically exact: Total Sales of **$1.27M** vs. an un-sliced **SPLY Total Sales Target of $489.10K** ($489,095.51).
   - In calendar year terms, 1996 recorded **$207.7K** (starting July 4) and surged **+197.08%** in 1997 to **$617.0K**.
   - Comparing identical like-for-like operational windows (Jan 1 – May 6): 1997 generated **$200,761.06** vs. 1998 generating **$440,623.87**, proving a true like-for-like YoY acceleration of **+119.48%**.
2. **Category Concentration & Revenue Anchors:**
   - **Beverages ($267.9K, 21.2%)** and **Dairy Products ($234.4K, 18.5%)** account for **39.7% of total revenue ($502.3K)**, serving as daily operational revenue anchors.
   - The top single SKU, **Côte de Blaye ($141.4K)**, represents over 52% of all beverage revenue and 11.2% of total enterprise sales.
3. **Fulfillment Reliability & Carrier Equity:**
   - Carrier workload is distributed evenly (39% Speedy Express, 31% United Package, 30% Federal Shipping), avoiding single-carrier dependency.
   - An on-time delivery rate of **95.54% (793/830 orders)** minimizes customer penalty claims and ensures contract retention.
4. **Account & Representative Dynamics:**
   - The top 10 corporate accounts generate over 35% of commercial revenues, with top client **QUICK-Stop** contributing over $110K.
   - Sales reps **Margaret Peacock ($232.9K)** and **Janet Leverling ($202.8K)** lead regional execution, together delivering over 34% of portfolio sales.

### 📐 Key DAX Measures & Formula Reference

All business logic is centralized in the dedicated `DAX` table in the Power BI Semantic Model:

#### 1. Revenue & Time Intelligence
Calculates commercial sales volume, baseline comparisons, and multi-year growth rates:

```dax
// Total Gross Commercial Sales across all order lines
Total Sales = 
SUM(fact_sales[CC Total Sales])

// Same Period Last Year (SPLY) Sales Benchmark
SPLY Total Sales = 
CALCULATE(
    [Total Sales], 
    SAMEPERIODLASTYEAR(dim_date[Date])
)

// Year-over-Year Growth Percentage
YoY % = 
DIVIDE(
    [Total Sales] - [SPLY Total Sales], 
    [SPLY Total Sales]
)

// Period-to-Date Running Totals
TYTD = TOTALYTD([Total Sales], dim_date[Date])
TQTD = TOTALQTD([Total Sales], dim_date[Date])
TMTD = TOTALMTD([Total Sales], dim_date[Date])
```

#### 2. Operational Volume & Supply Chain Metrics
Measures transaction count, fulfillment turnaround, logistics costs, and warehouse counts:

```dax
// Total unique purchase orders
# of Orders = 
DISTINCTCOUNT('dim_order'[Order Key])

// Total catalog products sold
Total Products Sold = 
SUM(fact_sales[Quantity])

// Average order transit time in days
AVG Ship Days = 
AVERAGE(dim_order[CC Ship Days])

// Total freight logistics expenditure
Total Freight = 
SUM(dim_order[Freight])

// Prior-year freight comparison
SPLY Total Freight = 
CALCULATE(
    [Total Freight], 
    SAMEPERIODLASTYEAR(dim_date[Date])
)

// Dynamic Gauge Target Ceiling
MAX Gauge = 2000000
```

#### 3. Dimensional Entity Counts
```dax
// Total active corporate accounts
# of Customers = COUNTROWS(dim_customer)

// Active catalog SKU count
# of Products = COUNTROWS(dim_product)

// Global vendor network count
# of Suppliers = COUNTROWS(dim_supplier)

// Commercial sales team headcount
# of Employees = COUNTROWS(dim_employee)

// Category classifications
Count Categories = COUNTROWS(dim_category)
```

### 🎯 Business Problem & Objectives

1. 🥩 **Category & SKU Mix Optimization:** Identify high-volume staples vs. high-margin specialty items to optimize regional warehouse distribution.
2. 📈 **YoY Pacing & Trajectory Monitoring:** Track true like-for-like quarterly run-rate growth against historical baselines.
3. 🚚 **Carrier Logistics Governance:** Monitor carrier transit days and shipping spend to prevent delayed deliveries across commercial kitchens.
4. 🏢 **Corporate Account Concentration:** Detect order frequency shifts among premier institutional clients to preserve recurring contract revenue.
5. 📦 **Inventory Reorder Automation:** Flag low-stock and discontinued items across warehouse facilities before customer order disruptions occur.

## SQL

The SQL side of this project is being added. `sql/README.md` tracks the five questions below as a checklist and `sql/queries.sql` will hold the queries. Nothing has been written there yet, so no query results are published for these questions.

The schema is the set of workbooks in `Data/`, one table per file. Load them into any SQL engine (DuckDB, SQLite, SQL Server, PostgreSQL) to run the queries.

1. For each category, rank products by total sales and return the top 3 per category (`ROW_NUMBER` over `fact_sales` and `dim_product`).
2. Monthly sales with the change against the previous month (`LAG`) and a running year-to-date total (`SUM ... OVER`) using `dim_order.order_date` and `dim_date`.
3. Fulfilment by carrier: on-time rate, average ship days (`CC Ship Days`) and freight as a share of sales for each `ship_via`.
4. Data-quality check: `fact_sales` rows whose `product_key` or `order_key` has no match in the dimensions, and orders in `dim_order` with no sales lines.
5. Customer concentration: each customer's share of total sales, with a running cumulative share to show how few accounts make up most of the revenue.

## Notes and limitations

- Every figure in this README is computed from the training dataset in `Data/`. Treat the numbers as an illustration of the analysis, not as a report on the real organisation.
- The screenshots in `Dashboard Previews/` are static. Interactivity (slicers, drill-through, tooltips) needs the `.pbix` file opened in Power BI Desktop.
- The SQL section is a plan, not a result. The five questions are listed so the queries can be reviewed as they are written.
- Bands, tiers and segments used in the report are fields defined in the dataset, not external industry benchmarks.

### 📜 License & Author

- **Author:** Kerelos Nakhla ([GitHub](https://github.com/Kerelos-Nakhla))
- **Portfolio:** [Kerelos Nakhla Portfolio](https://github.com/Kerelos-Nakhla/Portfolio)
- **License:** MIT License
