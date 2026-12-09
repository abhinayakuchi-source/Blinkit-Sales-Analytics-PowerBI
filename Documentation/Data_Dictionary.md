# Data Dictionary

Source workbook: `Dataset/BlinkIT_Grocery_Data.xlsx`  
Worksheet: `BlinkIT Grocery Data`

| Column | Data type in workbook | Meaning |
|---|---|---|
| Item Fat Content | Text | Fat-content label |
| Item Identifier | Text | Item code |
| Item Type | Text | Product category |
| Outlet Establishment Year | Whole number | Outlet establishment year |
| Outlet Identifier | Text | Outlet code |
| Outlet Location Type | Text | Location tier |
| Outlet Size | Text | Outlet size |
| Outlet Type | Text | Outlet format |
| Item Visibility | Decimal | Item visibility value |
| Item Weight | Decimal | Item weight; includes missing values |
| Sales | Decimal | Sales value |
| Rating | Decimal | Rating value |

## Data quality notes

- Workbook contains 8,523 rows and 12 columns.
- `Item Weight` has 1,463 missing values.
- `Item Fat Content` contains five distinct labels: `Low Fat`, `Regular`, `LF`, `reg`, and `low fat`.
- No missing values were found in the other columns in the supplied workbook.

These notes describe the source workbook. If you cleaned or transformed fields in Power Query, document the actual applied steps separately.
