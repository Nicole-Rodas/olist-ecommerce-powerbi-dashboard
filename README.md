# Olist E-Commerce Performance Dashboard (2016–2018)

An end-to-end **Power BI** portfolio project analyzing the Brazilian **Olist E-Commerce dataset** to track sales performance, top product categories, and logistics/delivery efficiency across states.

![Olist E-Commerce Performance Dashboard](dashboard_preview.png)

## Project Overview
This executive dashboard transforms raw e-commerce order data into interactive business insights. It enables stakeholders to monitor revenue growth, evaluate average delivery times, identify late-delivery bottlenecks by state, and filter performance across years (2016–2018).

## Key Metrics (KPIs)
* **Total Revenue:** ~$16M (sum of order item values)
* **Total Orders:** ~99K distinct orders
* **Avg. Delivery Days:** 12.01 days
* **Late Delivery %:** 6.59% of delivered orders arriving after the estimated delivery date

## Key Insights
* **Revenue Growth & Seasonality:** Monthly revenue grew steadily from late 2016 through 2018, reaching a sharp peak (~$1.2M) during **Black Friday (November 2017)**. *(The drop in September 2018 reflects the dataset cutoff).*
* **Top 5 Revenue Categories:** `health_beauty`, `watches_gifts`, `bed_bath_table`, `sports_leisure`, and `computers_accessories` drive the largest share of sales.
* **Logistics Bottlenecks:** Delivery delays vary significantly across Brazilian states, with **AL, MA, and SE** showing the highest late-delivery rates compared to lower-delay states like **AM, AC, and AP**.

## Tools & Skills Used
* **Power BI Desktop:** Interactive dashboard design, visual hierarchy, custom styling, and tile slicers.
* **Power Query (ETL):** Data cleaning, fixing decimal/locale formatting issues (`en-US` vs. comma decimals), parsing timestamps, and enforcing proper data types (Boolean, Decimal, Date/Time).
* **DAX (Data Analysis Expressions):** Custom measures for dynamic KPIs and filtering.

## DAX Measures
```dax
Total Revenue = SUM(olist_clean_master[total_value])

Total Orders = DISTINCTCOUNT(olist_clean_master[order_id])

Late Delivery % = 
DIVIDE(
    CALCULATE(COUNTROWS(olist_clean_master), olist_clean_master[is_late] = TRUE()),
    CALCULATE(COUNTROWS(olist_clean_master), NOT(ISBLANK(olist_clean_master[delivery_days]))),
    0
)
