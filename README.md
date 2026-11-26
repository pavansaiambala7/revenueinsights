# Revenue Insights Dashboard

An end-to-end **Excel + Power BI** analytics project built for a small electronics store covering **Jan 2024 – Dec 2025**. It tracks revenue performance, seasonal buying patterns, product/regional mix, and a 6-month revenue forecast.

---

## Tech Stack
- **Microsoft Excel:** Data structuring (`SalesTable`), dynamic aggregations (`SUMIFS`, `COUNTIFS`), seasonal indexing, linear forecasting (`FORECAST.LINEAR`), and charts.
- **Power BI Desktop:** Star-schema Date table (`CALENDAR`), DAX KPI measures (`SAMEPERIODLASTYEAR`, `DIVIDE`, `DISTINCTCOUNT`), and an interactive one-page dashboard.

---

## Dataset Description
- **File:** `data/sales_data.xlsx`
- **Rows:** 600 orders (`Jan 2024 – Dec 2025`, 24 months)
- **Columns:** `OrderID`, `OrderDate`, `Region`, `Category`, `Product`, `Units`, `UnitPrice`, `Revenue` (`=Units*UnitPrice`)
- **Categories & Products (9 total):**
  - **Laptops:** ProBook 14 Laptop, UltraSlim 15 Laptop, WorkStation 16 Laptop
  - **Mobiles:** Nova X Smartphone, PixelMax 5G, LitePhone S
  - **Accessories:** Wireless Earbuds, USB-C Fast Charger, Laptop Backpack
- **Regions:** North, South, East, West
- **Excel Sheets:**
  - `Sales`: Raw transaction table formatted as `SalesTable`.
  - `Monthly_Summary`: Monthly revenue, order count, Seasonal Index, and trend chart.
  - `Forecast`: 6-month revenue projection (Jan–Jun 2026) using `FORECAST.LINEAR`.
  - `Insights`: Formula-driven summary of key business findings.

---

## Dashboard Features (Power BI)
- **4 KPI Cards:** Total Revenue, Total Orders, Avg Order Value, YoY Growth %
- **Sales Trend Line Chart:** Monthly revenue across 2024 and 2025
- **Category Performance Bar Chart:** Revenue breakdown by Laptops, Mobiles, and Accessories
- **Top 5 Products Bar Chart:** Filtered dynamically using Power BI's **Top N** filter
- **Regional Share Donut Chart:** Revenue distribution across North, South, East, and West
- **Interactive Slicers:** Filter the entire dashboard by **Year**, **Region**, and **Category**

---

## Key Insights
- **Annual Growth:** Total revenue grew **11.8% YoY**, rising from **$261,570** in 2024 to **$292,330** in 2025 (**$553,900** overall across 600 orders).
- **Clear Seasonality:** Revenue peaks during the **Oct–Dec** festive season (highest in **Dec 2025** at **$47,785**) and dips in **Feb–Mar** (lowest in **Mar 2024** at **$10,960**).
- **Top Category:** **Laptops** generated **$317,850** (**57.4%** of total revenue), driven by higher unit prices.
- **Top Region:** **West** is the strongest region, contributing **$212,065** (**38.3%** of total revenue).

---

## Dashboard Preview
![Revenue Insights Dashboard](dashboard_screenshot.png)

---

## Project Structure
```text
revenue-insights-dashboard/
├── data/
│   └── sales_data.xlsx
├── powerbi/
│   ├── dax_measures.txt
│   └── POWER_BI_STEPS.md
└── README.md
```
