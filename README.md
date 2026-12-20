[README.md](https://github.com/user-attachments/files/36616068/README.md)
# 📊 Sales Analysis Dashboard (Excel)

An interactive Excel dashboard that analyses **2,098 sales transactions** across four Nigerian cities, six sales representatives, ten products and two customer segments. The project turns raw transaction data into clear KPIs and visuals that answer practical business questions: which product earns the most profit, which sales rep brings in the most revenue, where costs are highest, and which month performed worst.

**Tools used:** Microsoft Excel · PivotTables · PivotCharts · Slicers · Dashboard design

## 📑 Table of Contents

1. [Project Overview](#-project-overview)
2. [Business Objectives](#-business-objectives)
3. [Dataset](#-dataset)
4. [Data Cleaning and Validation](#-data-cleaning-and-validation)
5. [Workbook Structure](#-workbook-structure)
6. [KPIs](#-kpis)
7. [Analysis and Visualizations](#-analysis-and-visualizations)
8. [Key Insights](#-key-insights)
9. [Dashboard Features](#-dashboard-features)
10. [Dashboard Preview](#-dashboard-preview)
11. [How to Use This Project](#-how-to-use-this-project)
12. [Repository Structure](#-repository-structure)
13. [Recommendations](#-recommendations)
14. [Skills Demonstrated](#-skills-demonstrated)
15. [Author](#-author)

## 🔎 Project Overview

This project was built from an Excel training brief. The task was to take a sales dataset, calculate the core KPIs, build PivotTables for five specific questions, and arrange the results in a single interactive dashboard with slicers.

The finished workbook has four navigable sheets (Project Instructions, Dataset, Pivots and Dashboard) connected by navigation buttons. The dashboard comes in **two colour modes (dark and light)**, which the viewer can toggle with the **Switch Mode** control.

## 🎯 Business Objectives

The project was set up to answer these questions:

1. What are the headline KPIs: **Revenue, COGS, Profit and Customer revenue**?
2. Which **product** is the most profitable?
3. Which **sales representative** generates the most revenue?
4. Which **city** carries the highest cost of goods?
5. Which **month** performed worst, and how do the customer segments compare month by month?

## 🗂 Dataset

| Property | Detail |
|---|---|
| Rows | 2,098 transactions |
| Period | January 2025 to May 2025 (five months) |
| Currency | Nigerian Naira (₦) |
| Format | Excel table with filters on every column |

### Data dictionary

| Column | Description |
|---|---|
| `Date` | Date of the transaction |
| `Region` | Sales region (North, South, East, West) |
| `City` | City where the sale was made (Abuja, Kano, Lagos, Port Harcourt) |
| `Customer Type` | Customer segment (Corporate or Retail) |
| `Channel` | Sales channel (Online or Store) |
| `Product` | Product sold (10 products) |
| `Category` | Product category (Electronics, Furniture, Home Appliances) |
| `Unit Price` | Selling price per unit |
| `Quantity` | Number of units sold |
| `Sales Rep` | Salesperson who made the sale (Aisha, Chidinma, David, Grace, Musa, Peter) |
| `Cost Price` | Cost per unit |
| `Revenue` | Total sales value (`Unit Price × Quantity`) |
| `COGS` | Cost of goods sold (`Cost Price × Quantity`) |
| `Profit` | `Revenue − COGS` |
| `Day Name` | Day of the week, derived from the date |
| `Quarter` | Quarter of the year, derived from the date |
| `Month Name` | Month name, derived from the date |

## 🧹 Data Cleaning and Validation

The brief asked for a check for data cleaning problems. The following checks were applied to the dataset:

- **Blanks and missing values:** checked across all 17 columns.
- **Duplicates:** checked for repeated records.
- **Data types:** confirmed that dates are real dates and that price, quantity and amount columns are numeric.
- **Consistency of categories:** confirmed that city, customer type, channel, product and sales rep names are spelled consistently, so PivotTables do not split one value into several.
- **Calculation integrity:** confirmed that `Revenue = Unit Price × Quantity` and `Profit = Revenue − COGS` hold across the data. As a cross-check, the PivotTable totals reconcile: **Revenue ₦2,328,370,000 − COGS ₦1,862,696,000 = Profit ₦465,674,000**.
- **Cleaned the date column**

## 🧱 Workbook Structure

| Sheet | Purpose |
|---|---|
| **Project Instructions** | The original brief and the tasks to complete |
| **Dataset** | The 2,098-row sales table |
| **Pivots** | All PivotTables that feed the dashboard KPIs and charts |
| **Dashboard** | The final interactive dashboard with KPI cards, charts and slicers |

Each sheet has navigation buttons (**Project Instructions · Dataset · Pivots · Dashboard**) so users can move around the workbook without scrolling through tabs.

## 📌 KPIs

| KPI | Value |
|---|---|
| **Revenue Generated** | ₦2,328,370,000 (≈ ₦2.3B) |
| **Cost of Goods (COGS)** | ₦1,862,696,000 (≈ ₦1.9B) |
| **Total Profit** | ₦465,674,000 (≈ ₦466M) |
| **Retail Revenue** | ₦1,130,335,000 (≈ ₦1.1B) |
| **Corporate Revenue** | ₦1,198,035,000 (≈ ₦1.2B) |
| **Overall profit margin** | 20.0% |

## 📈 Analysis and Visualizations

### 1. Profit by Product
*Goal: find the most profitable product.* A ranked bar chart with a trendline.

| Rank | Product | Total Profit |
|---|---|---|
| 1 | Laptop A13 | ₦105,336,000 |
| 2 | Sofa Classic | ₦69,248,000 |
| 3 | Desktop PC D21 | ₦68,640,000 |
| 4 | Smartphone Z10 | ₦51,950,000 |
| 5 | Refrigerator R55 | ₦48,312,000 |
| 6 | Air Conditioner X2 | ₦44,964,000 |
| 7 | Printer P50 | ₦38,850,000 |
| 8 | Office Chair Pro | ₦18,088,000 |
| 9 | Microwave M20 | ₦13,416,000 |
| 10 | Blender B10 | ₦6,870,000 |

### 2. Revenue by Sales Representative
*Goal: find the top-performing sales rep.* A column chart with a data table.

| Sales Rep | Revenue |
|---|---|
| Peter | ₦434,805,000 |
| Musa | ₦397,665,000 |
| David | ₦378,660,000 |
| Aisha | ₦378,035,000 |
| Chidinma | ₦371,370,000 |
| Grace | ₦367,835,000 |

### 3. Cost of Goods by City
*Goal: compare cost of goods across cities.*

| City | COGS |
|---|---|
| Lagos | ₦493,812,000 |
| Kano | ₦486,788,000 |
| Port Harcourt | ₦458,784,000 |
| Abuja | ₦423,312,000 |

### 4. Revenue by Customer Type
*Goal: compare Corporate and Retail customers.*

| Customer Type | Revenue | Share |
|---|---|---|
| Corporate | ₦1,198,035,000 | 51.5% |
| Retail | ₦1,130,335,000 | 48.5% |

### 5. Revenue by Month and Customer Type
*Goal: find the worst-performing month.* A clustered bar chart comparing Corporate and Retail each month.

| Month | Corporate | Retail | Total |
|---|---|---|---|
| January | ₦274,155,000 | ₦272,910,000 | ₦547,065,000 |
| February | ₦308,645,000 | ₦243,760,000 | ₦552,405,000 |
| March | ₦317,440,000 | ₦316,000,000 | ₦633,440,000 |
| April | ₦289,930,000 | ₦292,225,000 | ₦582,155,000 |
| May | ₦7,865,000 | ₦5,440,000 | ₦13,305,000 |

## 💡 Key Insights

- **Profit is concentrated in a few products.** Laptop A13, Sofa Classic and Desktop PC D21 together earn about **52%** of total profit (₦243.2M of ₦465.7M). Laptop A13 alone earns more than any other product by a wide margin (₦105.3M).
- **Blender B10 and Microwave M20 are the weakest earners**, contributing under ₦14M each.
- **Peter is the top sales rep** with ₦434.8M in revenue, about ₦37M ahead of the second-place rep, Musa. The other four reps sit in a tight band between ₦367M and ₦379M.
- **Lagos has the highest cost of goods** (₦493.8M) and Abuja the lowest (₦423.3M). Lagos and Kano are close, and both are well above Abuja and Port Harcourt.
- **Corporate customers lead Retail** by roughly ₦68M (51.5% vs 48.5% of revenue). Corporate was clearly ahead in February, while Retail was slightly ahead in April.
- **March was the best month** with ₦633.4M in revenue.
- **May is the worst-performing month** by a very large margin, with just ₦13.3M in revenue (Corporate ₦7.9M, Retail ₦5.4M). That is about 98% below the January–April average of roughly ₦578M per month, so it is the clear underperformer. Among the other months, **January** was the lowest (₦547.1M).
- **The profit margin is a steady 20%**, because every product is priced at a consistent markup over cost.

## ✨ Dashboard Features

- **KPI cards** for Revenue, COGS, Profit, Retail Revenue and Corporate Revenue, each with a small sparkline-style graphic
- **Five linked visuals** powered by PivotCharts
- **Slicers** for **Category** and **City**, which filter the whole dashboard at once
- **Dark and light modes** with a **Switch Mode** toggle
- **Navigation buttons** between all four sheets
- **Data tables** under the charts so exact values can be read, not just estimated
- **Consistent red, black and white colour theme** for a clean, professional look

## 🖼 Dashboard Preview

### Dark mode
<img width="1543" height="766" alt="dashboard-dark png" src="https://github.com/user-attachments/assets/06a5eb3c-3e8a-4aa9-8022-9b87eac0ffc3" />

### Light mode
<img width="1482" height="771" alt="dashboard-light png" src="https://github.com/user-attachments/assets/e4443750-62c2-4e73-9c7d-faf7ce43c008" />

### Pivot tables
<img width="1440" height="488" alt="pivot png" src="https://github.com/user-attachments/assets/0a8147a7-3b2f-43c0-ba23-eb914e40df05" />

### Dataset
<img width="1257" height="867" alt="dataset png" src="https://github.com/user-attachments/assets/e9d9e436-e9c7-4413-a001-765c9479012e" />

### Project instructions
<img width="1067" height="841" alt="Project-instruction png" src="https://github.com/user-attachments/assets/80833fdd-e2d5-4cc6-b7d7-41fa963049b1" />

## ▶️ How to Use This Project

1. **Download** the Excel file from this repository (`Sales-Analysis-Dashboard.xlsx`).
2. **Open it in Microsoft Excel** (2013 or later recommended; slicers and PivotCharts need desktop Excel).
3. Use the **navigation buttons** at the top to move between sheets.
4. On the **Dashboard** sheet, click the **Category** and **City** slicer buttons to filter the visuals. Hold `Ctrl` to select several items, or click the filter icon to clear a slicer.
5. Click **Switch Mode** to toggle between dark and light themes.
6. If you change the data, go to **Data → Refresh All** so the PivotTables and charts update.

## 📁 Repository Structure

```
sales-analysis-dashboard/
│
├── Sales-Analysis-Dashboard.xlsx   # Main workbook (Dataset, Pivots, Dashboard)
├── README.md                       # Project documentation
└── images/
    ├── dashboard-dark.png
    ├── dashboard-light.png
    ├── pivots.png
    ├── dataset.png
    └── project-instructions.png
```

## ✅ Recommendations

Based on the analysis, a business owner could consider:

1. **Prioritise high-profit products.** Promote Laptop A13, Sofa Classic and Desktop PC D21, which drive over half of profit.
2. **Review low performers.** Reassess pricing, bundling or stocking levels for Blender B10 and Microwave M20.
3. **Learn from the top rep.** Study what Peter does differently and share it with the rest of the team to lift the middle of the pack.
4. **Investigate costs in Lagos and Kano.** These two cities carry the highest cost of goods; check whether the cost is justified by volume.
5. **Grow Retail.** Corporate leads slightly, and Retail was weaker in February, so targeted retail campaigns could close the gap.
6. **Investigate the May collapse.** Revenue fell from ₦582.2M in April to ₦13.3M in May. Find out whether it was caused by stock shortages, fewer active sales reps, seasonality, or a gap in how sales were recorded.

## 🧠 Skills Demonstrated

- Data validation and cleaning
- KPI design and calculation
- PivotTables and PivotCharts
- Slicers and interactive filtering
- Dashboard layout and visual design
- Business insight and storytelling with data

---

## 👤 Author

**Nnamani Chimaobi Kenneth**
Data Analyst · Lagos, Nigeria

- GitHub: [Chidonkenny](https://github.com/Chidonkenny)
- LinkedIn: [Chimaobi Nnamani](https://www.linkedin.com/in/chimaobi-nnamani-353514280)

---

⭐ If you found this project useful, feel free to star the repository.

