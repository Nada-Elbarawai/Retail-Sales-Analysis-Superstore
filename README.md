# Retail Sales Analysis – Superstore

## Project Overview

Retail Sales Analysis – Superstore is an Excel-based data analytics project focused on evaluating retail sales performance and profitability across different regions, product categories, and sub-categories.

The project uses Microsoft Excel and Power Query to clean, transform, analyze, and visualize sales data, translating business performance metrics into actionable insights through Pivot Table analysis and an interactive executive dashboard.

The analysis covers January 2025 to June 2026, with a particular focus on understanding the relationship between sales growth and profitability.

## Business Objectives

- Evaluate overall Sales Revenue and Profit performance.
- Analyze sales and profitability trends over time.
- Identify the highest- and lowest-performing regions.
- Compare sales and Profit Margin across product categories and sub-categories.
- Investigate the relationship between discount levels and profitability.
- Identify business areas where high sales do not translate into strong profit margins.
- Provide actionable recommendations to support business decision-making.

## Dataset Overview

The project uses a Superstore retail sales dataset containing transaction-level information.

**Main Data Fields:**

- Order and transaction details
- Customer and product information
- Region, State, and City
- Sales and Quantity
- Discount and Profit
- Shipping information
- Return indicators and return reasons

**Analysis Period:** January 2025 – June 2026

**Currency:** Egyptian Pound (EGP), as presented in the project analysis.

## Tools & Technologies

- Microsoft Excel
- Power Query
- Pivot Tables
- Pivot Charts
- Excel Dashboard
- Data Cleaning & Transformation
- Data Profiling
- Exploratory Data Analysis (EDA)
- Business Intelligence
- Data Visualization

## Project Workflow

1. **Data Understanding:** Reviewed the dataset structure, available fields, data types, and business context.
2. **Data Quality Assessment:** Used Power Query data profiling tools, including Column Quality, Column Distribution, and Column Profile, to identify missing values, duplicates, inconsistencies, and unusual records.
3. **Data Cleaning & Preparation:** Addressed missing and inconsistent values, standardized text fields, removed one fully duplicated transaction, and retained valid business conditions such as negative profit.
4. **Business Question Definition:** Established analytical questions covering sales trends, regional performance, category performance, and profitability.
5. **KPI Development:** Defined Total Sales Revenue, Total Profit, and Profit Margin.
6. **Exploratory Data Analysis:** Used Pivot Tables to investigate sales and profitability across time, regions, categories, sub-categories, and discount levels.
7. **Diagnostic Analysis:** Investigated Furniture profitability, Bookcases discount impact, H1 performance changes, and Central Region profitability.
8. **Dashboard Development:** Created a one-page interactive executive dashboard with KPI cards, performance comparisons, trends, and filters.
9. **Executive Summary:** Translated the analysis into key findings and business recommendations.

## Data Cleaning & Preparation

The original dataset contained 651 records. After verifying and removing one fully duplicated transaction, the final dataset contained 650 records.

Key data preparation actions included:

- Replaced one missing Region value with Central after checking other records from Ohio.
- Retained one missing Sales value as null because the correct value could not be reliably determined.
- Applied Trim to remove trailing spaces from Category values.
- Standardized `standard class` to `Standard Class` in Ship Mode.
- Removed one verified duplicate transaction.
- Retained and flagged a record with Quantity = 0 for review.
- Retained negative Profit transactions because they may represent genuine loss-making sales.
- Kept blank Return Reason values for transactions where Returned = No.

## Key Performance Indicators (KPIs)

- **Total Sales Revenue:** Total monetary value of sales generated during the analysis period.
- **Total Profit:** Total profit generated from sales.
- **Profit Margin %:** Profit generated relative to Sales Revenue.

## Dashboard Preview

The project includes a one-page interactive executive dashboard presenting the main sales and profitability indicators.

**Dashboard Components:**

- KPI Cards: Total Sales Revenue, Total Profit, and Profit Margin %
- Dynamic H1 growth indicators
- Sales trend analysis
- Category profitability comparison
- Bookcases discount vs. Profit Margin analysis
- Regional Profit Margin comparison

**Interactive Filters:**
- Year
- Region
- Category

The dashboard follows a storytelling-focused design approach using a Z-pattern layout and a three-color rule.

## Key Business Insights

- **Sales & Profit Growth:** H1 2026 Sales increased by 14.65% compared with H1 2025, while Profit increased by 8.89%.
- **Profit Margin Pressure:** Profit Margin declined from approximately 17.84% in H1 2025 to 16.94% in H1 2026.
- **Regional Performance:** Central generated the highest regional Sales Revenue at EGP 352.6K but recorded the lowest regional Profit Margin at 16.55%. South achieved the highest margin at 19.63%.
- **Category Performance:** Furniture generated EGP 377.9K in Sales but recorded the lowest category Profit Margin at 12.25%.
- **Sub-Category Performance:** Bookcases recorded the lowest Profit Margin within Furniture at 5.50%.
- **Discount Impact:** Bookcases Profit Margin declined across higher discount levels, reaching -1.50% at the 30% discount level.
- **Central Region Diagnostic:** Furniture generated EGP 121,446.95 in Central Region Sales with an approximate Profit Margin of 11.84%, compared with approximately 19% for Technology and Office Supplies.

## Business Recommendations

- **Improve Furniture Profitability:** Review Furniture performance, particularly Bookcases, before pursuing additional sales growth.
- **Review Discount Strategy:** Evaluate Bookcases discount levels and assess whether higher discounts generate sufficient sales value to justify lower margins.
- **Investigate Regional Performance:** Examine Central Region's Furniture performance to identify opportunities to improve profitability.
- **Monitor Profitable Growth:** Track Sales growth together with Profit Margin to ensure revenue growth translates into stronger profitability.
- **Review Product Mix:** Monitor category and sub-category contributions to identify changes affecting overall margins.

## Project Resources & Downloads

Access the project files and supporting materials:

| Resource | Description | Link |
|---|---|---|
| Dataset | Original Superstore retail sales dataset | [Download Dataset](DataSet.xlsx) |
| Excel Analysis & Dashboard | Excel workbook containing Power Query, Pivot Table Analysis, and the interactive Dashboard | [View Excel Analysis & Dashboard](Sales_Analysis.xlsx) |
| Project Documentation | Detailed project workflow, data quality assessment, cleaning, analysis, and dashboard methodology | [View Project Documentation](Project_Documentation.docx) |
| Executive Summary | Key findings, business implications, and recommendations | [View Executive Summary](Executive_Summary.docx) |

## Conclusion

This project demonstrates how Microsoft Excel and Power Query can be used to transform raw retail sales data into meaningful business insights.

Through data cleaning, Pivot Table analysis, profitability investigation, and executive dashboard development, the project highlights the importance of evaluating sales performance alongside profitability to support informed business decisions.
