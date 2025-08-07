# 🧩 Task 3 – Retail Sales Dashboard (Power BI)

## ✅ Objective
The objective of this task is to create an interactive Power BI dashboard that helps business stakeholders understand retail performance through KPIs and visual trends. The dashboard supports informed decision-making by displaying metrics related to item pricing, outlet type performance, and visibility distribution.

---

## 📊 Dataset Details
- **Dataset Name**: `Sales.csv`
- **Records**: 3,099 rows (after filtering)
- **Fields Used**:
  - `Item_MRP` – Maximum Retail Price
  - `Item_Identifier` – Unique item code
  - `Item_Weight` – Weight of item
  - `Item_Fat_Content` – Fat category (Low Fat, Regular, etc.)
  - `Item_Type` – Category (e.g., Dairy, Snacks)
  - `Outlet_Type` – Supermarket/Grocery Store classification
  - `Outlet_Establishment_Year` – Year the outlet opened
  - `Outlet_Location_Type` – Tier classification (Tier 1/2/3)
  - `Item_Visibility` – Shelf visibility of items

---

## 📈 Visuals Used

| Type | Title |
|------|-------|
| **Card Visuals** | Average MRP, Total Items, Average Item Weight, Total Unique Outlets |
| **Bar Chart** | Average MRP by Item Type |
| **Column Chart** | Number of Items Sold by Outlet Type |
| **Pie Chart** | Item Fat Content Distribution |
| **Line Chart** | MRP Trend by Outlet Establishment Year |
| **Stacked Column Chart** | Visibility Trends by Outlet Types and Location |
| **Slicers (Filters)** | Outlet Type, Item Type, Item Fat Content |

---

## 💡 Insights Derived

- **Average MRP** is around `$140.04`, showing stable pricing across item types.
- **Regular fat items** dominate the market with over 61% share.
- **Outlet performance** is equal in Type1 and Type2 based on item count.
- **Item visibility** varies across tiers; Tier 3 has slightly more visibility.
- **Older outlets** tend to have stable or slightly lower MRPs.
- Filters allow stakeholders to drill down by item type, outlet, and fat content, offering flexible analysis.

---

## 🖼️ Dashboard Screenshot

![Retail Sales Overview Dashboard]

---

## 🛠 Tools Used
- Microsoft Power BI Desktop
- Dataset cleaned and processed using Power Query Editor

---

## 📁 Files Included in this Repository
- `Sales.csv` – Dataset file
- `Retail_Sales_Dashboard.pbix` – Power BI dashboard file
- `38d069d5-1fa2-4d15-8d0a-1c7818bd722b.png` – Dashboard Screenshot
- `README.md` – This file

---

