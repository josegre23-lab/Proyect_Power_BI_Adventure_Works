# AdventureWorks Sales & Operations — Power BI Portfolio Dashboard

> **[Leer esta documentación en Español (README.es.md)](README.es.md)**

Interactive end-to-end **Business Intelligence** report built in **Power BI Desktop** using the AdventureWorks dataset. This project demonstrates star-schema data modeling, DAX measures, dynamic what-if parameters, drill-through navigation, custom tooltips, and Azure Maps geospatial visualization.

---

## Project Preview

### Executive Dashboard
![](assets/01_exec_dashboard.png)

### Geographic Distribution (Azure Maps)
![](assets/02_map.png)

### Product Detail (Drillthrough & Price Simulation)
![](assets/03_product_detail.png)

### Customer Detail
![](assets/04_customer_detail.png)

### Data Model (Star Schema)
![](assets/05_data_model.png)

---

## Objectives & Business Questions

- How are **revenue, orders, and returns** performing over time and across product categories?
- Which **countries and regions** (`Europe`, `North America`, `Pacific`) drive the highest order volume?
- Which products are the **top performers** and which generate the **most returns**?
- How would a **price adjustment** impact projected performance on a specific product?
- Who are the **Top 100 customers**, and how do orders distribute by **income level** and **occupation**?

---

## Report Structure (6 Pages)

| Page | Type | Key Visuals & Features |
| :--- | :--- | :--- |
| **Exec Dashboard** | Overview | Monthly Revenue KPIs, Orders by Category, Top 10 Products matrix, Most Ordered / Most Returned Product Type, Revenue Trending |
| **Map** | Geospatial | **Azure Maps** (`Grayscale Dark` theme), country-level bubbles sized by `Total Orders`, Continent slicer (`Europe`, `North America`, `Pacific`) |
| **Product Detail** | Drillthrough | Gauges for Monthly Orders & Revenue vs. Target, dynamic `Price Adjustment` what-if parameter, metric selector, trend charts |
| **Customer Detail** | Segmentation | Top Customer by Revenue, Top 100 Customers table, Orders by Income Level & Occupation (donut charts), trend line |
| **Decomposition Tree** | Exploration | Interactive AI-powered breakdown for root-cause analysis |
| **Category Tooltip** | Custom Tooltip (Hidden) | Hover-over Weekly Orders area chart and multi-row summary card |

---

## Data Model & Architecture

Built following a **Star Schema** design with **12 tables**:

- **Fact Tables:** `Sales Data`, `Returns Data`
- **Dimension / Lookup Tables:** `Product Lookup`, `Product Categories Lookup`, `Product Subcategories Lookup`, `Customer Lookup`, `Territory Lookup`, `Calendar Lookup`
- **Measures & Parameters:** `Measure Table` (centralized DAX measures), `Price Adjustment` (what-if parameter), and dynamic field/metric selectors



---

## UX & Interactivity Highlights

- **Custom Left Navigation Bar** across main report pages.
- **6 Bookmarks:**
  - Collapsible Filter Bar (`Show Filter Bar` / `Hide Filter Bar`)
  - One-click filter resets per page (`Clear Exec Filters`, `Clear Filter Map`, `Clear Filters Products Details`, `Clear Filters Customers Details`)
- **Custom Dark-Theme Tooltips** styled with high-contrast blue (`#118DFF`) value highlights.
- **Azure Maps Migration:** Upgraded from the deprecated Bing Maps visual to **Azure Maps**, preserving dark styling, clean labels, bookmarks, and cross-filtering.

---

## Key Insights

- **Overall Performance:** AdventureWorks generated **$24.9M in revenue** and **$10.5M in profit** across **25.2K orders**, maintaining a low overall **return rate of 2.17%**.
- **Monthly Run Rate & Operations:** The latest tracked month recorded **$1.83M in revenue**, **2,146 orders**, and **166 returns**. `Tires and Tubes` leads as the most ordered product type, while `Shorts` shows the highest return count.
- **Customer Base & Value:** The business serves **18.1K customers** with an average **revenue per customer of $1,371**.
- **Geographic & Product Deep Dive:** `United States` leads order volume on the **Azure Maps** view, and drillthrough analysis (`Product Detail`) tracks individual SKU targets and price elasticity—e.g., `Sport-100 Helmet, Blue` with **219 monthly orders**, **$7,368 revenue**, and **$4,734 profit**.

---

## Tools & Skills Used

- **Power BI Desktop** (PBIR report layout, Azure Maps, Drillthrough, Custom Tooltips, Bookmarks)
- **Power Query** (ETL & data cleaning)
- **DAX** (measures table, KPIs, target comparisons, what-if parameters)
- **Data Modeling** (Star Schema)

---

## How to Open This Project

1. Download **`AdventureWorks_Sales_BI_Dashboard.pbix`** from this repository.
2. Open it in **Power BI Desktop** (free download from Microsoft).
3. Interact with the continent slicer, filter bar toggle, drillthrough on `Product Detail`, and `Decomposition Tree`.

---

## Author

**José Gregorio Contreras Buitrago**
Data Analysis Student — Politécnico Internacional (Medellín, Colombia)  
- LinkedIn: [José Gregorio Contreras](https://www.linkedin.com/in/josé-contreras-buitrago-06863b423)
- Portfolio / GitHub: [github.com/josegre23-lab](https://github.com/josegre23-lab)