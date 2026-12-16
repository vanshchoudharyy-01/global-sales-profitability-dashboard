# Methodology

## 1. Project Objective
Analyze sales performance and profitability using Excel, with a focus on revenue, COGS, gross profit, and gross margin.

## 2. Data Organization
The workbook contains four worksheets:

- Data: Main sales dataset stored in the Excel table `SalesDataTable`.
- Detail1: Revenue detail and supporting analysis.
- Sheet2: Pivot Table summaries and KPI calculations.
- Sheet3: Dashboard visualization sheet.

## 3. Data Fields and Calculations

### Time Dimensions
Year, Quarter, Month, and Month Name are derived from Order Date.

### Revenue
Revenue is calculated using:

`Revenue = Units Sold * Unit Price * (1 - Discount %)`

Excel formula:
`=M2*N2*(1-O2)`

### Cost of Goods Sold
`COGS = Units Sold * Unit Cost`

Excel formula:
`=M2*P2`

### Gross Profit
`Gross Profit = Revenue - COGS`

Excel formula:
`=Q2-R2`

### Gross Margin
`Gross Margin % = Gross Profit / Revenue`

Excel formula:
`=IFERROR(S2/Q2,0)`

## 4. Analysis Process
1. Organize sales records in an Excel table.
2. Calculate time-based fields using Order Date.
3. Calculate Revenue, COGS, Gross Profit, and Gross Margin.
4. Summarize business performance through Pivot Tables.
5. Analyze revenue by month, country, sales channel, and region.
6. Present key metrics and visualizations in the dashboard.

## 5. KPI Summary
The workbook's visible KPI summary reports:

- Revenue: 645,223.18
- Gross Profit: 296,384.25
- Gross Margin: approximately 45.93%
- Units Sold: 6,698
- Order Count (Count of ID): 2,707
- COGS: 348,838.93

These figures reflect the workbook's current summary snapshot.

## 6. Analysis Dimensions
- Time: Month and quarter
- Geography: Region and country
- Sales: Sales channel
- Customers: Customer type
- Products: Product and product category

## 7. Deliverables
- Excel analytical workbook
- Pivot Table analysis
- Dashboard visualizations
- Project documentation

## 8. Limitations
This documentation describes the workbook structure and calculations identified during inspection. No independent data-quality validation or reconciliation of every Pivot Table has been performed.
