# OmniSphere Retail Operations Dashboard (Power BI)

A Power BI capstone project that turns four messy retail exports (2024–2025) into a clean star schema and a one-page interactive sales dashboard.

![Sales dashboard](images/dashboard.png)

## Contents
1. [Business problem](#business-problem)
2. [Project structure](#project-structure)
3. [Data preparation](#1-data-preparation-power-query)
4. [Data model](#2-data-model)
5. [DAX](#3-dax)
6. [Dashboard design](#4-dashboard-design)
7. [Interactivity](#5-interactivity)
8. [Key findings](#6-key-findings)
9. [Publishing and sharing](#7-publishing-and-sharing)
10. [Challenges](#8-challenges-and-how-they-were-solved)
11. [How to open](#how-to-open)

## Business problem
OmniSphere Retail runs physical and online stores worldwide. Sales, customer, product and store data came from separate legacy systems, with duplicate rows, blank values, combined columns and no central model. Tracking revenue, profitability and store performance took slow, error-prone manual work.

## Project structure
```
OmniSphere Retail Operations(PowerBI_project)/
├── README.md
├── OmniSphere_Dark_Navy.json        # custom report theme
├── images/
│   ├── dashboard.png
│   └── star_schema.png
├── Data/
│   ├── raw_customers_data-csv-(working-link).csv
│   ├── raw_products_data-csv-(working-link).csv
│   ├── raw_sales_data-csv-(working-link).csv
│   └── raw_stores_data-csv-(working-link).csv
├── docs/
│   ├── Retail_Data_Architecture_Doc.pdf
│   └── Retail_Dashboard_Export.pdf
└── dashboard/
    └── Retail_Operations_Dashboard.pbix
```

## 1. Data preparation (Power Query)
The four CSV files were loaded in **Import mode**, the first row of each was promoted to headers, and the queries were renamed to `Sales`, `Customers`, `Products` and `Stores`.

| Table | Problem | Fix |
|---|---|---|
| Customers | Duplicate rows | Removed 8 duplicates (308 → 300 rows) |
| Stores | Blank `Region` values | Replaced with `Unknown` |
| Products | Name and SKU in one column | Split `ProductName_SKU` on the hyphen into `ProductName` and `SKU` |
| Products | `ListPrice` stored as text | Fixed decimal (currency) |
| Sales | `Quantity` stored as text | Whole number |
| Sales | `UnitPrice`, `UnitCost` stored as text | Fixed decimal (currency) |
| Sales | `OrderDate` stored as text | Date |

## 2. Data model
![Star schema](images/star_schema.png)

`Sales` is the fact table. All relationships are one-to-many with a single filter direction.

| Dimension | Key | Sales column |
|---|---|---|
| Customers | `CustomerID` | `CustomerID` |
| Products | `ProductID` | `ProductID` |
| Stores | `StoreID` | `StoreID` |
| Date | `Date` | `OrderDate` |

The `Date` table covers 2024–2025 and is marked as the date table, so time intelligence works.

## 3. DAX

### Date table and columns
```DAX
Date = CALENDAR(DATE(2024,1,1), DATE(2025,12,31))
Month Sort = YEAR('Date'[Date]) * 100 + MONTH('Date'[Date])
Month Name = FORMAT('Date'[Date], "MMM yyyy")
```
`Month Name` is sorted by `Month Sort` so months appear in time order instead of alphabetically.

### Calculated column
```DAX
Line Total = Sales[Quantity] * Sales[UnitPrice]
```
It is a column because it needs row context: each order line multiplies its own quantity and price.

### Measures
```DAX
Total Revenue = SUM(Sales[Line Total])

Total Profit = [Total Revenue] - SUMX(Sales, Sales[Quantity] * Sales[UnitCost])

Profit Margin % = DIVIDE([Total Profit], [Total Revenue])

High Value Revenue = CALCULATE([Total Revenue], Sales[Quantity] > 10)

YTD Revenue = CALCULATE([Total Revenue], DATESYTD('Date'[Date]))

Avg Revenue per Store = DIVIDE([Total Revenue], COUNT(Stores[StoreID]))
```
Revenue and profit are formatted as currency and margin as a percentage.

## 4. Dashboard design
One page, **Sales Overview**, with a custom dark navy theme.

| Visual | What it answers |
|---|---|
| KPI cards | Revenue, profit, margin and high value revenue |
| Line chart | How monthly and year-to-date revenue changed |
| Column chart by region | Which store regions bring the most revenue |
| Matrix | Revenue, profit and margin by category and product |
| Column chart by country | Top 5 customer countries by revenue |

Chart titles state the finding. Titles marked **(all data)** describe unfiltered company totals.

## 5. Interactivity
- **Region slicer.**
- **Drill-down** in the matrix: Category → ProductName → SKU.
- **Custom tooltip page** (hidden) on the region chart: revenue, profit, margin, number of stores and average revenue per store.
- **Two bookmarks** with buttons: *All regions* and *MEA Focus*.

## 6. Key findings

### Overall
| Total revenue | Total profit | Profit margin | High value revenue |
|---|---|---|---|
| $1,934,575 | $845,840 | 43.72% | $215.24K |

Revenue grew from $749,215 in 2024 to $1,185,360 in 2025 (**+$436K, about 58%**).

### Store regions
| Region | Revenue (approx.) | Stores | Per store (approx.) |
|---|---|---|---|
| Europe | $515K | 5 | $103K |
| North America | $491K | 4 | $123K |
| Asia Pacific | $376K | 4 | $94K |
| Middle East & Africa | $278K | 4 | $70K |
| Unknown | $274K | 3 | $91K |

Europe leads in total, but North America earns the most per store.

### Categories
| Category | Revenue | Profit | Margin |
|---|---|---|---|
| Computers | $940,985 | $409,383 | 43.51% |
| Displays | $467,138 | $204,947 | 43.87% |
| Networking | $208,146 | $96,310 | 46.27% |
| Audio | $204,946 | $87,459 | 42.67% |
| Accessories | $113,360 | $47,741 | 42.11% |

### Top 5 customer countries
Spain, France, Saudi Arabia, India and Egypt bring about **47%** of revenue.

## 7. Publishing and sharing
The report is published to Power BI Service: [open the report](https://app.powerbi.com/groups/me/reports/ad808ba1-0de1-42b8-a569-80d6cb70464a). It sits in My workspace, so access is restricted.

Proposed rollout for regional directors: a shared workspace with Viewer access, a published app, daily scheduled refresh, and a data gateway if the source stays local or on-premises.

## 8. Challenges and how they were solved
| Challenge | Solution |
|---|---|
| Months sorted alphabetically | Added a `Month Sort` column |
| Bookmarks worked but buttons with their own text did not respond | Turned the button text off and placed a transparent button over a text label |

## How to open
1. Open `dashboard/Retail_Operations_Dashboard.pbix` in Power BI Desktop.
2. To refresh, go to **Transform data → Data source settings** and point each source to the files in `Data/`.
3. In Desktop, use **Ctrl + Click** on the bookmark buttons.
4. To reuse the theme, go to **View → Themes → Browse for themes** and pick `OmniSphere_Dark_Navy.json`.

## Tools
Power BI Desktop, Power Query, DAX, Power BI Service.
