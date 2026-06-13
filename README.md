# Pizza Sales Analytics: Azure SQL & Power BI Project


![Dashboard Overview](images/Sales_Overview.png)

## Overview
This project is an end-to-end **data analytics pipeline** that ingests raw sales data into **Azure Blob Storage**, cleans and models it into a **star schema** in **Azure SQL Database**, and visualizes business and operational insights through an interactive **Power BI** dashboard. The dataset covers 48,620 pizza order line items across a full year (2015).

**Skills demonstrated:** Building cloud-based data pipelines with Azure Blob Storage and Azure SQL Database, writing T-SQL for data cleaning and dimensional modeling, performing data quality checks and reconciliations, and designing Power BI dashboards with DAX measures.

## Data Flow
Raw CSV data was uploaded to **Azure Blob Storage**, connected to **Azure SQL Database** using a **SAS token** based **external data source**, and loaded into a **staging table**. From there, the data was validated, cleaned, and restructured into a **star schema**, which was then connected to **Power BI** for reporting.

## Data Ingestion
- Connected **Azure SQL Database** to **Azure Blob Storage** using a **database scoped credential** and **SAS token**
- Loaded raw data into a **staging table** using **BULK INSERT**
- Identified a real **data quality** issue where text fields such as pizza names (e.g. "The Pepperoni, Mushroom, and Peppers Pizza") contained commas within quoted values, causing load failures with Azure SQL's CSV parser
- Resolved the issue by cleaning the affected fields prior to loading
- Successfully loaded all 48,620 rows into the staging table

![Azure Resources Overview](images/Azure_Resource_Group.png)

The Azure environment includes a Storage Account for raw data, a SQL Server, and a SQL Database, all provisioned under a single resource group for this project.

## Data Quality Checks
- Verified no **null values** in key fields including pizza ID, order ID, order date, and pricing
- Checked for and confirmed zero **duplicate** order line items
- Validated **price consistency** by confirming quantity multiplied by unit price matched total price across all rows, with zero mismatches
- Identified mixed **date formats** (some as month/day/year, others as day/month/year) and standardized all dates to a single consistent format during modeling, documenting this as a data assumption
- Confirmed full year coverage from January 1 to December 31, 2015, across 358 distinct order dates

This **reconciliation** step ensured the dataset was reliable and analytically ready before building the reporting layer.

## Dimensional Modeling
- Restructured the flat staging table into a **star schema** for efficient reporting and clear **metric definitions**
- Built a **pizza dimension table** (dim_pizza) with 91 unique products, including name, category, size, ingredients, and unit price
- Built a **date dimension table** (dim_date) with 358 dates, broken down by day, month, quarter, year, and weekday
- Built a **fact table** (fact_orders) containing all 48,620 order line items, linked to both dimensions
- Defined the **grain of the data**: each row represents an individual order line item (pizza ID), multiple line items can belong to the same order (21,350 unique orders), and the actual pizza product is identified separately (91 distinct pizza type and size combinations)
- Used this understanding of grain to design **fact and dimension tables** that support accurate aggregation at the order, product, and line item level

![Azure SQL Database Schema](images/Azure_SQL_Database.png)

The **star schema** tables were created in Azure SQL Database alongside the original staging table, completing the transformation from raw data to an analytics ready model.

## Power BI Dashboard
- Connected the modeled **star schema** tables to **Power BI** and established **relationships** between the fact table and both dimension tables
- Defined key metrics including total revenue, total orders, average order value, total quantity sold, order hour, and weekday using **DAX**

**Page 1: Sales Overview**
- Total revenue: 817.86K
- Total orders: 21,000
- Average order value: 38.31
- Total pizzas sold: 49,000
- Monthly revenue trend
- Top 10 pizzas by revenue
- Revenue breakdown by category

![Sales Overview][def]

**Page 2: Operational Analytics**
- Orders by hour of day
- Orders by day of week
- Revenue by pizza size
- Quantity sold by category and size

![Operational Analytics](images/Operational_Analytics.png)

## Key Insights
- Classic and Supreme category pizzas together account for roughly half of total revenue
- Large sized pizzas generate the highest revenue share, at approximately 45 percent
- Order volume peaks during lunch hours (12 to 1 PM) and dinner hours (5 to 6 PM)
- Friday is the busiest day for orders, while Sunday consistently sees the lowest order volume

## Tools and Technologies
- **Azure Blob Storage** for raw data storage
- **Azure SQL Database** for staging, data quality validation, and **dimensional modeling** using **T-SQL**
- **Power BI Desktop** for data modeling, **DAX** measures, and dashboard design

## Conclusion
This project covers the full data analytics workflow, from raw data ingestion and quality checks to star schema modeling in **Azure SQL Database** and dashboard delivery in **Power BI**. It reflects the kind of data framework and BI work involved in enterprise analytics roles, combining technical execution with an analytical, quality-first approach to data.