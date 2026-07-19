# SQL Data Analytics Project

[Data_analysis_queries.sql](https://github.com/user-attachments/files/30170015/Data_analysis_queries.sql)

End-to-end SQL analysis on a sales data warehouse (customers, products, and sales fact tables), covering exploratory analysis, business metrics, ranking analysis, time-series trends, and advanced window functions.

## Dataset

Dataset used from Baraa Salim's (Data With Baraa) SQL Data Analytics course, structured as a star schema:
- `gold.dim_customers` — customer details
- `gold.dim_products` — product catalog
- `gold.fact_sales` — sales transactions

## Techniques Used

- Aggregations (SUM, COUNT, AVG) with GROUP BY
- Multi-table JOINs (customer, product, sales)
- Ranking analysis (TOP N queries)
- Time-series analysis (yearly, monthly trends)
- CTEs (Common Table Expressions)
- Window Functions (AVG() OVER PARTITION BY, comparative analysis)
- CASE statements for categorization

## Key Insights

- **Bikes dominate revenue**: Bikes make up only 33% of the product catalog but generate ~96% of total revenue
- **Geographic concentration**: The US and Australia together account for 59% of the customer base, with the US alone contributing 40%.
- **Balanced demographics**: Customer gender split is nearly even (50.5% Male, 49.4% Female).
- **Seasonal demand**: December is the strongest sales month, and year-over-year product performance shows high volatility rather than steady growth for most products.

## Tools

SQL Server , SSMS 

## Acknowledgements

Dataset and project structure inspired by Baraa Salim's (Data With Baraa) SQL Data Analytics course. Built as a practice project to apply and demonstrate SQL skills.
