# Data Dictionary

## Overview
The main sales worksheet contains an Excel table named `SalesDataTable`.

The workbook inspection identified 25 columns in the Data worksheet. The following 20 fields were visible in the header row.

| Column | Field | Description |
|---|---|---|
| A | ID | Unique order or transaction identifier |
| B | Order Date | Date of the order |
| C | Year | Year derived from Order Date |
| D | Quarter | Quarter derived from Order Date |
| E | Month | Numeric month |
| F | Month Name | Abbreviated month name |
| G | Region | Sales region |
| H | Country | Country associated with the order |
| I | Sales Channel | Channel through which the sale occurred |
| J | Customer Type | Customer classification |
| K | Product Category | Category of the product |
| L | Product | Product name |
| M | Units Sold | Quantity sold |
| N | Unit Price | Selling price per unit before discount |
| O | Discount % | Discount percentage |
| P | Unit Cost | Cost per unit |
| Q | Revenue | Sales revenue after discount |
| R | COGS | Cost of Goods Sold |
| S | Gross Profit | Revenue minus COGS |
| T | Gross Margin % | Gross profit as a proportion of revenue |

## Calculated Fields

| Field | Calculation |
|---|---|
| Year | YEAR(Order Date) |
| Quarter | Q + ROUNDUP(MONTH(Order Date)/3, 0) |
| Month | MONTH(Order Date) |
| Month Name | TEXT(Order Date, "MMM") |
| Revenue | Units Sold * Unit Price * (1 - Discount %) |
| COGS | Units Sold * Unit Cost |
| Gross Profit | Revenue - COGS |
| Gross Margin % | Gross Profit / Revenue |

## Additional Workbook Columns
The Data worksheet contains 25 columns. Columns U:X contain duplicate date-derived fields, repeating the calculations in columns C:F. Column Y is empty.

## Notes
- Discount % is represented as a percentage.
- Gross Margin % is a ratio expressed as a percentage in Excel.
- Revenue is calculated after discount.
- COGS represents the cost associated with units sold.
- The ID field is counted in the workbook's KPI summary.


## Additional Columns

| Column | Field | Description |
|---|---|---|
| U | Year2 | Duplicate year derived from Order Date. |
| V | Quarter2 | Duplicate quarter derived from Order Date. |
| W | MonthNo | Duplicate month number derived from Order Date. |
| X | Month2 | Duplicate abbreviated month name derived from Order Date. |
| Y | Empty | No field or data present. |
