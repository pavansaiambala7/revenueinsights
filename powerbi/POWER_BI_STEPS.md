# Power BI Desktop: Step-by-Step Build Guide (~15 Minutes)

Follow these exact clicks in **Power BI Desktop** to build the **Revenue Insights Dashboard** from `data/sales_data.xlsx`.

---

## Step 1: Load the Excel Data (~2 mins)
1. Open **Power BI Desktop** and close the welcome pop-up.
2. On the **Home** ribbon, click **Excel workbook** (or **Get data → Excel workbook**).
3. Browse to `revenue-insights-dashboard/data/sales_data.xlsx` and click **Open**.
4. In the **Navigator** window, check the box next to **`SalesTable`** (the blue table icon).
   - *Tip:* Load `SalesTable` (not the `Monthly_Summary`, `Forecast`, or `Insights` sheets, because Power BI will calculate those dynamically).
5. Click **Load**.
6. *(Optional)* In the **Data** pane on the right, rename `SalesTable` to **`Sales`** by right-clicking it → **Rename** so the table name matches `dax_measures.txt`.

---

## Step 2: Create & Connect the Date Table (~3 mins)
