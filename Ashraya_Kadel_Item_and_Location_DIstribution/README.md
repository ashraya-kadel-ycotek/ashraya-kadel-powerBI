# Item Performance Distribution

## 1. Project Overview

This Power BI Project (PBIP) contains an **Item Performance Distribution** report for analyzing retail item performance. It classifies items into performance bands using **Net Sales**, then lets users explore the distribution across product, company, and geographic dimensions and reporting periods.

The report helps users see how many items fall into each band, how sales are distributed across those bands, and which items changed bands over time. A hidden item drill-through page provides transaction-level context for investigating an individual item.

## 2. ABC Classification Methodology

### Business interpretation

The report uses a Pareto-style classification based on positive item Net Sales in the selected reporting period:

| Band | Intended interpretation |
|---|---|
| A | Items contributing the first 80% of cumulative positive Net Sales |
| B | Items contributing the next 15%, through 95% cumulative positive Net Sales |
| C | Items contributing the remaining positive Net Sales |
| D | Items with zero or negative Net Sales |

These are sales-contribution bands, not fixed percentages of the item count. The item percentages shown in the report are calculated separately.

### What the DAX does

The relevant measures are in `Report2.SemanticModel/definition/tables/_Measures.tmdl`:

1. **`Net Sales - Capped Period`** evaluates Net Sales for the selected year and quarter, but excludes dates after the latest successfully loaded batch date.
2. **`Item Net Sales`** uses that period value for each item and converts a blank result to zero.
3. **`Item Sales Rank`** ranks positive-sales items in descending Net Sales order, using a dense rank. Items with zero or negative sales are not ranked.
4. **`Previous Running Sales %`** sums the Net Sales of items with strictly greater sales than the current item, then divides by total positive Net Sales for the selected item set.
5. **`Performance Band`** assigns:
   - **D** when item Net Sales are zero or negative.
   - **A** when the previous cumulative share is below 80%.
   - **B** when it is below 95%.
   - **C** otherwise.

The classification uses the selected-item context (including report filters) and the selected reporting period. It effectively sorts by Net Sales, but the classification measure uses cumulative sales of strictly higher-selling items rather than the rank measure. Items tied at the same sales value therefore have the same previous cumulative share and are treated together.

Because a whole item is assigned based on its cumulative position before that item, the cumulative total can pass the 80% or 95% threshold after adding an item. The actual share contributed by each band can consequently differ from exactly 80%, 15%, and 5%.

## 3. Project Structure

| File or folder | Purpose |
|---|---|
| `Report2.pbip` | PBIP entry point. References the report artifact. |
| `Report2.Report/` | Report definition, pages, visual configurations, bookmarks, theme, and registered image resource. |
| `Report2.Report/definition.pbir` | Links the report to `Report2.SemanticModel`. |
| `Report2.Report/definition/pages/` | Page metadata and per-visual JSON definitions for all three pages. |
| `Report2.SemanticModel/` | Semantic model artifact and its definition. |
| `Report2.SemanticModel/definition/model.tmdl` | Model metadata and table references. |
| `Report2.SemanticModel/definition/relationships.tmdl` | Model relationships. |
| `Report2.SemanticModel/definition/tables/` | TMDL table, column, calculated-table, parameter, and measure definitions. |
| `Report2.SemanticModel/definition/tables/_Measures.tmdl` | DAX measures used by the report. |
| `Report2.SemanticModel/definition/cultures/en-US.tmdl` | Model culture metadata. |
| `Report2.SemanticModel/definition.pbism` | Semantic model project metadata. |
| `Report2.SemanticModel/diagramLayout.json` | Saved model diagram layout. |
| `Validation.md` | SQL-versus-Power-BI validation notes and results. |
| `Evidence/` | Existing screenshots referenced by the validation notes. |
| `.gitignore` | Project ignore rules. |

The model also contains generated local date-table definitions, a date-table template, `.pbi` local settings/cache files, and platform metadata. These are not the core business model and may be regenerated or vary by authoring environment.

## 4. Data Model

The model is an Import-mode semantic model with `FCT_SALES` as the transaction fact table. Sales measures are calculated from its Net Sales, sales amount, quantity, and discount columns.

### Main tables

| Table | Role and notable fields |
|---|---|
| `FCT_SALES` | Sales transaction lines: date, item, location, customer keys; quantity, sales amount, discount, Net Sales, transaction ID, and return flag. |
| `DIM_ITEM` | Item ID/name, size, color, class key, and a generated display name combining item name, size, and color. |
| `DIM_CLASS` | Class name/description and department key. |
| `DIM_DEPARTMENT` | Department name, department manager name, and company key. |
| `DIM_COMPANY` | Company name and type. |
| `DIM_LOCATION` | Location name/type and district key. |
| `DIM_DISTRICT` | District name/code and state key. |
| `DIM_STATE` | State name/code. |
| `DIM_CUSTOMER` | Customer name, email, and phone. The transaction detail visual uses customer name; email and phone are model columns but were not found in that visual. |
| `DIM_DAY` | Calendar dates and a week key. |
| `DIM_WEEK` | Week start/end dates and quarter key. |
| `DIM_QUARTER` | Quarter number/name, start/end dates, and year key. |
| `DIM_YEAR` | ISO year, fiscal-year label, and year start/end dates. |
| `C_BATCH_RECON` | Control/reconciliation data used by the latest-successful-load measure. |

### Relationship paths

The declared key paths form the following hierarchies:

- **Product:** `FCT_SALES.ITEM_KY` → `DIM_ITEM.ITEM_KY`; item `CLASS_KY` → `DIM_CLASS.CLASS_KY` → `DIM_DEPARTMENT.DEPARTMENT_KY` → `DIM_COMPANY.COMPANY_KY`.
- **Location:** `FCT_SALES.LOCATION_KY` → `DIM_LOCATION.LOCATION_KY`; location `DISTRICT_KY` → `DIM_DISTRICT.DISTRICT_KY` → `DIM_STATE.STATE_KY`.
- **Customer:** `FCT_SALES.CUSTOMER_KY` → `DIM_CUSTOMER.CUSTOMER_KY`.
- **Time:** `FCT_SALES.DAY_KY` → `DIM_DAY.DAY_KY` → `DIM_WEEK.WEEK_KY` → `DIM_QUARTER.QUARTER_KY` → `DIM_YEAR.YEAR_KY`.

These are dimension-key to fact/parent-key paths, so the intended shape is many fact/child rows to one dimension/parent row. The TMDL lists the core relationships as `AutoDetected` and does not explicitly serialize their cardinality or filter direction; verify those settings in Power BI Desktop if exact relationship properties are required. Separate auto date-table relationships also appear for date-like columns.

### Selectors and field parameters

`Year Selector` and `Quarter Selector` are calculated tables with no direct relationship to the model dimensions. Measures transfer their selected keys to the real date dimensions with `TREATAS`. This keeps period selection separate from normal date filtering.

The model also defines:

- **`Dimension Parameter`**: Total, Company, Department, Class, Size, Color, State, and District.
- **`Display Measure Parameter`**: item count or item percentage.
- **`Performance Band Selector`**: bands A–D.
- **`Universal Drill Parameter`**: dynamic hierarchy paths, including Company → Department → Class → Item, Department → Class → Item, Class → Item, and standalone Size, Color, State, and District; Total has no drill path.
- **`Item Drill Parameter`** and **`Matrix Column Selector`**: additional parameter tables for item-level and matrix display choices.
- **`P2 Band Movement Type`**: Item Name, Class, From Band, or To Band.

Most selectors are disconnected and are interpreted by DAX. `Drill Parameter Mapping` connects the master dimension selection to drill-parameter options. Its relationship to `Universal Drill Parameter` explicitly uses bidirectional filtering; the other parameter tables are not related to the sales model.

## 5. Important DAX Measures

Measures are stored in `_Measures.tmdl`. The most important logic is:

| Measure or measure family | What it calculates and why it matters |
|---|---|
| `Net Sales` | Sum of `FCT_SALES[NET_SALES]`; the base sales metric. |
| `Latest Successfully Loaded Sales Date` | Finds the greatest `C_BATCH_RECON[BATCH_ID]` for which all three required checks—`NET_SLS_WEEKLY`, `NET_SLS_BY_DATE`, and `NET_SLS_FCT_VS_POS`—have status `PASSED`. This acts as the reporting cutoff. |
| `Net Sales - Capped Period` | Applies disconnected Year/Quarter selections to the calendar and caps included dates at the latest successful batch date. Returns blank if that date cannot be found. |
| `PY Net Sales - Capped Period` | Calculates same-quarter prior-year Net Sales, aligned to the selected period's week and day progress. It is defined in the model; its use in a visible visual was not confirmed. |
| `Item Net Sales`, `Item Sales Rank`, `Running Net Sales`, `Running Sales %`, `Previous Running Sales %`, `Performance Band` | Calculate period sales per item, ranking/cumulative contribution, and the ABCD classification described above. |
| `Band Item Count`, `Band Item %`, `Total Band Percentage` | Count items in the selected band, divide by the selected total item count, and support total percentage display. The band percentage is an item-count share, not the band's share of Net Sales. |
| `Sales Mix %` | Calculates a selected band's Net Sales as a share of Net Sales across the selected item set. |
| `Units Mix %` | Calculates units sold by items in the selected band as a share of all units in the current selection. |
| `Discounted Net Sales`, `Discount Penetration %` | `Discounted Net Sales` sums Net Sales on fact rows where `DISCOUNT > 0`. Discount penetration divides that value for the selected band by that band's Net Sales; it is not the discount amount divided by sales. |
| `Net Sales - Selected Period`, `Item Transaction Rows - Capped Period` | Apply period selection to sales or count fact rows through the loaded-date cutoff. |
| `Band Table Value`, `Band Display`, `Dimension Sales Mix %` | Switch matrix values/format between counts, percentages, totals, and sales mix for selected dimensions. |
| `Page Title`, `Clustered Column Title`, `Matrix Title`, `P2 - Selected Quarter Title`, `P2 - Band Movement Title` | Build titles from the current display mode, dimension, or selected quarter/range. |
| `Show Dimension With Sales`, `P2 - Show Quarter` | Hide zero-sales dimension members and limit the quarter chart to the selected quarter and its three predecessors. |
| `P2 - Band Item Count`, `P2 - Band Item %`, `P2 - Band Chart Value` | Recalculate each quarter's item classification and display counts or percentages on the movement page. |
| `P2 - Selected Quarter Items`, `%Items`, `NetSales`, `UnitsMix%` | Provide selected-quarter band totals and contribution measures for the summary matrix. |
| `P2 - First Quarter Band`, `P2 - Last Quarter Band`, `P2 - Band Changed`, `P2 - Band Movement`, `From Band`, `To Band`, `Band Movement Display` | Reclassify items at the first and selected quarters of the four-quarter window, show changes only, and provide configurable item/class/from/to display fields. |
| `P3 - Total Net Sales`, `P3 - Transaction Count`, `P3 - Units Sold`, `P3 - Average Sales per Transaction` | Calculate capped-period item-detail KPIs; transaction count is a distinct count of transaction IDs. |
| `P3 - Band Movement Summary` | For a drill-through item, compares its first- and last-quarter bands in the selected four-quarter window and returns a movement such as A → B when they differ. |

## 6. Report Pages and Functionality

The actual page names are **Item Performance Distribution**, **Quarter Distribution Report**, and **Item Sales Detail**. The second and third names differ from the descriptive titles used in the task request.

### Page 1 – Item Performance Distribution

- Uses field parameters to group items dynamically by Total, Company, Department, Class, Size, Color, State, or District.
- A separate display parameter switches the band distribution between item counts and percentages.
- Includes a clustered column chart and a 100% stacked bar chart, plus a matrix. The matrix can also display sales mix; the 100% stacked bar chart includes Sales Mix % and Discount Penetration % measures.
- Chart and matrix titles are dynamic. The clustered chart uses the universal drill parameter, supporting the configured product hierarchies and standalone dimensions.
- Visible selectors include Year, Quarter, Company, Class, Location Type, State, dimension, and count/percentage display. The dimension choices additionally allow District analysis. A Department slicer was not confirmed; Department is available as a dynamic dimension.
- The page configuration declares a data-filter interaction from the clustered chart to the 100% stacked bar chart. Other interactions follow the saved visual configuration.

Together, the visuals let users compare item counts and contribution by band across the selected product or geographic breakdown. The report's field parameter hierarchy lets users move through relevant product levels where a hierarchy is configured.

### Page 2 – Performance Band Movement (actual page name: Quarter Distribution Report)

- Uses a selected year-quarter and a 100% stacked column chart to compare band composition for that quarter and up to the previous three quarters.
- Includes a selected-quarter matrix with band item count, item percentage, Net Sales, and Units Mix %.
- Includes a last-four-quarter matrix that uses the selected count/percentage display mode.
- The **Items That Moved Bands** analysis compares each item's classification in the first and selected quarters of the four-quarter window. Its display selector can show item name, class, from band, or to band.
- Visible filters/selectors include quarter, class, district, location type, display mode, and movement display type. A Department filter was not confirmed in the page visuals.
- The measures recalculate ABC bands separately for each quarter, so movements reflect changes in each item's relative Net Sales contribution, not only absolute sales changes.

This page helps users see whether the mix of items is shifting between bands and investigate the items whose band changed.

### Page 3 – Item Detail (actual page name: Item Sales Detail)

- This page is configured as a hidden drill-through page bound to `DIM_ITEM[ITEM_ID]`. Users can open it from a visual containing an item context by using Power BI's drill-through navigation.
- The item-information table contains item name, size, color, class name/description, and department name.
- KPI cards show selected-period Net Sales, transaction count, units sold, average sales per transaction, and band movement summary.
- A transaction-detail table includes transaction ID and line number, sales amount, units, discount, Net Sales, customer name, location type, and district.
- The report visual uses customer name, but the semantic model also contains customer email and phone columns. Those fields were not found in the detail visual.
- A department manager field exists in `DIM_DEPARTMENT`, but it was not found in the drill-through page visuals. It cannot be confirmed as displayed in this report.

The page provides item context and transaction evidence to investigate why an item's results or band changed. Access to customer-identifying data should be limited appropriately.

## 7. Time Intelligence and Reporting Periods

- The Year and Quarter selectors are disconnected calculated tables built from `DIM_YEAR` and `DIM_QUARTER`.
- On the distribution page, users select Year and Quarter separately. The quarter analysis page uses a combined Year Quarter selector.
- Measures transfer selector values to the real calendar hierarchy with `TREATAS`; the selectors themselves do not directly filter the fact table.
- **Latest Successfully Loaded Sales Date** is based on the latest `C_BATCH_RECON` batch ID passing all three required checks. It is not calculated as the maximum date found directly in `FCT_SALES`.
- Period measures exclude calendar dates after that cutoff. If no qualifying reconciliation batch is found, the capped measures return blank rather than treating an incomplete period as final.
- The movement page compares the selected quarter with the three prior quarter positions. The selected quarter is capped at the loaded date; prior full quarters are shown when their measures have data.
- The prior-year capped measure aligns the previous year's corresponding quarter to the same week/day progress, but its use on a visible report visual was not confirmed.

## 8. Key Business Features

- ABCD item classification based on positive Net Sales contribution, with zero/negative sales grouped in D.
- Dynamic dimension analysis and configured drill paths.
- Count and percentage distribution of items across bands.
- Quarterly band composition and four-quarter item movement analysis.
- Band-level Sales Mix % and Units Mix %.
- Discount penetration analysis based on Net Sales from fact rows with a positive discount.
- Item-level drill-through to selected-period and movement KPIs.
- Transaction-level investigation with customer name and sales/location context.

## 9. Data Source and Refresh Logic

The semantic model uses **Snowflake** through Power Query's Snowflake connector and is configured in **Import** mode. Its model partitions read the sales fact and dimensions from the warehouse's gold-layer tables; `C_BATCH_RECON` is read from the control/reconciliation layer.

The project files identify the source platform and schema/table paths, but this README intentionally omits the Snowflake host/account identifier and other connection details. No credentials are documented. The PBIP does not include the external ETL pipeline itself.

Successful refresh and reliable reporting depend on:

- A Snowflake connection with appropriate authentication and access to the required fact, dimension, and reconciliation tables.
- The warehouse/ETL process updating `C_BATCH_RECON` with the required check names and `PASSED` statuses.
- A successful semantic-model refresh after the underlying data is loaded.

## 10. Validation and Accuracy

`Validation.md` contains SQL comparisons with Power BI results for band counts and percentages, dimensions, band movement, drill-through, and detail-page measures. It marks the listed checks as passed and references existing screenshots in `Evidence/`.

The validation notes are supporting project documentation, not an automated test suite. At least one row needs review before relying on the pass status: **T34** lists SQL Band D count as 134 and Power BI as 143, while showing a zero difference and a passed status. The document therefore demonstrates validation work, but its statuses should not be treated as proof that every listed result agrees until inconsistencies are reconciled.

No separate automated validation runner or ETL pipeline implementation was found in the project folder.

## 11. How to Open the Project

1. Obtain the project folder, including `Report2.pbip`, `Report2.Report/`, and `Report2.SemanticModel/`.
2. Open `Report2.pbip` with a Power BI Desktop version that supports PBIP/TMDL projects.
3. In Power BI Desktop, configure or verify Snowflake authentication and confirm access to the required warehouse tables.
4. Refresh the semantic model. Check the `C_BATCH_RECON` data if period measures return blank or appear capped earlier than expected.
5. Navigate through **Item Performance Distribution** and **Quarter Distribution Report**. The **Item Sales Detail** page is hidden in normal view and is reached through item drill-through from a visual carrying the item identifier.

## 12. Important Notes and Dependencies

- Power BI Desktop with PBIP/TMDL support and the Snowflake connector is required to author or refresh this project.
- Refresh access to Snowflake and the necessary data permissions are external dependencies; the project does not package its data or credentials.
- The latest-date logic depends on the presence and spelling of three reconciliation check names and their passed statuses.
- Period selectors are disconnected and rely on the DAX measures to apply the selected period; changing model/report logic can affect many visuals.
- The report model contains customer name, email, and phone fields, although the drill-through transaction visual uses customer name only. Apply suitable access controls when distributing the report.
- The validation markdown contains at least one result/status inconsistency and should be corrected or independently rerun before being used as definitive sign-off.
- Exact minimum Power BI Desktop version, refresh schedule, and ETL operational details are not specified in the project files.
