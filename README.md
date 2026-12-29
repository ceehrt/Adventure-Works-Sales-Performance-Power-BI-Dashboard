
# AdventureWorks Sales & Product Performance Dashboard

## Project Overview

An interactive Power BI report designed to analyze sales performance, revenue trends, product profitability, and individual product performance using the Microsoft AdventureWorks data warehouse.

The analysis covers online sales transactions from 2010 to 2014 and consists of two interactive report pages:

- **Sales Performance Dashboard:** Overview of sales, costs, profitability, and annual revenue trends.
- **Product Performance Dashboard:** Detailed analysis of the top five products ranked by sales revenue.

## Data Source

This project uses the Microsoft AdventureWorksDW2025 sample data warehouse.

- **Dataset:** AdventureWorksDW2025
- **Source:** Microsoft SQL Server Samples
- **File format:** SQL Server backup (.bak)
- **Download:** [AdventureWorksDW2025.bak](https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksDW2025.bak)

The database was restored to SQL Server 2025 using SQL Server Management Studio (SSMS) and connected to Power BI Desktop for data modeling, analysis, and visualization.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft SQL Server 2025
- SQL Server Management Studio 22.12.1 (SSMS)
- SQL
- DAX (Data Analysis Expressions)
- Relational Data Modeling

## Page 1 – Sales Performance Dashboard

![AdventureWorks Sales Performance Dashboard](Sales_AdventureWorks.png)

### Dashboard Features

- Interactive year filtering.
- Revenue and cost analysis.
- Gross profit and gross profit margin calculations.
- Sales performance by product category.
- Gross profit and cost breakdown by category.
- Annual sales trend analysis.

### Key Business Insights

- Total sales reached $29.36 million.
- Gross profit reached $12.08 million, with an overall gross profit margin of 41.15%.
- Bikes generated approximately 96.46% of total revenue.
- Accessories achieved the highest gross profit margin of 62.60%.
- Annual sales peaked in 2013, reaching $16.35 million.

## Page 2 – Product Performance Dashboard

![AdventureWorks Product Performance Dashboard](Product_Dashboard.png)

### Dashboard Features

- Interactive Year and Product Category slicers.
- Dynamic Top 5 product ranking based on sales revenue.
- Detailed product performance table, including total sales, quantity sold, total cost, gross profit, and profit margin.
- Bar charts comparing sales revenue and quantity sold for the top five products.
- Dynamic filtering and interactive data exploration.

### Key Business Insights

- Mountain-200 bikes dominate the top five products by sales revenue across the full analysis period.
- Mountain-200 Black, 46 generated the highest revenue of approximately $1.37 million, with 620 units sold.
- All five top-performing products achieved gross profit margins ranging from 45.60% to 45.62%.

## Business Recommendations

- Explore cross-selling accessories to bike customers to potentially improve overall profitability.
- Maintain appropriate inventory levels for high-revenue products.
- Monitor product-level profitability alongside sales revenue and quantity sold.
- Evaluate opportunities to diversify revenue across product categories.

## Data Modeling

The relational data model connects fact and dimension tables to support interactive sales and product profitability analysis.

![Data Model](Modelling.png)

### Tables Used

- **FactInternetSales:** Online sales transactions and financial data.
- **DimDate:** Calendar dates and year-based analysis.
- **DimProduct:** Product information.
- **DimProductCategory:** Product categories.
- **DimProductSubcategory:** Product subcategories.

## Skills Demonstrated

- SQL data retrieval and validation.
- Relational data modeling.
- DAX measures and financial KPI calculations.
- Dynamic Top N filtering and product ranking.
- Interactive Power BI report development.
- Data visualization and storytelling.
- Sales and profitability analysis.
- Business insights and recommendations.
