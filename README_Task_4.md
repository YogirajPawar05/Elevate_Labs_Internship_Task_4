# Task 4 -- Dashboard Design

## Project Overview

This project was completed as part of the Elevate Labs Data Analyst
Internship. The objective was to design an interactive business
dashboard that helps stakeholders explore sales performance and
profitability.

The dashboard was created in **Microsoft Power BI Desktop** using the
Kautilya Partners practice sales dataset, which was also used in the
earlier data visualization task. A separate Power BI file was saved for
Task 4 so that the original Task 2 project remained unchanged.

## Objectives

-   Present key sales and profitability metrics in a clear dashboard.
-   Compare performance across regions, sales channels, and product
    categories.
-   Analyze revenue and profit trends over time.
-   Add interactive slicers so users can explore different segments and
    periods.
-   Prepare a PowerPoint summary of the dashboard.

## Tools and Technologies

-   Microsoft Power BI Desktop
-   DAX (Data Analysis Expressions)
-   PowerPoint
-   Kautilya Partners practice sales dataset

## Dataset

The dataset contains sales transaction information, including fields
such as: - Order ID and Order Date - City and Region - Sales Channel -
Category and Product - Units and Unit Price - Discount Percentage -
Revenue and Cost

## Data Model and Measures

A dedicated date table was created using the sales table's `Order Date`
range and related to the sales table through the date field. The date
table includes calendar attributes such as Year, Month Number, Month,
and Year-Month.

The dashboard includes the following measures and calculations: -
**Profit:** Revenue minus Cost. - **Total Orders:** Distinct count of
Order ID. - **Total Units Sold:** Sum of Units. - **Previous Month
Revenue:** Revenue evaluated for the previous month using the date
table. - **Sales Growth %:** Month-over-month revenue change divided by
previous-month revenue. - **Profit Margin %:** Total Profit divided by
Total Revenue.

## Dashboard Components

### KPI Cards

-   Total Revenue
-   Total Profit
-   Total Orders
-   Total Units Sold
-   Monthly Sales Growth
-   Profit Margin

### Visualizations

-   Revenue by Region
-   Monthly Revenue Trends
-   Revenue Contribution by Category
-   Revenue by Sales Channel
-   Profit by Product Category
-   Revenue vs. Cost by Product Category
-   Monthly Profit Trend
-   Revenue vs. Profit by Category

### Interactive Filters

The report includes slicers for: - Region - Category - Channel -
Year-Month

Visual interactions were configured so the slicers filter the relevant
KPI cards and charts. The report was tested by changing and clearing
slicer selections.

## Deliverables

-   `Task 4 - Dashboard Design.pbix` -- Power BI dashboard file.
-   `Task_4_Dashboard_Summary.pptx` -- PowerPoint summary presentation.
-   `Dashboard_Screenshot.png` -- Dashboard screenshot/preview (include
    this file if captured).
-   Dataset file -- Include the dataset in the repository if
    redistribution is permitted.

## How to Use

1.  Download the Power BI `.pbix` file.
2.  Open it using Microsoft Power BI Desktop.
3.  Use the Region, Category, Channel, and Year-Month slicers to filter
    the report.
4.  Review the KPI cards and charts to explore sales and profitability
    performance.
5.  Open the PowerPoint file for a summary of the dashboard design and
    its analytical components.

## Notes

-   The Power BI report is an interactive dashboard; the PowerPoint is a
    summary and presentation companion.
-   The dashboard uses the practice sales dataset and does not represent
    audited or real-world company performance.
-   Add the dashboard screenshot to the repository after capturing it
    from Power BI.
