# BI & Excel Analytics Portfolio

A curated portfolio of interactive **Power BI** and **Microsoft Excel** business intelligence dashboards demonstrating star-schema data modeling, DAX measures and visual calculations, Power Pivot KPI modeling, PivotTables, and executive sales reporting.

## Repository Structure

```text
bi-and-excel-analytics-portfolio/
├── powerbi/
│   └── retail_sales_dashboard.pbix
├── excel/
│   └── sales_kpi_dashboard.xlsx
├── screenshots/
│   ├── table_data.png
│   ├── PowerBI_dasboard.png
│   ├── KPI-applied.png
│   └── regionwise_data_chart.png
└── README.md
```

---

## 1. Power BI — Retail Sales & Executive Analytics (`powerbi/retail_sales_dashboard.pbix`)

### Pages 1 & 2: Regional Slicers, Time Intelligence & Dynamic Metric Picker
![Power BI Pages 1 and 2 — Regional Overview, DAX Time Intelligence, Field Parameter Picker, and Running Sum](screenshots/table_data.png)

### Page 3: Forecast Trend, Decomposition Tree & Key Influencers AI Visuals
![Power BI Page 3 — Product Breakdown, Monthly Forecast Line, Decomposition Tree, and Key Influencers](screenshots/PowerBI_dasboard.png)

### Data Model & Architecture
- **Star Schema:** `Fact_Sales` joined to `Dim_Customers`, `Dim_Products`, and `Dim_Date` (with `Year Hierarchy`: Year → Quarter → Month → Day).
- **Dynamic Field Parameters:** `Metric picker` and `Metric picker sum` parameter tables allowing dynamic toggling between `sum of quantity` (`592` total units) and `Total Sales` (`₹ 5,45,228.61`).

### Report Pages, Visuals & Verified Metrics
1. **Page 1 — Regional & Product Performance Overview (Right Panel in `table_data.png`):**
   - **Interactive `Region` Slicer:** Filtering to `East` updates the `Total Sales` KPI card to **`₹ 266.02K`** (matching the `sales of east region` card at **`266.02K`**), alongside a `filter` KPI card (`176K`).
   - **Regional & Product Matrices:** `Region Grouping` (`Zone 3`) matrix displaying `Sum of Totalsales` (`2,66,023.95`), `unique customer` (`10`), and `Total Sales`, plus a product matrix tracking `First High Value Sale` (`High`) across Laptop, Monitor, Mouse, Smartphone, and Tablet.
2. **Page 2 — DAX Time Intelligence & Visual Calculations (Left Panel in `table_data.png`):**
   - **Time-Intelligence Matrix:** Compares `Total Sales`, `Last Year Sales`, `MTD sales with filter`, and `sales margin` across `2023` (`₹ 2,80,637.96` sales, `56,127.59` margin) and `2024` (`₹ 2,64,590.65` sales, `₹ 2,80,637.96` prior-year sales, `52,918.13` margin; grand total **`₹ 5,45,228.61`** sales and **`1,09,045.72`** margin).
   - **DAX Visual Calculation (`RUNNINGSUM`):** Computes cumulative `Running sum` across products from Laptop (`74,678.50`) through Tablet (`5,45,228.61`).
   - **Dynamic Metric Switcher:** `Metric picker sum` slicer controlling a parameterized product table (`592` total quantity, `₹ 5,45,228.61` total sales).
3. **Page 3 — Forecasting & AI Root-Cause Analytics (`PowerBI_dasboard.png`):**
   - **Product Share & Category Mix:** `Count of Category by ProductName` pie chart, `Total Sales by ProductName` bar chart, and product revenue pie chart led by Mouse (`₹ 185.87K` / `34.09%`), Monitor (`₹ 141.75K` / `26%`), Smartphone (`₹ 94.70K` / `17.37%`), Laptop (`₹ 74.68K` / `13.7%`), and Tablet (`₹ 48.23K` / `8.85%`).
   - **Time-Series Forecast:** `Sum of Totalsales by Month` line chart with an analytical forecast confidence band extending beyond Month 12.
   - **Decomposition Tree:** Interactive drill-down of `Sum of Totalsales` (`5,45,228.61`) across `Year → Quarter → Month → Day`.
   - **Key Influencers & Top Segments:** Left visual identifies `Sum of UnitPrice` increases (`417.87`) driving an average `1.18K` increase in `Totalsales` (with scatter regression plot); right visual isolates `Top segments` when `Totalsales` is `Low` (`Segment 1`: average `789.3`, population count `49`).

---

## 2. Excel — Sales & KPI Analytics Dashboard (`excel/sales_kpi_dashboard.xlsx`)

### Power Pivot KPI Status Tracking (`kpi-visual` Sheet)
![Excel Power Pivot KPI Status — Daily totalsale, Target Achievement %, and Traffic-Light Status Indicators](screenshots/KPI-applied.png)

### Regional Sales PivotTable & PivotChart (`Sheet5`)
![Excel Regional Sales PivotTable and Column Chart — East, North, South, and West Sales](screenshots/regionwise_data_chart.png)

### Workbook Architecture
- **11 Worksheets** including `Dashboard`, `combo chart`, `kpi-visual`, and supporting Pivot/model sheets.
- **9 PivotTables** and **9 Charts** backed by an embedded **Power Pivot Data Model** (`KPI_Data`), with **2 Slicers** and **2 Timelines** across Regions (`East`, `North`, `South`, `West`), Product Categories (`Electronics`, `Books`, `Furniture`, `Clothing`, `Food`), and Quarters (`2023Q1`–`2024Q1`).

### Tracked KPIs & Verified Figures
- **Power Pivot KPIs (`KPI-applied.png`):** Daily `totalsale` (in `₹`), `Sum of Target achivement` (%), and traffic-light `totalsale Status` indicators (green, yellow, red circles) evaluated against the Power Pivot `totalsale` KPI (`Value`, `Goal`, `Status`).
- **Regional Sales, Revenue & Profit Summary (Verified from `regionwise_data_chart.png` and Workbook):**

| Region | Sum of Sales / Revenue | Total Profit |
| --- | ---: | ---: |
| East | ₹ 1,86,135.00 | 152,630.70 |
| South | ₹ 1,47,334.00 | 120,813.88 |
| North | ₹ 1,42,258.00 | 116,651.56 |
| West | ₹ 1,29,812.00 | 106,445.84 |
| **Grand Total** | **₹ 6,05,539.00** | **496,541.98** |

- **Insight:** **East** leads all regions in both sales/revenue (`₹ 1,86,135.00`, ~30.7% of total) and profit (`152,630.70`), ahead of **South** (`₹ 1,47,334.00`), **North** (`₹ 1,42,258.00`), and **West** (`₹ 1,29,812.00`).
