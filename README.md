# Blinkit Sales Analytics Dashboard | Power BI

An interactive business intelligence dashboard built with **Microsoft Power BI** to explore grocery item sales and outlet performance using the BlinkIT Grocery dataset.

## Dashboard Preview

![Blinkit Power BI Dashboard](Screenshots/dashboard_overview.png)

## Business Objective

Analyze grocery item sales across product categories, fat-content groups, outlet types, outlet sizes, outlet location tiers, and outlet establishment years. The dashboard is designed to help users explore sales patterns and compare outlet performance through KPI cards, charts, a summary table, and slicers.

## Dataset

The original Blinkit Grocery dataset is provided in Excel format, along with a CSV version for convenient browser-based preview.

- **[View Dataset on GitHub (CSV)](Dataset/BlinkIT_Grocery_Data.csv)**
- **[Download Original Excel Dataset](Dataset/BlinkIT_Grocery_Data.xlsx)**

The dataset contains 8,523 records and 12 columns covering product details, sales, ratings, and outlet information.

- **File:** `Dataset/BlinkIT_Grocery_Data.xlsx`
- **Worksheet:** `BlinkIT Grocery Data`
- **Rows:** 8,523
- **Columns:** 12
- **Distinct item identifiers:** 1,559
- **Distinct outlet identifiers:** 10
- **Missing values:** `Item Weight` contains 1,463 missing values; the other 11 columns have no missing values in the supplied workbook.

### Fields

| Column | Description |
|---|---|
| Item Fat Content | Fat-content category of the item |
| Item Identifier | Unique item code |
| Item Type | Grocery product category |
| Outlet Establishment Year | Year the outlet was established |
| Outlet Identifier | Outlet code |
| Outlet Location Type | Outlet location tier |
| Outlet Size | Outlet size category |
| Outlet Type | Outlet format |
| Item Visibility | Visibility measure for the item |
| Item Weight | Item weight; some values are missing |
| Sales | Sales value recorded for the item |
| Rating | Item rating |

## Tools and Technologies

- Microsoft Power BI Desktop
- Power Query for data inspection and transformation
- DAX for measures and KPI calculations
- Microsoft Excel (`.xlsx`) as the supplied data source

No Python package installation is required to open or interact with the Power BI report. Install Power BI Desktop and keep the Excel dataset available at the path used by the report, or update the data-source path after downloading the repository.

## Dashboard Components

The supplied dashboard screenshot shows:

- KPI cards for Total Sales, Average Sales, Number of Items, and Average Rating
- Outlet Establishment analysis
- Fat Content analysis
- Item Type comparison
- Outlet Size distribution
- Outlet Location comparison
- Outlet Type performance table
- Filter panel for Outlet Location Type, Outlet Size, and Item Type

## Data Checks and Observations

The following figures were calculated directly from the supplied Excel workbook (not inferred from the dashboard screenshot):

| Check | Result |
|---|---:|
| Number of records | 8,523 |
| Sum of `Sales` | 1,201,681.49 |
| Average of `Sales` | 140.99 |
| Average of `Rating` | 3.97 |
| Missing `Item Weight` values | 1,463 |
| Distinct item identifiers | 1,559 |
| Distinct outlet identifiers | 10 |

The supplied `Item Fat Content` column contains five text labels: `Low Fat`, `Regular`, `LF`, `reg`, and `low fat`. Consider standardizing equivalent labels in Power Query if that transformation is part of your report; document the change accurately.

**Validation note:** The screenshot displays a Total Sales card as `120.17M` and an Average Rating card as `3.92`. These do not exactly match the direct raw-column calculations above (Sales sum `1,201,681.49`; Rating average `3.97`). Before publishing, verify the DAX measures, aggregation context, and visual number formatting in Power BI. Do not copy dashboard KPI values into written findings until they are reconciled.

## Repository Structure

```text
Blinkit-Sales-Analytics-PowerBI/
├── Dataset/
│   └── BlinkIT_Grocery_Data.xlsx
├── PowerBI/
│   └── Add your actual .pbix file here
├── Screenshots/
│   └── dashboard_overview.png
├── Documentation/
│   ├── Data_Dictionary.md
│   └── Business_Insights.md
├── README.md
└── .gitignore
```

## How to Run

1. Download or clone this repository.
2. Install and open Microsoft Power BI Desktop.
3. Open the `.pbix` file from the `PowerBI/` folder (after you add your report file).
4. If Power BI asks for the source file, browse to `Dataset/BlinkIT_Grocery_Data.xlsx` and apply the change.
5. Refresh the data.
6. Use the report filters and visuals to explore the dashboard.

## Future Improvements

- Add screenshots of each report page at readable resolution.
- Document the exact DAX measures used in the report.
- Add a data model / relationship view screenshot if the model contains relationships.
- Add a short explanation of each Power Query cleaning step.
- Reconcile the displayed KPI values with the source data and document verified findings.

## Developed by

**Kuchi Abhinaya**
<p align="center">
  <a href="https://abhinayakuchi-source.github.io/kuchi-abhinaya-portfolio/" target="_blank">
    <img src="https://img.shields.io/badge/🌐_PORTFOLIO-Visit_My_Website-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio"/>
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/abhinaya-kuchi/" target="_blank">
    <img src="https://img.shields.io/badge/LINKEDIN-Connect_With_Me-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  &nbsp;
  <a href="https://github.com/abhinayakuchi-source" target="_blank">
    <img src="https://img.shields.io/badge/GITHUB-Explore_My_Projects-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub"/>
  </a>
</p>

A Data Analytics portfolio project demonstrating data exploration, business intelligence reporting, and interactive dashboard development using Power BI.
