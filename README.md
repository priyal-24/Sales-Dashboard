<div align="center">

# 📊 Superstore Sales Analysis Dashboard — Power BI (PR 1)

**An End-to-End Interactive Business Intelligence Report Built with Power BI Desktop & Power Query**

[![Power BI](https://img.shields.io/badge/Power%20BI-Desktop-F2C811?style=for-the-badge&logo=powerbi&logoColor=black)](https://powerbi.microsoft.com/)
[![Power Query](https://img.shields.io/badge/ETL-Power%20Query%20(M)-217346?style=for-the-badge&logo=microsoftexcel&logoColor=white)](https://learn.microsoft.com/en-us/power-query/)
[![Dataset](https://img.shields.io/badge/Dataset-Kaggle%20Superstore-20BEFF?style=for-the-badge&logo=kaggle&logoColor=white)](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
[![Status](https://img.shields.io/badge/Status-Completed-success?style=for-the-badge)](#)

*Practical Report 1 (PR 1) · Red & White Skill Education*

</div>

---

## 🎯 Project Overview

This project transforms raw retail order records from the **Sample Superstore Sales Dataset** into a modern, executive-ready **3-Page Interactive Power BI Dashboard** styled with a **Glassmorphism UI**. Featuring a dedicated **Home Page** for seamless report navigation, automated ETL data cleaning in **Power Query Editor**, custom brand styling (`#CC0000` Primary Red & `#4A4A4A` Charcoal), single-line tile slicers, multi-level filtering, and cross-visual interactions, every requirement of **PR 1 (Tasks 1–13)** is implemented and documented below.

---

## 🗂️ Repository Structure

| File | Description |
| :--- | :--- |
| 📄 `Superstore Sales Dataset.pbix` | Main Power BI Desktop project file containing cleaned data model, **3 report pages (Home, Overview & Order Details)**, glassmorphism styling, filters & interactions |
| 📊 `Sample - Superstore.csv` | Original Kaggle Superstore Sales dataset (~9,994 rows) used as the data source |
| 🖼️ `Image.png` | Custom 16:9 light-grey abstract wave glassmorphism canvas background |
| 🖼️ `Superstore_Sales_Analytics_Dashboard.png` | Custom designed banner / background artwork used for the **Home Page** |
| 📸 `Output1.png` | Power Query Editor preview showing cleaned schema, Column Quality, and 9 Applied Steps |
| 📸 `Home_Page.png` *(add screenshot)* | Page 1 — Interactive Home Page / Landing Screen with navigation buttons |
| 📸 `Output2.png` | Page 2 — Executive Sales Dashboard screenshot with KPIs, tile slicers, and clustered bar charts |
| 📸 `Output3.png` | Page 3 — Detailed Order Data table screenshot with dynamic financial totals |
| 🎥 `PR-1.mp4` | Complete screen-recorded video walkthrough demonstrating ETL steps, visuals, slicers, and Edit Interactions |
| 📘 `README.md` | Complete project documentation, methodology, insights, and visual proof |

---

## 📁 Dataset Details

* **Dataset Name:** Sample Superstore Sales Dataset
* **Source:** [Kaggle — Superstore Dataset Final](https://www.kaggle.com/datasets/vivek468/superstore-dataset-final)
* **Raw Size:** ~9,994 records · 21 columns
* **Key Fields Used:** `Order Date`, `Ship Date`, `Ship Mode`, `Segment`, `Region`, `Category`, `Sub Category`, `Product Name`, `Sales`, `Quantity`, `Discount`, `Profit`

---

## 🛠️ Step-by-Step Implementation (All 13 Tasks)

### 🔹 Phase 1: Data Connection & Power Query ETL (Tasks 1 – 3)

Before building visuals, the raw dataset was cleaned and shaped in **Power Query Editor** across **9 Applied Steps**:

| Step # | Power Query Action | Transformation Details & Business Logic |
| :---: | :--- | :--- |
| **1–3** | **Connect & Promote Headers** | Connected via *Get Data → Text/CSV*, promoted headers, and verified initial column types |
| **4** | **Rename Columns** | Renamed columns for readability (e.g., `Row ID` → `Row Number`, `Sub-Category` → `Sub Category`, `Order ID` → `Order Number`) |
| **5** | **Verify Data Types** | Enforced strict schema: `Order Date` & `Ship Date` → **Date**, `Quantity` → **Whole Number**, `Sales` / `Profit` / `Discount` → **Decimal** |
| **6** | **Data Quality & Null Check** | Enabled *Column Quality*, *Column Distribution*, and *Column Profile* — verified **100% Valid / 0% Empty** across key fields |
| **7** | **Filter Segments** | Filtered `Segment` to retain only **Consumer** and **Corporate** orders (excluded *Home Office*) |
| **8** | **Split Column by Delimiter** | Split `Order Number` by hyphen (`-`) and renamed the prefix column to **`Order Region Code`** (`CA` / `US`) |
| **9** | **Remove Unnecessary Columns** | Dropped `Row Number`, `Country` (single-country dataset), and `Postal Code` to optimize model memory |

<div align="center">
  <img src="Output1.png" alt="Power Query Editor Transformations" width="95%" />
  <br>
  <em>Power Query Editor showing Column Quality (100% Valid), Split Region Code, and 9 Applied Steps</em>
</div>

---

### 🔹 Phase 2: Executive KPI Cards & Visual Analytics (Tasks 4 – 8)

#### 📌 Top KPI Summary Banner
Four frosted glass KPI cards (`18 px` rounded corners, subtle drop shadows) formatted at **28 pt Bold Charcoal (`#4A4A4A`)** provide an immediate snapshot of filtered performance:

| KPI Metric | Value | Aggregation Used |
| :--- | :---: | :--- |
| 💰 **Total Sales** | **1.50M** | `SUM(Sales)` |
| 📈 **Total Profit** | **178.57K** | `SUM(Profit)` |
| 📦 **Total Quantity** | **25K** | `SUM(Quantity)` |
| 🏷️ **Average Discount** | **0.16** (16%) | `AVERAGE(Discount)` |

#### 📊 Clustered Bar Charts & Glassmorphism Styling
* **Total Sales by Category (Top 5 Sub-Categories):** Displays sales across `Furniture` (`0.36M`), `Office Supplies` (`0.29M`), and `Technology` (`0.21M`), sorted descending with subtitle *"FY 2024 · Consumer & Corporate Segments"*.
* **Total Profit by Region:** Compares regional profitability across `West` (`66K`), `East` (`50K`), `South` (`38K`), and `Central` (`25K`), sorted descending.
* **Formatting Standards:** Styled with **Primary Red (`#CC0000`)** and **Secondary Charcoal (`#4A4A4A`)**, crisp inside data labels, `18 px` rounded glass card frames, and subtle vertical reference gridlines.

---

### 🔹 Phase 3: Home Page, Tile Slicers, Filters & Cross-Filtering (Tasks 9 – 13)

* **🆕 Dedicated Home Page:** Added a custom landing page featuring *Superstore Sales Analytics Dashboard* branding and quick **Page Navigation** buttons for a seamless presentation experience.
* **Interactive Tile Slicers:** Single-line horizontal button slicers for **`Category`** and **`Region`** aligned next to the dark capsule dashboard header (`Superstore Sales Dashboard`).
* **Page-Level Filter:** Restricted `Ship Mode` across the report to **`Standard Class`** and **`Second Class`**.
* **Visual-Level Filter:** Configured a **Top N (Top 5 `Sub Category` by `Sum of Sales`)** filter on the Category Sales bar chart.
* **Page Formatting & Theme:** Built on a **16:9 (`1280 × 720`)** canvas with a custom light-grey abstract wave glassmorphism background (`Image.png`) and the **Tidal** theme.
* **Visual Interactions:** Configured cross-filtering and cross-highlighting across 3+ visual pairs via *Format → Edit Interactions*.

---

## 🖼️ Dashboard Pages Preview

### 🏠 Page 1 — Home Page (Landing Screen) *(NEW)*

<div align="center">
  <img src="Home_Page.png" alt="Page 1 Home Page" width="95%" />
  <br>
  <em>Page 1: Custom Home Page with Report Branding and One-Click Navigation to Dashboard & Order Details</em>
</div>

---

### 📄 Page 2 — Executive Sales Overview

<div align="center">
  <img src="Output2.png" alt="Page 2 Executive Sales Dashboard" width="95%" />
  <br>
  <em>Page 2: 4 Glassmorphic KPI Cards, Category & Region Tile Slicers, and Formatted Clustered Bar Charts</em>
</div>

---

### 📄 Page 3 — Detailed Order Data

<div align="center">
  <img src="Output3.png" alt="Page 3 Detailed Order Data Table" width="95%" />
  <br>
  <em>Page 3: Granular Order-Level Table synced with Page-Level Ship Mode Filters (Total Sales: 1,496,802.55 | Total Profit: 178,567.48)</em>
</div>

---

## 🎥 Video Walkthrough

A full walkthrough demonstrating Power Query transformations, KPI modeling, visual formatting, slicer filtering, Edit Interactions, and Order Details is available in [`PR-1.mp4`](PR-1.mp4).

---

## 💡 Key Business Insights

1. **West Region Leads Profitability:** The **West** region generates the highest profit (**66K**), outperforming Central (**25K**) by more than **2.6×**.
2. **Furniture Drives Top-Line Volume:** Among the Top 5 sub-categories, **Furniture** leads total revenue at **0.36M**, followed by **Office Supplies** (**0.29M**) and **Technology** (**0.21M**).
3. **Standard & Second Class Dominance:** Filtering for Consumer & Corporate segments under Standard and Second Class shipping accounts for **1.50M** in sales and **25K** units sold at an average discount of **16%**.

---

## 🚀 How to Run This Project

1. Clone this repository or download `Superstore Sales Dataset.pbix`.
2. Open the `.pbix` file in **Microsoft Power BI Desktop**.
3. Start from the **Home Page** and click the navigation button to jump directly to the **Executive Sales Overview**.
4. Use the **Category** and **Region** tile slicers or click any bar to cross-filter KPIs and regional profit dynamically.
5. Switch to the **Order Details** page to inspect individual transaction records.

---

<div align="center">

### 👩‍💻 Created by **Priyal Patel**

*Data Analytics & Business Intelligence · Power BI Practical Report 1 (PR 1)*

</div>