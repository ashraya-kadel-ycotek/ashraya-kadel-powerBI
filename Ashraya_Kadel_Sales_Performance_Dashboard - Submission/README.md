# Sales Performance Dashboard

## Project Overview

This Power BI Project (PBIP) contains a sales performance report and its semantic model. The report is designed to compare sales results across selected quarters and business segments, with prior-year comparisons and cumulative performance through the latest date with sales data.

The main measures focus on net sales, units sold, transaction count, average basket value (ABV), and discount percentage.

## Business Purpose

The report helps users answer questions such as:

- How are sales, units, transactions, average basket value, and discounts performing?
- How do results compare with the same period in the prior year?
- How does performance change across quarters, months, and days within a quarter?
- Which states, districts, departments, classes, and locations contribute to the selected results?
- How far has the current quarter progressed compared with the prior-year quarter?

## Project Structure

- `Report1-Ashraya Kadel.pbip` is the project entry point. It references the report artifact.
- `ashrayakadel.Report/` contains the report definition, pages, visual configurations, theme, and registered wordmark image.
  - `definition.pbir` links the report to the semantic model in the neighboring folder.
  - `definition/pages/` contains the two report pages and their visual JSON definitions.
  - `StaticResources/` contains the Fluent2 base theme and a registered image resource.
- `ashrayakadel.SemanticModel/` contains the model definition and supporting metadata.
  - `definition/tables/` contains TMDL definitions for the fact and dimension tables, measures, calculation group, and generated date tables.
  - `definition/relationships.tmdl` declares model relationships.
  - `definition/model.tmdl` and `definition/database.tmdl` contain model-level settings.
  - `DAXQueries/Query 1.dax` and `TMDLScripts/Script 1.tmdl` are saved query/script resources.
  - `diagramLayout.json` stores the model diagram layout.
- `.pbi/` folders contain Power BI local settings and cache files; they are not the report's source definitions.

Keep the report and semantic model folders together so the relative model reference remains valid.

## Data Model

The semantic model is organized around the imported `FCT_SALES` fact table and these business dimensions:

- **Product and organization:** `DIM_ITEM`, `DIM_CLASS`, `DIM_DEPARTMENT`, and `DIM_COMPANY`.
- **Geography:** `DIM_LOCATION`, `DIM_DISTRICT`, and `DIM_STATE`.
- **Calendar:** `DIM_DAY`, `DIM_WEEK`, `DIM_QUARTER`, and `DIM_YEAR`.
- **Customer:** `DIM_CUSTOMER`.

The declared key relationships connect sales to item, customer, day, and location. The related dimensions form these hierarchies:

- Day → week → quarter → year.
- Location → district → state.
- Item → class → department → company.

The model also contains a disconnected `Quarter Selector Table`, used by measures to apply the selected quarter, and a `Time` calculation group for current-period and prior-year comparisons. Numerous `LocalDateTable_*` tables and a `DateTableTemplate_*` are Power BI-generated date structures rather than additional business dimensions.

## Key Measures

- **Net Sales** sums `FCT_SALES[NET_SALES]`.
- **Units Sold** sums `FCT_SALES[SLS_QTY]`.
- **Transaction Count** counts distinct transaction IDs.
- **ABV** divides net sales by transaction count.
- **Discount %** divides the sum of discounts by the sum of sales amount.
- **Prior-year measures** map calendar dates to the `DIM_DAY[PY_DATE]` values to calculate the corresponding prior-year period.
- **YoY and YoY%** calculate the difference from prior-year net sales and the difference as a proportion of prior-year sales. Related percentage measures are also defined for units, transaction count, ABV, and discounts.
- **Running-total measures** accumulate net sales or units by day within the selected quarter for the current and prior-year periods.
- **Latest Sales Date / Show Available Dates** identify the latest date with sales and suppress running-total results beyond the available data.
- **Dynamic Header Text** displays the selected quarter and its available date range.

The `Time` calculation group defines `Current`, `PY`, `YoY`, `YoY%`, and `YoY Color` calculation items. The model also includes measures for conditional colors and comparison labels; the report explains that YoY is red when down and green when up, with triangles for YoY percentages.

## Report Pages

### QTD

The QTD page presents a quarter-focused sales dashboard. Its slicers use quarter, state, district, department, class, and location type. KPI cards show net sales, units sold, transaction count, ABV, and discount percentage. Matrix visuals break results down by quarter and month and show measures including net sales, prior-year net sales, YoY and YoY%, units, transactions, ABV, and discount percentage. A dynamic header reports the selected quarter and date range.

### Running Total

The Running Total page focuses on cumulative performance within a selected quarter. Its slicers use quarter, district, department, and location. Two line charts compare current- and prior-year running totals by day of quarter: one for net sales and one for units sold. Daily matrix visuals provide the day-level values, running totals, and YoY percentage comparisons. The calculations limit results to dates through the latest available sales date.

The report definition orders QTD before Running Total and sets QTD as the active page. The pages can be opened using Power BI's standard report page navigation.

## Key Features

- Slicers provide quarter and business-segment filtering on each page.
- Quarter-selection measures use DAX filter expressions to apply the chosen quarter to calculations.
- Current-period, prior-year, YoY, and YoY-percentage logic is reusable through the `Time` calculation group.
- Running totals compare equivalent days in the selected and prior-year quarters and stop at the latest date with sales.
- Conditional color and triangle indicators communicate the direction of YoY changes.
- The project defines two report pages. No dedicated drill-through page or custom bookmark/navigation control was identified in the report definitions.

## Data Sources

The semantic model's Power Query partitions use the Snowflake connector and navigate to the `MODULE2_ETL` database and `GOLD` schema for the fact and dimension tables. These tables are configured in Import mode.

The PBIP files contain no credential values. The Snowflake connection endpoint is part of the Power Query source definition; authentication is managed by Power BI and is not documented here. No separate external connection-parameter file was identified.

## How to Open

1. Keep `Report1-Ashraya Kadel.pbip`, `ashrayakadel.Report/`, and `ashrayakadel.SemanticModel/` in their current relative arrangement.
2. Open `Report1-Ashraya Kadel.pbip` in a version of Power BI Desktop that supports PBIP projects and TMDL semantic models.
3. If prompted, sign in or configure credentials for the Snowflake connection.
4. Refresh the model in Power BI Desktop when you have access to the configured source.

## Important Notes

- Opening the project does not grant access to Snowflake. Refreshing requires valid authentication and permission to read the referenced database and schema.
- Connection details are defined in the model's Power Query M expressions. If the source environment changes, update the connection in Power BI Desktop and save the project.
- The model includes a calculation group and TMDL definitions; use a compatible Power BI Desktop version when editing or refreshing the project.
- This README documents the checked-in project definitions. It does not verify live source availability, current Snowflake contents, or report behavior after refresh.
