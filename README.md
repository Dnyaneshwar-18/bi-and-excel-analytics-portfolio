# BI & Excel Analytics Portfolio

A curated portfolio of interactive **Power BI** and **Microsoft Excel** business intelligence dashboards demonstrating star-schema data modeling, DAX measures and visual calculations, Power Pivot modeling, PivotTables, and executive KPI reporting.

## Repository Structure

```text
bi-and-excel-analytics-portfolio/
├── powerbi/
│   └── retail_sales_dashboard.pbix
├── excel/
│   └── sales_kpi_dashboard.xlsx
├── screenshots/
│   └── .gitkeep
└── README.md
```

---

## 1. Power BI — Retail Sales & Executive Analytics (`powerbi/retail_sales_dashboard.pbix`)

![Preview](screenshots/powerbi_page1_overview.png)
![Preview](screenshots/powerbi_page2_time_and_metrics.png)
![Preview](screenshots/powerbi_page3_ai_decomposition.png)

### Data Model & Architecture
- **Star Schema:** `Fact_Sales` joined to `Dim_Customers`, `Dim_Products`, and `Dim_Date` (including a `Year Hierarchy`: Year → Quarter → Month → Day).
- **Dynamic Field Parameters:** `Metric picker` and `Metric picker sum` parameter tables enabling users to toggle report tables dynamically between `Total Sales` and `sum of quantity`.

### Report Pages, Visuals & DAX Logic
1. **Page 1 — Regional & Product Performance Overview:**
   - **KPI Cards:** `Total Sales`, `sales of east region`, and `filter`.
   - **Interactive Filtering:** `Region` slicer (`Dim_Customers[Region]`).
   - **Matrix / PivotTables:** Regional drill-down (`Region Grouping` → `ProductName`) showing `Sum of Totalsales`, `unique customer`, and `Total Sales`; product-level transaction view (`ProductName` → `SaleID`) tracking `High Value Sale`.
2. **Page 2 — Time Intelligence & Dynamic Metrics:**
   - **Date Hierarchy Matrix:** Drillable `Total Sales` breakdown across `Year → Quarter → Month → Day`.
   - **DAX Visual Calculation:** Product sales table using `RUNNINGSUM([Total Sales])` to compute cumulative running revenue across products.
   - **Dynamic Metric Switcher:** `Metric picker sum` slicer driving a field-parameterized table between `sum of quantity` and `Total Sales`.
3. **Page 3 — Root-Cause & AI Analytics:**
   - **Page & Visual Filters:** Category filter (`Dim_Products[Category]`) and `UnitPrice` threshold filter.
   - **Distribution & Trend Visuals:** Product share Pie Charts, `Total Sales` by `ProductName` Bar Chart, and `Year Hierarchy` Line Chart.
   - **AI Visuals:** **Decomposition Tree** breaking down `Sum of Totalsales` across the date hierarchy, plus two **Key Influencers** visuals (`keyInfluencers` analyzing `UnitPrice` impact and `topProfiles` analyzing `sum of quantity` drivers on `Totalsales`).

---

## 2. Excel — Sales & KPI Analytics Dashboard (`excel/sales_kpi_dashboard.xlsx`)

![Preview](screenshots/excel_dashboard_overview.png)
![Preview](screenshots/excel_kpi_visuals.png)

### Workbook Architecture
- **11 Worksheets** including dedicated presentation sheets (`Dashboard`, `combo chart`, `kpi-visual`) alongside supporting analytical sheets.
- **9 PivotTables** and **9 Charts** driven by an embedded **Power Pivot Data Model**.
- **Interactive Controls:** **2 Slicers** and **2 Timelines** for filtering across Regions (`East`, `North`, `South`, `West`), Product Categories (`Electronics`, `Books`, `Furniture`, `Clothing`, `Food`), and Quarters (`2023Q1`–`2024Q1`).

### Tracked KPIs & Verified Figures
- **Measures & KPIs:** `Totalrevenue`, `Totalcost`, `Totalprofit`, `Sum of Sales`, `Sum of Target achivement`, `totalsale`, `totalsale Goal`, and `totalsale Status` (`1`, `0`, `-1`).
- **Regional Revenue & Profit Summary (Verified from Workbook):**

| Region | Total Revenue | Total Profit |
| --- | ---: | ---: |
| East | 186,135 | 152,630.70 |
| South | 147,334 | 120,813.88 |
| North | 142,258 | 116,651.56 |
| West | 129,812 | 106,445.84 |
| **Grand Total** | **605,539** | **496,541.98** |

- **Insight:** **East** leads all regions in both revenue (`186,135`, ~30.7% of total revenue) and profit (`152,630.70`), while **South** (`147,334`) and **North** (`142,258`) form a tight middle tier ahead of **West** (`129,812`).

---

## How to Export & Add Screenshots

Because `.pbix` and `.xlsx` files do not render previews natively on GitHub, export high-resolution PNG screenshots into `screenshots/` so the image links above display directly in this README:

### Power BI Desktop (`powerbi/retail_sales_dashboard.pbix`)
1. Open `powerbi/retail_sales_dashboard.pbix` in **Power BI Desktop**.
2. Navigate to **Page 1**, **Page 2**, and **Page 3** in Report View (or export via **File → Export → Export to PDF**, then save each page as PNG, or capture clean 16:9 screenshots with `Win + Shift + S`).
3. Save them into `screenshots/` with these exact filenames:
   - `screenshots/powerbi_page1_overview.png`
   - `screenshots/powerbi_page2_time_and_metrics.png`
   - `screenshots/powerbi_page3_ai_decomposition.png`

### Microsoft Excel (`excel/sales_kpi_dashboard.xlsx`)
1. Open `excel/sales_kpi_dashboard.xlsx` in **Microsoft Excel**.
2. Select the `Dashboard` / `combo chart` and `kpi-visual` tabs (hide gridlines via **View → Gridlines** for a cleaner look) and capture clean screenshots.
3. Save them into `screenshots/` with these exact filenames:
   - `screenshots/excel_dashboard_overview.png`
   - `screenshots/excel_kpi_visuals.png`

4. Commit and push the added images:
   ```bash
   git add screenshots/*.png
   git commit -m "Add Power BI and Excel dashboard screenshots"
   git push
   ```
