# Olist E-Commerce Business Analysis with SQL

## Project Overview
This project analyzes **112,650+ cleaned transactional records** from the Brazilian E-Commerce Public Dataset by Olist using **SQL (SQLite in Python)**. It answers four core business questions covering revenue drivers, monthly growth trends, logistics bottlenecks, and customer retention.

## Tools & SQL Concepts Used
* **SQLite3** & **Python (Pandas)** in Google Colab
* **CTEs (`WITH`)**
* **Window Functions (`LAG()`, `RANK()`)**
* **Aggregations, Conditional Logic (`CASE WHEN`), and Date Functions (`STRFTIME`)**

## Key Business Insights

### 1. Top Revenue Categories
* **#1 `health_beauty`:** `$1,412,089.53` in revenue across `8,647` orders (also the highest late delivery rate in the Top 10 at **7.56%**).
* **#2 `watches_gifts`:** `$1,264,333.12` with the highest average item value (**$215.79**).
* **#3 `bed_bath_table`:** `$1,225,209.26` with the highest order volume (**9,272** orders).

### 2. Monthly Revenue Trend & Seasonality
* Peak monthly revenue occurred in **November 2017 (`2017-11`)**, reaching **`$1,153,364.20`** (`7,289` orders), representing a **+53.55% MoM increase** (Black Friday effect).
* During **2018**, revenue stabilized around **`$985K – $1.13M` per month** from January to August.

### 3. Logistics Bottlenecks (States with ≥ 100 Orders)
* **Slowest average delivery:** **Amazonas (`AM`)** averaged **26.0 days** per delivery (only **3.07%** late, suggesting conservative delivery estimates).
* **Worst reliability:** **Alagoas (`AL`)** had the highest late delivery rate at **20.84%** (`24.0` avg days), followed by **Maranhão (`MA`)** at **18.00%** (`21.2` avg days).

### 4. Customer Retention & Lifetime Value (LTV)
| Customer Segment | Customers | Avg. LTV | Segment Revenue |
| :--- | :---: | :---: | :---: |
| **1. One-time Buyer** | 90,557 | $160.73 | $14,555,586.29 |
| **2. Repeat Buyer (2 orders)** | 2,573 | $291.03 | $748,811.57 |
| **3. Loyal Buyer (3+ orders)** | 228 | $506.03 | $115,375.89 |

* **Actionable Recommendation:** Over **96%** of customers are one-time buyers. A loyal customer generates **3.15x more revenue** than a one-time buyer (`$506.03` vs. `$160.73`), making post-purchase retention campaigns and faster shipping in high-delay states (`AL`, `MA`, `SE`) the highest-leverage growth opportunities.

## Files Included
* `02_Olist_SQL_Business_Analysis.ipynb`: Executed Google Colab notebook with all SQL queries and result tables.