# Olist E-commerce Data Analysis | Microsoft Excel

An end-to-end e-commerce data analysis project using Microsoft Excel to explore order activity, customer behavior, product categories, seller performance, payments, reviews, and delivery performance.

## Project Overview

The project uses the [Brazilian E-Commerce Public Dataset by Olist on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) to organize business data, build PivotTable summaries, calculate key performance indicators (KPIs), and present findings through an Excel dashboard. Attribute the dataset to Olist and follow its CC BY-NC-SA 4.0 licence terms; the dataset is anonymized real commercial data, not synthetic.

**Tools:** Microsoft Excel, Power Query, PivotTables, PivotCharts

## Analysis Workflow

1. **Data preparation:** Imported and organized the source tables in Excel / Power Query.
2. **Data understanding:** Reviewed the available order, customer, product, seller, payment, review, and location data.
3. **Analysis:** Built PivotTables to summarize sales, payment methods, product categories, customer activity, reviews, and delivery performance.
4. **KPI reporting:** Collected key metrics for the dashboard.
5. **Visualization:** Presented key measures and business patterns in an Excel dashboard.
6. **Insights:** Summarized the main findings to support business discussion.

**Dataset attribution and licence:** Olist, *Brazilian E-Commerce Public Dataset by Olist*, Kaggle. [Dataset page](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce). Licence: CC BY-NC-SA 4.0 (Attribution-NonCommercial-ShareAlike).\n\n## Dataset Tables

The workbook analysis covers these source tables:

- Customers
- Orders
- Order Items
- Payments
- Reviews
- Products
- Sellers
- Geolocation
- Product Category Translation

## Key Performance Indicators

| KPI | Result |
|---|---:|
| Unique orders | 99,441 |
| Unique customers | 96,096 |
| Unique products | 32,951 |
| Average product sales per order (workbook-reported) | 137.75 |
| Average review score | 4.09 |
| Average delivery days | 12.09 |

*The 12.09-day delivery figure is reported by the workbook; its calculation has not been independently validated. The 137.75 average product-sales metric is also copied from the workbook; its exact formula and currency unit are not documented in this repository, so it should be treated as a workbook-reported figure rather than an independently reproducible KPI.*

## Key Business Insights

1. **Credit cards account for the largest payment value:** R$12,542,084.19 of R$16,008,872.12 total payment value (78.3%) in the payment PivotTable.
2. **Five-star reviews are the largest review group:** 57,328 of 99,224 reviews (57.8%).
3. **São Paulo leads the state sales summary:** R$5,202,955.05 in item price, representing 43.5% of that PivotTable's total.
4. **Health & beauty is the top category** in the category sales PivotTable, with R$1,258,681.34 in item price.
5. **Average delivery time is reported as 12.09 days** in the workbook's delivery analysis; this value still requires validation.

These findings describe the workbook's summarized data. They do not demonstrate causation. State and category results come from separate PivotTable summaries and should not be compared as if they shared the same total.

[Read the detailed KPI and insight notes](docs/insights-summary.md).

## Excel Dashboard Preview

The dashboard was created in Microsoft Excel. This repository does not contain a Power BI dashboard.

![Olist Excel dashboard preview](images/Screenshot%202026-12-09%20112831.png)

[Open the dashboard screenshot](images/Screenshot%202026-12-09%20112831.png).

## Workbook Contents and Repository Files

The Excel workbook contains worksheets for source tables, analysis summaries, PivotTables / PivotCharts, and the KPI dashboard.

| Repository item | Description |
|---|---|
| `README.md` | Project overview, KPIs, insights, and dashboard preview |
| `docs/insights-summary.md` | Detailed KPI and analysis notes |
| `images/` | Dashboard screenshot |

## Large Workbook Note

The original Excel Binary Workbook (`.xlsb`) is approximately 120.34 MB and is maintained separately rather than committed to GitHub because it exceeds GitHub's regular 100 MB per-file limit. The workbook is needed for the original PivotTables, cached data, and interactive dashboard experience.

The repository therefore provides the project documentation and dashboard preview, not the full interactive workbook. The workbook's source dataset and redistribution terms should be checked before sharing the file publicly.

## What This Project Demonstrates

- Preparing and organizing multi-table business data
- Building PivotTables and PivotCharts
- Calculating and presenting business KPIs
- Analyzing sales, customers, products, payments, reviews, and delivery
- Communicating descriptive findings through an Excel dashboard

## Author

**Jaykumar Patel**  
Aspiring Data Analyst  
[GitHub Profile](https://github.com/jaykumar-analyst)
