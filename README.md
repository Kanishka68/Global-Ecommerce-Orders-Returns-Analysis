# Global E-Commerce Orders & Returns Analysis (2024–2026)

## About the Project

I built this project using Power BI to analyse an e-commerce dataset covering orders, products, customers, sales and returns from 2024 to 2026.

The main goal was to understand how different product categories perform in terms of revenue and profit, and to find out which products and categories contribute most to returns.

I worked with five related tables, cleaned and prepared the data using Power Query, created relationships between the tables and used DAX to build measures for the dashboard.

This project helped me get practical experience with data modelling and understanding how to turn raw transactional data into useful business insights.


## Dashboard Preview

### 1. Sales and Customer Analysis
![Sales and Customer Analysis](https://raw.githubusercontent.com/Kanishka68/Global-Ecommerce-Orders-Returns-Analysis/main/Sales%20and%20Customer%20Analysis.png)

### 2. Product Returns Trend Analysis
![Product Returns Trend Analysis](https://raw.githubusercontent.com/Kanishka68/Global-Ecommerce-Orders-Returns-Analysis/main/Product%20Returns%20Trend%20Analysis.png)

## Dataset

The dataset contains five CSV files:

| Table | Records | Description |
|---|---:|---|
| Customers | 3,000 | Customer details and segments |
| Products | 345 | Product information and categories |
| Orders | 14,000 | Order details, status and sales information |
| Order Items | 29,671 | Individual items included in each order |
| Returns | 2,433 | Product return records and reasons |

**Dataset:** [Global E-Commerce Orders & Returns Dataset (2024–2026)](https://prime-levels.com/data-hub/global-ecommerce-orders-returns-2024-2026)

*Note: This is a synthetic dataset used for learning and analysis.*

## Tools Used

- Microsoft Power BI
- Power Query
- DAX
- Excel / CSV
- Data Modelling

## What I Worked On

### 1. Data Cleaning (Power Query)

I started by importing all five tables into Power BI and checking their structure, data types and missing values.

Some of the work I did:

- Checked row counts and column data types.
- Standardised date and numeric columns.
- Identified missing values in delivery days and customer first-order dates.
- Investigated missing values instead of filling them without understanding their meaning.
- Checked foreign key consistency using Merge Queries and Left Anti joins.
- Verified that there were no unmatched records in the main table relationships.
- Reviewed negative profit values and retained them because they represented genuine transactions.

Foreign key validation results:

| Validation | Unmatched Rows |
|---|---:|
| Orders → Customers | 0 |
| Order Items → Orders | 0 |
| Order Items → Products | 0 |
| Returns → Order Items | 0 |

### 2. Data Modelling

I created relationships between Customers, Products, Orders, Order Items and Returns.

I also created a separate DateTable for time-based analysis.

One interesting part was handling the relationship between the DateTable and Returns table. Since the active date relationship was already connected to the order date, I created an inactive relationship with the actual return date and used `USERELATIONSHIP()` in DAX to analyse monthly returns.

### 3. DAX Measures

I created measures to calculate important sales and returns metrics, including:

- Product Revenue
- Total Profit
- Units Sold
- Returned Units
- Total Returns
- Product Return Rate
- Returns by Return Date

I also used `CALCULATE()`, `DISTINCTCOUNT()`, `DIVIDE()` and `USERELATIONSHIP()` while developing the measures.

For example, the Product Return Rate was calculated as:

```dax
Product Return Rate % =
DIVIDE(
    DISTINCTCOUNT(returns[order_item_id]),
    DISTINCTCOUNT(order_items[order_item_id]),
    0
)
```

### 4. Dashboard Development

I created an interactive Product & Returns Analysis Dashboard to explore sales and return performance.

The dashboard includes:

- KPI cards for revenue, profit, units sold and return metrics.
- Revenue by Product Category.
- Profitability by Category.
- Monthly Returns Trend.
- Returns by Reason.
- Returned Units by Category.

I also added Year, Category, Region and Return Reason slicers to make it easier to analyse different parts of the dataset.

## Some Findings from the Analysis

A few interesting observations from the dashboard:

- **Electronics** generated the highest revenue, approximately $3.5M, and also had the highest category profit of approximately $0.79M.
- **Apparel** had the highest number of returned units, with 1,435 returns.
- **Wrong size or fit** was the most common return reason, accounting for 719 return records.
- The overall product return rate displayed on the dashboard was approximately 8.20%.

These findings also raised some questions about how better sizing information and more accurate product descriptions could help reduce product returns.

*Figures are based on the unfiltered dashboard view and the synthetic dataset.*

## What I Learned

While working on this project, I got hands-on experience with:

- Cleaning and preparing multiple datasets using Power Query.
- Understanding relationships between fact and dimension tables.
- Working with one-to-many relationships.
- Writing DAX measures for business KPIs.
- Using inactive relationships with `USERELATIONSHIP()`.
- Building interactive dashboards in Power BI.
- Analysing sales, profitability and product return patterns.

## Project Files

The repository contains:

- Power BI dashboard (`.pbix`)
- Dashboard screenshots
- Project documentation

## Author

**Kanishka Bansal**  
B.Tech, Information Technology  
NIT Kurukshetra

