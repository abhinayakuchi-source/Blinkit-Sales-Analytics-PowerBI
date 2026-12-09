# Business Insights and Validation Notes

This document separates calculations from the supplied Excel source from interpretations of the dashboard screenshot.

## Source-data calculations

Calculated directly from `Dataset/BlinkIT_Grocery_Data.xlsx`:

- Records: **8,523**
- Sum of `Sales`: **1,201,681.49**
- Average `Sales`: **140.99**
- Average `Rating`: **3.97**
- Distinct item identifiers: **1,559**
- Distinct outlet identifiers: **10**
- Missing `Item Weight` values: **1,463**

## Sales by outlet type

| Outlet Type | Sum of Sales |
|---|---:|
| Supermarket Type1 | 787,549.89 |
| Grocery Store | 151,939.15 |
| Supermarket Type2 | 131,477.78 |
| Supermarket Type3 | 130,714.67 |

## Sales by outlet location tier

| Outlet Location Type | Sum of Sales |
|---|---:|
| Tier 3 | 472,133.03 |
| Tier 2 | 393,150.65 |
| Tier 1 | 336,397.81 |

## Dashboard screenshot observations

The screenshot includes KPI cards, outlet establishment trend, fat-content and item-type visuals, outlet size and location visuals, an outlet-type table, and slicers. These are descriptions of visible report elements, not additional calculated findings.

## Validation required before publishing

The screenshot's Total Sales KPI appears as `120.17M`, while the direct sum of the source `Sales` column is `1,201,681.49`. The screenshot's Average Rating KPI appears as `3.92`, while the direct mean of the source `Rating` column is approximately `3.97`.

Check the DAX measures, filter context, and display units/formatting in Power BI. Use the final verified measure definitions and values in any public project summary.

## Interpretation

The outlet-type and location-tier tables show how the source `Sales` values are distributed across those categories. Avoid describing these as profit, revenue growth, or customer behavior unless those metrics are explicitly defined and supported by the data.
