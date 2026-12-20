# Sales & Inventory Dashboard: Kenyan Electronics Retailer

![Dashboard](images/dashboard.png)

Project: An Excel analysis of 400 sales transactions (synthetic sample data) covering sales, profitability and inventory for a fictional Kenyan electronics retailer, January to December [2025].

## What I built
Data cleaning: found and fixed hidden stray spaces in the Region and Sales_Channel columns. They had split totals in the PivotTables, and I traced both through the pivot labels.
Financial model: calculated gross sales, discounts, net sales, cost, profit and margin per transaction, using an Excel Table, VLOOKUP and calculated columns. Total net sales were KSh 3.06M, with profit of KSh 685K (22.36% margin).
Analysis: PivotTables by region, category, channel, month, salesperson and product, with calculated fields for margin and discount rate.
Inventory tracker: SUMIFS for units sold, a stock equation (opening + received − sold), reorder flags, conditional formatting and data validation.
Interactive dashboard: KPI cards and four charts controlled by a Region slicer, with headlines that update automatically through INDEX/MATCH formulas.
Quality checks: a reconciliation block that confirms the workbook's totals agree with each other.

## Key findings
Computer brings in 40% of sales but earns only a 19.4% margin. Mobile earns 33.0% but is only 5.6% of sales.
Walk-in has the lowest channel margin (20.85%) and the highest discount rate (7.00%). Before discounts, it earns about the same as Online.
Corporate has the best margin (25.33%) but the smallest average order, so its profit may not scale.
Sales fell 53.6% from August to September, but one year of data can't prove a seasonal pattern.

## Limitations
The data is synthetic, and the Stock_Received figures are assumptions added to complete the stock calculation.

## Files
- `Sales_Inventory_Analysis.xlsx`: the finished workbook
- `images/`: dashboard screenshot and PDF

## Skills
Excel Tables, VLOOKUP, SUMIFS, COUNTIF, IF, INDEX/MATCH, TEXT, PivotTables, calculated fields, PivotCharts, slicers, conditional formatting, data validation, data cleaning and reconciliation checks.