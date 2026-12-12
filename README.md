# Superstore Sales & Product Analytics Dashboard

An interactive Power BI report built with the Sample Superstore dataset. It explores sales, profit, customer segments, products, regions, returns, and shipping across 2016–2019.

![Executive Overview dashboard preview](dashboard-preview.jpg)

## Project overview

The report has two pages designed for interactive analysis.

### Executive Overview
- KPI cards for total sales, total profit, profit margin, running total, annual growth, and previous sales.
- Sales trend over time, with year, customer segment, and region filters.
- Sales by US state, profit by segment, and sales by person.

### Product Analytics
- Category and sub-category sales, profit, and profit margin.
- Quantity sold, order count, loss-making order count, and loss-order rate.
- Product performance by category and region, profitability group, returns, and shipping mode.

![Product Analytics dashboard preview](product-analytics-preview.jpg)

## Dataset

The original Excel workbook contains three sheets: **Orders**, **People**, and **Returns**. Orders includes order and ship dates, ship mode, customer and segment, geography, product category and sub-category, sales, quantity, discount, and profit. People maps regional managers, while Returns records returned orders.

## Data preparation and analysis

The report was built in Power BI after data cleaning, as part of the project workflow. Its model and measures support sales, profit, profit margin, running total, annual growth, previous sales, and loss-order analysis. The dashboard filters let viewers explore performance by year, region, segment, category, sub-category, and shipping mode. The exact step-by-step Power Query transformations were not included in the supplied project materials, so they are not claimed here.

## Project files

- [Dashboard and Final.pbix](Dashboard%20and%20Final.pbix) — interactive Power BI report.
- [Sample - Superstore 2019.xls](Sample%20-%20Superstore%202019.xls) — original source workbook.
- dashboard-preview.jpg and product-analytics-preview.jpg — screenshots extracted from the supplied walkthrough video.

## How to view

Download the PBIX file and open it in Power BI Desktop. Use the page navigation and filters to explore the report. The Excel workbook is included so the source tables can be reviewed alongside the dashboard.
