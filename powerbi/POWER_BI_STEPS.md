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
1. Go to **Table view** (the grid icon on the left sidebar).
2. On the **Home** or **Table tools** ribbon, click **New table**.
3. Paste the `DateTable` formula from `powerbi/dax_measures.txt` and press **Enter**:
   ```dax
   DateTable = CALENDAR(DATE(2024, 1, 1), DATE(2025, 12, 31))
   ```
4. With `DateTable` selected, click **New column** three times to add:
   - `Year = YEAR(DateTable[Date])`
   - `Month Name = FORMAT(DateTable[Date], "MMMM")`
   - `Month Number = MONTH(DateTable[Date])`
5. **Sort Month Name chronologically:**
   - Click the `Month Name` column header.
   - On the **Column tools** ribbon, click **Sort by column → Month Number**.
6. **Mark as Date Table:**
   - On the **Table tools** ribbon, click **Mark as date table → Mark as date table**.
   - Select **`Date`** as the date column and click **OK**.
7. **Create the Relationship:**
   - Go to **Model view** (the diagram icon on the left sidebar).
   - Drag **`DateTable[Date]`** and drop it onto **`Sales[OrderDate]`**.
   - Confirm it creates a **One-to-Many (`1:*`)** relationship.

---

## Step 3: Add the DAX Measures (~3 mins)
1. Switch to **Report view** (the bar-chart icon on the left sidebar).
2. In the **Data** pane on the right, right-click **`Sales`** → **New measure**.
3. Copy and paste each of the 6 measures from `powerbi/dax_measures.txt` one by one:
   - `Total Revenue` → Format as **Currency ($)**, 0 decimals.
   - `Total Units` → Format as **Whole number** with comma separator.
   - `Total Orders` → Format as **Whole number** with comma separator.
   - `Avg Order Value` → Format as **Currency ($)**, 0 decimals.
   - `Revenue Last Year` → Format as **Currency ($)**, 0 decimals.
   - `YoY Growth %` → Format as **Percentage (%)**, 1 decimal.

---

## Step 4: Build the One-Page Dashboard (~5 mins)
Arrange all visuals cleanly on a single page:

### Top Row: 4 KPI Cards
1. Click an empty spot on the canvas → select **Card** in the **Visualizations** pane.
2. Drag **`Total Revenue`** into **Fields**.
3. Repeat to create 3 more cards side by side:
   - **`Total Orders`**
   - **`Avg Order Value`**
   - **`YoY Growth %`**

### Left/Middle: Sales Trend (Line Chart)
1. Click **Line chart**.
2. **X-axis:** `DateTable[Year]` and `DateTable[Month Name]` (expand down to Month level using the forked "Expand all down one level" icon in the chart header).
3. **Y-axis:** `Total Revenue`.

### Middle Right: Revenue by Category (Bar Chart)
1. Click **Stacked bar chart** (or Clustered bar chart).
2. **Y-axis:** `Sales[Category]`.
3. **X-axis:** `Total Revenue`.

### Bottom Left: Top 5 Products by Revenue (Bar Chart + Top N Filter)
1. Click **Clustered bar chart**.
2. **Y-axis:** `Sales[Product]`.
3. **X-axis:** `Total Revenue`.
4. Open the **Filters** pane → expand **`Product`** → set **Filter type** to **Top N** → Show items: **Top `5`** → drag **`Total Revenue`** into **By value** → click **Apply filter**.

### Bottom Right: Revenue by Region (Donut Chart)
1. Click **Donut chart**.
2. **Legend:** `Sales[Region]`.
3. **Values:** `Total Revenue`.

### Top or Left Panel: 3 Interactive Slicers
1. Add a **Slicer** visual for **`DateTable[Year]`** (set Slicer settings → Style: **Tile** or **Dropdown**).
2. Add a **Slicer** visual for **`Sales[Region]`**.
3. Add a **Slicer** visual for **`Sales[Category]`**.

---

## Step 5: Simple Formatting Tips (~2 mins)
1. **Add a Title:** Insert → **Text box** at the top: **`Revenue Insights Dashboard (2024–2025)`** (Bold, 20pt, dark navy).
2. **Pick One Colour Theme:** Go to **View** ribbon → **Themes** → choose a clean built-in theme (e.g., **Executive** or **Tidal**).
3. **Clean Look:** Turn off unnecessary backgrounds or add a subtle border/shadow (**Format visual → General → Effects → Visual border / Shadow**) so each card and chart looks neat.

---

## Step 6: Save & Export for GitHub
1. Press **Ctrl + S** and save the file as `powerbi/Revenue_Insights_Dashboard.pbix`.
2. Take a full-screen screenshot of the finished dashboard (e.g., `Windows + Shift + S`) and save it as `dashboard_screenshot.png` in the project root so you can display it in `README.md`.
