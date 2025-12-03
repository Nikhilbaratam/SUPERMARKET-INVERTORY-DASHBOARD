# Supermarket Inventory Power BI Dashboard

[![Power BI](https://img.shields.io/badge/Tool-Power%20BI-ffb900.svg)]()
[![DAX](https://img.shields.io/badge/Language-DAX-1f77b4.svg)]()
[![Data](https://img.shields.io/badge/Data-Fake%20Retail%20Dataset-blue.svg)]()

## Overview
This repository contains everything needed to build a polished **Supermarket Inventory Dashboard** in Power BI: dataset, data model guidance, all DAX measures, a blue Power BI theme, and instructions to recreate the visuals from the project screenshot (KPIs, area chart, donut charts, top-selling products, reorder table, etc).

The dashboard shows:
- Total Sales, Total Units, Total Orders, Avg Order Value (KPI cards)
- Sales Trend (area chart)
- Category Sales breakdown (donut)
- Delivery status (donut)
- Top selling products (horizontal bar, top 10)
- Reorder Alert table and Stock Quantity table
- Slicers for Category, Supplier, Delivery Status

---

## Repo contents

---

## Quick start (how to reproduce)
1. Clone or download this repository.
2. Open `supermarket_inventory_data2.xlsx` (or your dataset).
3. Open Power BI Desktop → **Get Data** → Excel → select dataset.
4. Follow the folder `dax/measures.txt` to paste the measures (Modeling → New measure) and add the `Reorder Flag` calculated column (Modeling → New column).
5. Create `Dim_Date` table (see DAX below) and mark as date table. Create relationships: `Dim_Date[Date] → Fact_Sales[Date]`, `Dim_Product[ProductID] → Fact_Sales[ProductID]`.
6. Import `theme/supermarket_blue_theme.json` via Format → Switch theme → Import theme.
7. Add visuals and format as described in README sections below.

---

## Power BI theme
Import `theme/supermarket_blue_theme.json` to apply the blue palette, Segoe UI font and default visual styles.

Palette colors used (hex):
- `#123A72` (primary navy)
- `#1A3C7C` (navy 2)
- `#2B66A0`
- `#6298D6`
- `#9EC7F4`
- Page background: `#E6F1FB`

---

## Data model
Recommended tables:
- `Fact_Sales` — transactional table containing Date, ProductID, UnitsSold, SalesValue, UnitPrice, StockQuantity, ReorderLevel, ReorderQuantity, DeliveryStatus, OrderID, LastRestockDate, DeliveryTimeDays, Supplier
- `Dim_Product` — ProductID, ProductName, Category
- `Dim_Supplier` — Supplier
- `Dim_Date` — Date table (Year, MonthNumber, MonthName, MonthYear)

Relationships:
- `Dim_Date[Date] (1)` → `Fact_Sales[Date] (many)`
- `Dim_Product[ProductID] (1)` → `Fact_Sales[ProductID] (many)`
- `Dim_Supplier[Supplier] (1)` → `Fact_Sales[Supplier] (many)` (optional)

Dim_Date DAX (example)
```dax
Dim_Date =
ADDCOLUMNS(
  CALENDAR( MIN( Fact_Sales[Date] ), MAX( Fact_Sales[Date] ) ),
  "Year", YEAR([Date]),
  "MonthNumber", MONTH([Date]),
  "MonthName", FORMAT([Date],"MMM"),
  "MonthYear", FORMAT([Date],"MMM yyyy")
)
