# BlinkIT Grocery Sales Analysis | Power BI
![Dashboard](https://github.com/sxalisa003-alt/BlinkIt-Sales-Analysis/blob/d6a9609e48ab0516747d568e5199ce1e2b21a135/media/Screenshot%202026-12-02%20145938.png)
## Project Overview

This project analyses BlinkIT grocery sales data to evaluate product performance, outlet sales and customer ratings.

The objective is to provide business stakeholders with an overview of sales performance and identify patterns across product categories, fat content, outlet locations, outlet sizes and outlet types.

An interactive Power BI dashboard was developed to support sales monitoring and business decision-making.

## Business Requirements

The analysis focuses on the following business questions:

1.  What are the overall sales, average sales, number of items and average customer rating?

2.  How do sales perform across different product fat-content categories?

3.  Which product categories generate the highest sales?

4.  How do product sales vary across outlets?

5.  How does outlet establishment year relate to sales performance?

6.  Which outlet sizes and location tiers generate the highest sales?

7.  How do sales, item volumes and customer ratings vary across outlet types?

## Dataset Overview

The analysis uses the `BlinkIT Grocery Data.xlsx` workbook.

| Dataset characteristic | Details |
| --- | --- |
| Records | 8,523 |
| Columns | 12 |
| Product categories | 16 |
| Unique item identifiers | 1,559 |
| Unique outlets | 10 |

The dataset includes information on:

-   Product identifiers and categories.

-   Product fat content and weight.

-   Outlet identifiers and establishment years.

-   Outlet size, type and location tier.

-   Item visibility.

-   Sales and customer ratings.

## Data Preparation

Data was imported from Excel into Power BI and prepared using Power Query.

Preparation included:

-   Reviewing column names and data types.

-   Checking data quality and missing values.

-   Standardising inconsistent fat-content labels.

-   Reviewing numerical and categorical fields.

-   Preparing the dataset for analysis and visualisation.

The fat-content categories included inconsistent labels such as `LF`, `low fat`, `reg` and `Regular`. These were standardised into **Low Fat** and **Regular**.

The `Item Weight` column contained 1,463 missing values. These were identified during data-quality checks.

## Dashboard View


https://github.com/user-attachments/assets/04e8ff1f-d1de-4f9b-9d36-17b502c2ce02



## Key Performance Indicators

The dashboard tracks four primary performance indicators:

-   **Total Sales:** Overall sales value recorded in the dataset.

-   **Average Sales:** Average sales value per record.

-   **Number of Items:** Total number of records.

-   **Average Rating:** Average customer rating.

## Dashboard Analysis

The Power BI report explores five main areas:

### 1\. Product Performance

-   Sales by fat content.

-   Sales by item type.

-   Average sales, item volumes and ratings by product category.

### 2\. Outlet Sales Performance

-   Sales by outlet establishment year.

-   Sales by outlet size.

-   Sales by outlet location tier.

### 3\. Outlet Performance Comparison

-   Sales by outlet type.

-   Average sales by outlet type.

-   Item volumes and average ratings across outlet types.

### 4\. Interactive Analysis

Users can filter the dashboard by:

-   Outlet location tier.

-   Outlet size.

-   Item type.

The report also includes interactive visual filtering to support deeper exploration of sales performance.

### 5\. Business Insights

The dashboard enables stakeholders to identify leading product categories, compare outlet performance and explore differences in sales across outlet characteristics.

## Initial Data Findings

Based on the workbook:

| Metric | Result |
| --- | --- |
| Total sales | 1,201,681.49 |
| Average sales per record | 140.99 |
| Number of records | 8,523 |
| Average customer rating | 3.97 / 5 |

Additional observations:

-   Fruits and Vegetables recorded the highest total sales among product categories.

-   Snack Foods ranked second in total sales.

-   Tier 3 outlets recorded the highest total sales by location tier.

-   Medium-sized outlets recorded the highest total sales by outlet size.

-   Supermarket Type1 contributed the largest share of recorded outlet sales.

-   Low Fat products accounted for the larger share of sales after standardising fat-content labels.

## Tools & Technologies

-   **Microsoft Power BI:** Dashboard development and data visualisation.

-   **Power Query:** Data cleaning and transformation.

-   **DAX:** KPI calculations and analytical measures.

-   **Microsoft Excel:** Source data.

## Business Value

The dashboard provides stakeholders with visibility into:

-   Overall sales performance.

-   Product categories contributing most to sales.

-   Differences in outlet performance.

-   Customer rating patterns.

-   Sales distribution across outlet locations and sizes.

These insights can support product-performance reviews, outlet comparisons and further investigation into sales opportunities.

## Limitations

-   The dataset does not include a transaction date or sales-period history, limiting time-based trend analysis.

-   Missing item-weight values may affect analyses involving product weight.

-   Sales figures are reported in the dataset's supplied units; no currency is assumed.

-   The analysis is descriptive and does not establish the causes of sales or rating differences.

## Project Outcome

This project demonstrates a business-focused data analytics workflow, from requirements gathering and data preparation to KPI development, interactive dashboard creation and business insight generation.

The final report provides an accessible view of BlinkIT's recorded grocery sales performance across products and outlets.
