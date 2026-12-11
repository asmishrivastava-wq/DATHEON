# Task 4 – Corporate Financial KPI Dashboard & Scenario Analysis

**Internship:** DathEon Internship  
**Task:** Task 4 – Financial KPI Dashboard  
**Tool:** Microsoft Power BI Desktop

## 1. Project Overview

This project focuses on developing an interactive Corporate Financial KPI Dashboard using Microsoft Power BI.

The dashboard analyzes financial performance through key metrics such as Gross Sales, Discounts, Net Sales, Cost of Goods Sold (COGS), and Profit. It also includes variance analysis and dynamic scenario modeling to understand how changes in sales growth and manufacturing costs can impact business profitability.

## 2. Project Objectives

- Analyze important financial performance indicators.
- Track Gross Sales, Net Sales, Discounts, COGS, and Profit.
- Compare financial performance across countries, products, and segments.
- Analyze monthly sales trends.
- Perform sales variance analysis.
- Create interactive financial dashboards.
- Build dynamic scenario models using What-If parameters.
- Evaluate the impact of sales growth and COGS inflation on profitability.

## 3. Dataset Description

**Dataset Name:** Microsoft Financial Sample

**Dataset Source:** https://www.datheon.in/datasets/financial_sample.xlsx

The dataset includes the following columns:

- Segment
- Country
- Product
- Discount Band
- Units Sold
- Manufacturing Price
- Sale Price
- Gross Sales
- Discounts
- Sales
- COGS
- Profit
- Date
- Month Number
- Month Name
- Year

## 4. Tools and Technologies Used

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Microsoft Excel

## 5. Dashboard Pages

### Page 1 – Executive Overview

This page provides a high-level overview of the company's financial performance.

**Key Performance Indicators:**
- Total Gross Sales
- Net Sales
- Total Profit
- Total Discounts
- Gross Profit Percentage
- COGS Ratio

**Visualizations:**
- Sales by Segment
- Profit by Product
- Monthly Sales Trend

**Interactive Filters:**
- Year
- Country
- Segment
- Product

### Page 2 – Variance Analysis

This page focuses on analyzing financial performance and comparing actual sales with scenario-based sales forecasts.

**Key Performance Indicators:**
- Net Sales
- Scenario Sales Forecast
- Sales Variance
- Sales Variance Percentage

**Visualizations:**
- Financial Waterfall Chart
- Actual vs Scenario Sales by Country
- Actual vs Scenario Sales by Segment
- Country and Segment Margin Matrix

**Interactive Filters:**
- Year
- Country
- Product
- Discount Band

### Page 3 – Scenario Forecasting

This page provides interactive scenario modeling through What-If parameters.

**Scenario Parameters:**
- Sales Growth Percentage (0%–30%)
- COGS Inflation Percentage (0%–20%)

**Key Performance Indicators:**
- Scenario Sales Forecast
- Scenario COGS
- Scenario Profit
- Scenario Profit Margin
- Profit Change

**Visualizations:**
- Scenario Profit by Country
- Scenario Profit by Product

Users can adjust the scenario parameters to understand how different business assumptions affect projected sales and profitability.

## 6. Key DAX Measures

The following DAX measures were created to calculate important financial KPIs:

```dax
Total Gross Sales = SUM(Financials[Gross Sales])

Total Discounts = SUM(Financials[Discounts])

Net Sales = SUM(Financials[Sales])

Total COGS = SUM(Financials[COGS])

Total Profit = SUM(Financials[Profit])

Total Units Sold = SUM(Financials[Units Sold])

Gross Profit % =
DIVIDE([Net Sales] - [Total COGS], [Net Sales], 0)

COGS Ratio =
DIVIDE([Total COGS], [Net Sales], 0)

Segment Margin =
DIVIDE([Total Profit], [Net Sales], 0)
```

## 7. Scenario Modeling

Dynamic scenario modeling was implemented using Power BI What-If parameters.

**Scenario Sales Forecast:**

```dax
Scenario Sales Forecast =
[Net Sales] * (1 + DIVIDE([Sales Growth % Value], 100))
```

**Scenario COGS:**

```dax
Scenario COGS =
[Total COGS] * (1 + DIVIDE([COGS Inflation % Value], 100))
```

**Scenario Profit:**

```dax
Scenario Profit =
[Scenario Sales Forecast] - [Scenario COGS]
```

**Sales Variance:**

```dax
Sales Variance =
[Net Sales] - [Scenario Sales Forecast]
```

**Sales Variance Percentage:**

```dax
Sales Variance % =
DIVIDE([Sales Variance], [Scenario Sales Forecast], 0)
```

**Scenario Profit Margin:**

```dax
Scenario Profit Margin =
DIVIDE([Scenario Profit], [Scenario Sales Forecast], 0)
```

**Profit Change:**

```dax
Profit Change =
[Scenario Profit] - [Total Profit]
```

## 8. Key Business Insights

- The dashboard provides a clear overview of financial performance across different countries, products, and business segments.
- Monthly sales trends help identify changes in business performance over time.
- Product and segment analysis helps identify areas contributing to sales and profitability.
- The waterfall chart illustrates the relationship between Gross Sales, Discounts, Net Sales, COGS, and Profit.
- Scenario modeling demonstrates how changes in sales growth and COGS inflation can influence projected profitability.
- Interactive filters make it easier to explore financial data from different perspectives.

## 9. Dataset Limitations

The provided Financial Sample dataset does not contain actual budget targets or manufacturing cost center identifiers.

Therefore:
- Sales variance analysis uses scenario-based sales forecasts rather than recorded budget targets.
- Manufacturing cost analysis is based on the available COGS and Manufacturing Price fields.
- Scenario forecasting uses user-defined assumptions and is not a statistical forecasting model.

## 10. Project Deliverables

- Interactive Power BI Dashboard (.pbix)
- Dashboard PDF Export (.pdf)
- README Documentation (.md)
- Financial Sample Dataset (.xlsx), if included

## 11. Conclusion

This project demonstrates the use of Microsoft Power BI for financial data analysis, KPI monitoring, variance analysis, and dynamic scenario modeling.

The interactive dashboard transforms financial data into meaningful business insights and helps users understand financial performance and evaluate the potential impact of different business scenarios on profitability.

**Project completed as part of the DathEon Internship – Task 4.**
