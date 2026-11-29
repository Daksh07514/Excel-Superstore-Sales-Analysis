## Excel-Superstore-Sales-Analysis
Interactive retail sales analysis and dashboard using Microsoft Excel

## Project Overview
This project focuses on analyzing retail sales data using Microsoft Excel to identify business trends, evaluate sales performance, and generate meaningful business insights
through an interactive dashboard. The project uses the Sample Superstore dataset and demonstrates data cleaning, data transformation, data analysis, and dashboard creation.

## Business Objectives
- Analyze overall sales and profit performance.
- Identify top-performing and low-performing regions.
- Understand monthly and yearly sales trends.
- Evaluate sales performance across categories and sub-categories.
- Analyze sales and profit across different customer segments.
- Examine returned orders and their impact on sales.
- Compare the performance of regional managers.

## Business Questions Addressed

This analysis aims to answer the following key business questions:

1. Which regions and regional managers generate the highest sales and profit?
2. How do sales and profit vary across different customer segments?
3. Which product categories and sub-categories contribute the most to sales?
4. Which sub-categories are generating losses and need business attention?
5. How do sales change over different months and years?
6. What impact do returned orders have on overall sales and profitability?
7. Which areas of the business show opportunities for improvement?

## Tools and Technologies
Microsoft Excel 2019
Power Query
PivotTables and PivotCharts
Excel formulas and KPI calculations
Interactive Slicers

## Dataset Source
Dataset: Sample Superstore Dataset
Source: [Tableau Sample Data](https://public.tableau.com/app/learn/sample-data)

## Data Cleaning and Preparation
The dataset consisted of three tables: Orders, Returns, and People.

## The following steps were performed using Power Query:
- Checked the dataset for missing values, errors, and duplicate records.
- Standardized text fields using Trim and Clean transformations.
- Merged the Orders and Returns tables using Order ID.
- Merged the Orders and People tables using Region.
- Replaced unmatched return values with "No" because the Returns table contained records of returned orders.
- Checked and corrected data types where required.
- Loaded the cleaned and transformed data into Excel for analysis.

## Analysis Performed
The project includes the following analyses:-

- Sales performance by Regional Manager.
- Yearly and monthly sales trends.
- Region-wise sales and profit analysis.
- Returned orders sales and profit analysis.
- Category-wise and sub-category-wise sales performance.
- Segment-wise sales and profit analysis.
- Identification of top-performing and loss-making sub-categories.

## Key Business Insights
**Regional Performance**: West and East regions recorded the highest sales and profit, while the South region recorded the lowest performance.
**Category Performance**: Technology and Furniture were among the leading categories in terms of sales.
**Sub-Category Performance**: Chairs and Phones were among the leading sub-categories by sales.
**Loss-Making Sub-Categories**: Supplies, Bookcases, and Tables were identified as generating negative profit.
**Customer Segments**: The Consumer segment recorded the highest sales, approximately $1,170,659, followed by the Corporate segment at approximately $715,806.
**Regional Managers**: Sadie and Chuck managed regions with the highest sales performance.
**Returns Analysis**: Returned records represented approximately 8% of all line items. This is calculated as a returned line-item rate, not a unique order return rate.
**Profitability**: Differences in profit across regions and customer segments were comparatively less pronounced than differences in sales.

## Interactive Dashboard
![Superstore Sales Dashboard](Dashboard_Screenshot.png)
The dashboard includes:-
KPI cards displaying Total Sales, Total Profit, Total Orders, and Returned Line-Item Rate.
Six interactive charts covering different aspects of business performance.
Slicers for Year, Region, and Segment.
Interactive filtering to explore the data and compare performance across different categories.

## Conclusion
- This project demonstrates how Microsoft Excel and Power Query can be used to transform raw retail data into meaningful business insights.
- The analysis highlights sales trends, regional performance, customer segment contributions, and loss-making product categories.
- The interactive dashboard makes it easier to explore business performance and supports data-driven decision-making.

## Project Files
The repository contains the following project files:
- [Download Excel Workbook](Superstore_Sales_Dashboard.xlsx)
- [View Dashboard PDF](Superstore_Sales_Dashboard.pdf)
- [View Dashboard Screenshot](Dashboard_Screenshot.png)

Superstore_Sales_Dashboard.xlsx – Excel workbook containing the cleaned data, PivotTables, analysis, and interactive dashboard.
Superstore_Sales_Dashboard.pdf – PDF version of the dashboard.
Dashboard_Screenshot.png – Screenshot of the final dashboard.
