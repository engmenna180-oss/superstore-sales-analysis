# Superstore Sales & Product Analytics Dashboard

An interactive Power BI report built with the Sample Superstore dataset. It explores sales, profit, customer segments, products, regions, returns, and shipping across 2016–2019.

## Project overview

The report has two pages:

### Executive Overview
- KPI cards for Total Sales, Total Profit, Profit Margin, Running Total, Annual Growth, and Previous Sales.
- Sales trend across time, with filters for year, customer segment, and region.
- Sales by US state, profit by segment, and sales by person.

### Product Analytics
- Category and sub-category sales, profit, and profit margin.
- Quantity sold, total orders, loss-making order count, and loss-order rate.
- Product performance by category and region, profitability grouping, returned orders, and shipping mode.

## Dataset

The supplied Excel workbook contains three sheets: **Orders**, **People**, and **Returns**. Orders includes order and ship dates, ship mode, customer and segment, geography, product category and sub-category, sales, quantity, discount, and profit. People maps regional managers; Returns records returned orders.

## Data preparation and analysis

The PBIX contains the report model and measures used in the visuals, including sales, profit, profit margin, running total, annual growth, previous sales, and loss-order metrics. The dashboard is designed for interactive exploration using its year, region, segment, category, sub-category, and shipping filters. The exact Power Query cleanup steps are not documented here because they cannot be confirmed from the report layout alone.

## Project files

- **Superstore-Sales-Dashboard.pbix** — interactive Power BI report.
- **Sample-Superstore-2019.xls** — source Excel workbook.
- **dashboard-preview.jpg** and **product-analytics-preview.jpg** — screenshots taken from the supplied walkthrough video.

## How to open

Download the PBIX file and open it in Power BI Desktop. Use the report's filters and page navigation to explore the dataset.
