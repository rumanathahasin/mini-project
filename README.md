# E-Commerce Sales Data Analysis and Visualization

## Project Overview

This mini project focuses on analyzing an E-Commerce Retail Sales dataset using Microsoft Excel and Power BI.

The main objective of this project is to clean and prepare the raw data using Excel, perform basic data analysis, and create interactive visualizations using Power BI to understand sales performance, product categories, and business insights.

## 1. Data Pre-processing Using Excel

I used Microsoft Excel to clean the dataset, handle missing values, standardize data, and prepare it for analysis.

### 1.1 Removing Duplicates

Column: Order ID

Checked the Order ID column for duplicate records.

Removed duplicate Order IDs to avoid repeated records and maintain data accuracy.

### 1.2 Handling Missing Values

Order Date

Identified 7 missing values in the Order Date column.

Retained the missing dates as blank because the original date information was unavailable.

Created a new column named Date Status using the IF and ISBLANK functions.

Classified records as:

Missing: When the Order Date cell is blank.

Available: When the Order Date contains a valid date.

Corrected numerical date values by applying the appropriate Date format in Excel.

City

Identified 18 missing values in the City column.

Since customer address, state, and pincode details were unavailable, replaced the blank values with Unknown using filters.

Quantity

Identified missing values in the Quantity column.

Calculated the missing values using Unit Price, Discount Rate, and Total Amount.

Example formula:

Quantity = Total Amount / (Unit Price * (1 - Discount Rate))

Unit Price

Identified missing values in the Unit Price column.

Calculated the missing values using Quantity, Discount Rate, and Total Amount.

Example formula:

Unit Price = Total Amount / (Quantity * (1 - Discount Rate))

Discount Rate

Identified 6 missing values in the Discount Rate column.

Calculated the missing values using Quantity, Unit Price, and Total Amount.

Example formula:

Discount Rate = 1 - (Total Amount / (Quantity * Unit Price))

Total Amount

Identified 6 missing values in the Total Amount column.

Calculated the missing values using Quantity, Unit Price, and Discount Rate.

Example formula:

Total Amount = Quantity * Unit Price * (1 - Discount Rate)

### 1.3 Standardizing Formats

Standardized customer names using Find & Replace to maintain consistency.

Corrected inconsistent product category names, such as 'Electronic' and 'Electronics', using Find & Replace.

### 1.4 Creating Calculated Fields

Discount Status

Created a new column named Discount Status using the IF and OR functions.

Used this column to identify whether a discount was given or not.

Applied green highlighting to identify the relevant discount-related cells during data checking.

### 1.5 Filtering and Sorting

Used filters to identify blank cells and check missing values in different columns.

Checked customer names to identify inconsistent entries.

Used sorting to arrange records in ascending and descending order for easier comparison and analysis.

### 1.6 Creating Pivot Tables and Pivot Charts

Analysis Question:

How much total sales did each product category generate?

Created a Pivot Table using Product Category and Total Amount.

Created a Donut Pivot Chart to compare total sales across product categories.

Analyzed the chart to identify the highest and lowest sales categories.

Key Insight:

Home & Kitchen generated the highest total sales, possibly due to higher demand or more units sold. Beauty Products generated the lowest total sales, possibly due to lower demand or fewer units sold.

## 2. Data Modeling and Visualization Using Power BI

After completing data cleaning in Excel, I imported the prepared dataset into Power BI for data modeling and visualization.

### 2.1 Data Modeling

Explored Excel Pivot Tables and Pivot Charts.

Practiced Many-to-One relationships in data modeling.

Created a separate Dim_Product table using DAX.

Practiced Many-to-Many relationships in Power BI.

Explored how relationships help organize and analyze data.

### 2.2 KPI Cards Using DAX

Created four KPI cards to display important business information:

Total Sales

Total Orders

Average Unit Price

Total Quantity

These cards provide a quick overview of the overall sales performance.

### 2.3 Matrix Visualization

Created a Matrix visual to display summarized data.

Practiced analyzing data in a structured row-and-column format.

Used the Matrix along with KPI cards to understand the overall results.

## 3. Power BI Report – Visualization Explanation

Project Report: E-Commerce Sales Data Analysis and Visualization

### 3.1 KPI Cards

Created four KPI cards to display important business metrics:

Total Sales: 1.89M

Total Orders: 547

Average Unit Price: 1.10K

Total Quantity: 1.969K

These cards help understand the overall business performance at a glance.

### 3.2 Product Category Slicer

Used a slicer to filter the report based on product categories. It helps view sales information for a selected category.

### 3.3 Total Sales by Data Status

Used a Donut Chart to compare sales from available and missing data records.

Available records: 98.85%

Missing records: 1.15%

This visual helps understand how much each data status contributes to total sales.

### 3.4 Total Quantity Sold by Product Category

Used a Bar Chart to compare the quantity sold across product categories.

Home & Kitchen recorded the highest quantity with 548.

Books recorded the lowest quantity with 241.

This comparison helps identify which product categories sold more and which sold less.

### 3.5 Total Orders – Gauge Chart

Used a Gauge Chart to compare actual orders with an assumed target.

Actual Orders: 547

Minimum: 0

Maximum: 600

Assumed Target: 560

The actual order count is 13 below the assumed target.

### 3.6 Total Sales by City and Data Status

Used a Map Visual to display sales across different cities.

Included Data Status to distinguish available and missing records. This helps understand sales distribution across locations.

### 3.7 Total Quantity and Unit Price by Product Category

Used a Scatter Chart to analyze the relationship between quantity and unit price across product categories.

This visual helps understand how quantity and unit price values are distributed.

### 3.8 Total Sales by Product Category and Data Status

Used a Column Chart to compare sales across product categories and data statuses.

Electronics recorded the highest sales at approximately 0.72M.

Home & Kitchen followed with approximately 0.64M.

This visual helps compare sales performance between different product categories.

### 3.9 Tooltip (TT)

Added Tooltips to the Map Visual and 100% Stacked Chart to display additional information when hovering over the visuals.

Map Tooltip:

City

Data Status

Total Sales Amount

100% Stacked Chart Tooltip:

Product Category

Data Status

Sales Amount

Total

Tooltips make it easier to view additional details without adding more information directly to the report.

## 4. Conclusion

Through this E-Commerce Sales Data Analysis and Visualization project, I gained practical experience in cleaning and preparing data using Excel and creating interactive visualizations using Power BI.

I learned how to handle missing values, remove duplicates, standardize data, use Excel formulas, create Pivot Tables and Pivot Charts, build data models, establish relationships, and create DAX-based KPI cards.

I also gained experience in using different visualizations, including Bar Charts, Donut Charts, Scatter Charts, Column Charts, Maps, Gauge Charts, Matrix visuals, Slicers, and Tooltips.

Overall, this project helped me understand how to analyze sales data, compare product performance, and identify meaningful business insights. It also improved my practical knowledge of data analysis and visualization.
