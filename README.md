# AdventureWorks Sales Performance Dashboard

## Project Overview

An interactive Power BI dashboard designed to analyze sales performance, product profitability, and revenue trends using the AdventureWorks data warehouse.

## Data Source

This project uses the Microsoft AdventureWorksDW2025 sample data warehouse, which contains sales transactions, product information, customer data, and other business-related data.

- **Dataset:** AdventureWorksDW2025
- **Source:** Microsoft SQL Server Samples
- **File format:** SQL Server backup (.bak)
- **Download:** [AdventureWorksDW2025.bak](https://github.com/Microsoft/sql-server-samples/releases/download/adventureworks/AdventureWorksDW2025.bak)

The database was restored to SQL Server 2025 using SQL Server Management Studio (SSMS) and connected to Power BI Desktop for data modeling, analysis, and visualization.

## Tools and Technologies

- Microsoft Power BI Desktop
- Microsoft SQL Server 2025
- SQL Server Management Studio 22.12.1 (SSMS)
- DAX
- Data Modeling

## Dashboard Features

- Interactive year filtering
- Revenue and cost analysis
- Gross profit and gross profit margin
- Sales performance by product category
- Profit and cost breakdown by category
- Annual sales trend analysis

## Dashboard Preview

![AdventureWorks Sales Performance Dashboard](Sales_AdventureWorks.png)

## Key Business Insights

The analysis covers online sales transactions from 2010 to 2014.

- Total sales reached $29.36 million.
- Gross profit reached $12.08 million, with an overall gross profit margin of 41.15%.
- Bikes generated approximately 96.46% of total revenue.
- Accessories achieved the highest gross profit margin of 62.60%.
- Annual sales peaked in 2013, reaching $16.35 million.

## Business Recommendation

Explore cross-selling accessories to bike customers to potentially improve overall profitability.

## Skills Demonstrated

SQL data retrieval and validation, relational data modeling, DAX calculations, interactive dashboard development, data visualization, and business analysis.

## Data Modeling

The data model connects fact and dimension tables
to support interactive sales and profitability analysis.

![Data Model](Modelling.png)
