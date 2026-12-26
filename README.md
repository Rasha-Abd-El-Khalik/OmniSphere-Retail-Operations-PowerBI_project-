# OmniSphere Retail Operations Dashboard (Power BI)

A Power BI solution that turns four messy retail exports (2024–2025) into a clean star schema and a one-page interactive sales dashboard.

## Project structure

```
OmniSphere Retail Operations(PowerBI_project)/
├── README.md
├── OmniSphere_Dark_Navy.json        # custom report theme
├── Data/
│   ├── raw_customers_data-csv-(working-link).csv
│   ├── raw_products_data-csv-(working-link).csv
│   ├── raw_sales_data-csv-(working-link).csv
│   └── raw_stores_data-csv-(working-link).csv
├── Docs/
│   ├── Retail_Data_Architecture_Doc.pdf
│   └── Retail_Dashboard_Export.pdf
└── Dashboard/
    └── Retail_Operations_Dashboard.pbix
```

## Business problem

Regional exports came from separate legacy systems with duplicate rows, blank values, combined columns and no central data model, so revenue, profitability and store performance were hard to track.

## Data preparation (Power Query)

- Promoted the first row to headers in all four tables.
- Customers: removed 8 duplicate rows (308 → 300).
- Stores: replaced blank Region values with `Unknown`.
- Products: split `ProductName_SKU` into `ProductName` and `SKU`.
- Set data types: dates, whole numbers and fixed decimal currency.

## Data model

Star schema with `Sales` as the fact table and `Customers`, `Products`, `Stores` and `Date` as dimensions. All relationships are one-to-many and single direction. `Date` is marked as the date table.

## DAX

| Name                  | Purpose                                     |
| --------------------- | ------------------------------------------- |
| Line Total (column)   | Quantity × UnitPrice per order line         |
| Total Revenue         | Sum of Line Total                           |
| Total Profit          | Revenue minus cost of goods                 |
| Profit Margin %       | Profit ÷ Revenue                            |
| High Value Revenue    | Revenue from lines with Quantity > 10       |
| YTD Revenue           | Running total within each year              |
| Avg Revenue per Store | Average store revenue, shown in the tooltip |

Full formulas are in the architecture document.

## Dashboard features

- KPI cards: revenue, profit, margin and high value revenue.
- Monthly revenue and YTD line chart.
- Revenue by store region, with a custom tooltip page.
- Matrix with drill-down: Category → ProductName → SKU (with revenue, profit and margin).
- Top 5 customer countries by revenue.
- Region slicer and two bookmarks: All regions and MEA focus.
- Custom dark navy theme.

## Key findings

- Total revenue $1.93M, profit $845.84K, margin 43.72%.
- Revenue grew about 58% in 2025 compared with 2024 (+$436K).
- Europe and North America bring just over half of revenue.
- Computers bring about 49% of revenue; Networking has the best margin (46.3%).
- The top 5 customer countries bring about 47% of revenue.

## How to open

1. Open `dashboard/Retail_Operations_Dashboard.pbix` in Power BI Desktop.
2. To refresh the data, go to Transform data → Data source settings and point each source to the files in `Data/`.
3. In Desktop, use Ctrl + Click on the bookmark buttons.

Note: each button is a transparent button over a text label, because buttons with their own text did not respond during testing.

## Published report

[Open in Power BI Service](https://app.powerbi.com/groups/me/reports/ad808ba1-0de1-42b8-a569-80d6cb70464a) (in My workspace, so access is restricted).

## Tools

Power BI Desktop, Power Query, DAX, Power BI Service.
