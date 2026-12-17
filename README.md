# Superstore Sales Performance Dashboard

## Project Overview

This project presents an interactive sales performance dashboard developed using Microsoft Power BI.

The dashboard analyzes the Superstore dataset to explore sales performance, profitability, customer segments, product categories, and regional sales trends.

The main objective is to transform raw sales data into meaningful visualizations that support data-driven business decisions.

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query Editor
- DAX (Data Analysis Expressions)
- Microsoft Excel
- GitHub

## Dataset

The project uses the Superstore dataset, containing 9,994 sales records.

The data model includes three tables:

- Orders
- People
- Returns

## Project Implementation

### Phase 1: Data Preparation and Executive Overview

- Imported and inspected the dataset using Power Query.
- Checked data types, missing values, and column quality.
- Established relationships between the Orders, People, and Returns tables.
- Created DAX measures for Total Sales, Total Profit, and Profit Margin.
- Designed an Executive Overview dashboard with KPI cards, sales charts, and a year slicer.

### Phase 2: Sales and Profit Analysis

- Created a line chart to analyze monthly sales and profit.
- Compared profitability across product categories using a bar chart.
- Analyzed the relationship between discounts and profit using a scatter chart.
- Used a waterfall chart to visualize profit contributions by category.

### Phase 3: Regional and Customer Analysis

- Created an Azure Maps visualization to analyze sales by state.
- Used a donut chart to compare customer segments.
- Developed a heat map using a matrix and conditional formatting.
- Added a region slicer for interactive filtering.
- Implemented drill-through functionality to display detailed regional sales.

## Key Findings

- Total Sales: Approximately 2.30 million.
- Total Profit: Approximately 286.40 thousand.
- Profit Margin: 12.47%.
- Technology generated the highest profit among product categories.
- The West region achieved the highest total sales.
- The Consumer segment accounted for approximately 50.56% of total sales.
- Several transactions with high discount rates showed negative profits.

## Dashboard Pages

1. Executive Overview
2. Sales & Profit Analysis
3. Regional & Customer Analysis
4. Region Details

## Project File

`Superstore_Final.pbix`

Open the file using Microsoft Power BI Desktop to explore the interactive dashboard.

## Conclusion

This project demonstrates how Power BI can be used to transform sales data into an interactive business intelligence dashboard. The visualizations help identify sales trends, profitable product categories, customer behavior, and regional performance differences.
