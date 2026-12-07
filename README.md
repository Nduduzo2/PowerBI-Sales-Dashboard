# Sales Performance Dashboard

A professional Power BI sales analytics solution designed for executive reporting and regional performance analysis.

![Power BI](https://img.shields.io/badge/Power%20BI-Desktop%20%7C%20Fabric-yellow?logo=powerbi)
![Project Type](https://img.shields.io/badge/Type-PBIP%20Project-blue)
![Status](https://img.shields.io/badge/Status-Portfolio%20Ready-success)

---

## Project Overview

This dashboard provides a clear, modern view of sales performance across regions, products, and time. It was redesigned from a cluttered first-page layout into a clean, portfolio-grade executive report with consistent theming, improved visual hierarchy, and richer hover tooltips.

**Key goals achieved:**
- Clean, professional executive overview with strong visual hierarchy
- Consistent navy + teal colour theme across all pages
- Enhanced tooltips that surface additional KPIs on hover
- Dedicated Regional Analysis page for deeper exploration
- Hidden tooltip page prepared for advanced hover experiences

---

## Report Structure

| Page | Purpose | Visuals |
|------|---------|---------|
| **Executive Overview** | High-level KPIs, revenue by region/product, trend, and MoM performance | 10 |
| **Regional Analysis** | Focused product and trend analysis with supporting KPIs | 7 |
| **Detail Tooltip** (Hidden) | Compact KPI cards intended for report-page tooltip use | 4 |

### Executive Overview Layout
- Top: Title + Region slicer + 4 KPI cards (Orders, Revenue, Profit, Units Sold)
- Middle: Revenue by Region and Revenue by Product bar charts
- Bottom: Revenue trend line chart + Month-over-Month performance table

---

## Key Metrics (DAX Measures)

| Measure | Description |
|---------|-------------|
| Total Revenue | Sum of `Revenue_ZAR` |
| Total Profit | Sum of `Profit_ZAR` |
| Total Orders | Distinct count of `OrderID` |
| Total Units Sold | Sum of `Quantity` |
| Total Cost | Sum of Quantity × Unit Cost |
| Profit Margin | Total Profit ÷ Total Revenue |
| Previous Month Revenue | Time intelligence via `DATEADD` |
| MoM Growth % | (Current − Previous) ÷ Previous |
| Average Order Value | Total Revenue ÷ Total Orders |

---

## Data Model

**Tables**
- `Sales` – transactional sales data (OrderID, dates, product, region, city, salesperson, quantities, revenue & profit in ZAR)
- `Products` – product dimension (ProductID, name, category, unit price & cost)
- `DateTable` – calculated calendar table for time intelligence

**Relationships**
- `Sales[ProductID]` → `Products[ProductID]`
- `Sales[OrderDate]` → `DateTable[Date]`

---

## Design Highlights

- **Consistent colour theme** (`PortfolioSalesTheme`) – deep navy primary with teal accents
- Clean card styling with subtle borders and professional typography
- Improved spacing and visual hierarchy (removed the original overcrowded layout)
- Enhanced field tooltips on main charts (Profit, Orders, Margin, MoM Growth, etc.)
- Fixed title typography and page naming

---

## How to Open

1. Extract the project folder.
2. Open **`PBI_First_Project_1.pbip`** in Power BI Desktop (or Microsoft Fabric).
3. If prompted about data source credentials, point to the original Excel source or update the connection in Power Query.

> **Note:** This is a Power BI Project (`.pbip`) using the modern PBIR report format + TMDL semantic model.

---

## Tech Stack

- Power BI Desktop / Microsoft Fabric
- Power BI Project format (`.pbip`)
- Report definition in PBIR (JSON)
- Semantic model in TMDL
- DAX measures & calculated date table
- Custom report theme

---

## Author

Built as a portfolio demonstration of Power BI report design, data modelling, and DAX.

---

## License

This project is provided for portfolio and educational purposes.
