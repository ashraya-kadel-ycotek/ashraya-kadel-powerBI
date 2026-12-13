# Power BI Projects

This repository contains two internship Power BI projects. Both projects use Power BI Project (`PBIP`) and TMDL semantic-model formats, with report and model artifacts kept in separate folders.

## Projects

### [Sales Performance Dashboard](Ashraya_Kadel_Sales_Performance_Dashboard%20-%20Submission/README.md)

An executive-style sales report for comparing quarter-to-date performance across states, districts, departments, classes, locations, and time periods. It includes sales, units, transactions, average basket value, discount metrics, prior-year comparisons, YoY changes, and current-versus-prior-year running totals.

Key report pages:

- **QTD** for KPI cards and quarter/month sales matrices.
- **Running Total** for cumulative net-sales and unit comparisons by day of quarter.

### [Item Performance Distribution](Ashraya_Kadel_Item_and_Location_DIstribution/README.md)

A retail item-analysis report that classifies items into **ABCD performance bands** based on positive Net Sales contribution in the selected period. It supports dynamic product/geographic analysis, count-versus-percentage views, Sales and Units Mix, discount penetration, quarterly band movement, and item-level drill-through to transactions.

Key report pages:

- **Item Performance Distribution** for item counts and contribution across product or geographic dimensions.
- **Quarter Distribution Report** for four-quarter band composition and band-movement analysis.
- **Item Sales Detail** for hidden drill-through item KPIs and transaction details.

## Shared Data and Technology

- Both projects use imported semantic models based on sales fact and dimension tables.
- The source system documented in the project definitions is Snowflake.
- Data access, authentication, and model refresh are managed in Power BI Desktop.
- Each folder's README contains the full project structure, model relationships, DAX logic, report pages, refresh requirements, and opening instructions.

## Documentation

- [Sales Performance Dashboard README](Ashraya_Kadel_Sales_Performance_Dashboard%20-%20Submission/README.md)
- [Item Performance Distribution README](Ashraya_Kadel_Item_and_Location_DIstribution/README.md)
