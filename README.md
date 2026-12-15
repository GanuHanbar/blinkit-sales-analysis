# Blinkit Sales & Operations Analysis — Power BI Dashboard

An end-to-end interactive **Power BI** business intelligence dashboard analyzing Blinkit's retail sales performance, outlet distribution, item categories, and customer ratings. Designed with a custom Blinkit-themed color palette (`#F8CB46` yellow and `#0C831F` green) across **4 report pages** and **36 interactive visuals**.

---

## Dashboard Overview

This report transforms raw quick-commerce retail data into actionable insights for inventory planning, outlet expansion, and product performance tracking.

### Key Metrics & KPIs Tracked
* **Total Sales:** Overall revenue generated across all outlets and item categories
* **Average Sales:** Mean transaction/item revenue per order
* **Number of Items:** Total SKU count across product lines
* **Average Rating:** Customer satisfaction score across products and outlets

---

## Report Structure (4 Pages)

| Page | Focus Area | Key Visuals & Breakdown |
| :--- | :--- | :--- |
| **Page 1: Executive Overview** | High-level KPIs & Sales Trends | KPI cards, Outlet Establishment trend line, Fat Content donut chart, Item Type bar chart, and Outlet Size/Location split |
| **Page 2: Outlet Performance** | Store Tier & Location Analysis | Revenue and item distribution across Outlet Tiers (Tier 1, Tier 2, Tier 3), Outlet Sizes (Small, Medium, High), and Outlet Types (Supermarket vs. Grocery Store) |
| **Page 3: Product & Category Insights** | SKU & Fat Content Breakdown | Category-wise sales ranking (Fruits & Vegetables, Snack Foods, Household, etc.), Regular vs. Low Fat performance, and Item Visibility impact |
| **Page 4: Detailed Matrix & Summary** | Granular Data Exploration | Interactive summary matrix comparing Total Sales, Average Sales, Item Count, and Average Rating across all outlet types |

---

## Tech Stack & Features

* **Tool:** Microsoft Power BI Desktop (`.pbix` — PBIR report format)
* **Data Modeling & Transformation:** Power Query (ETL, data cleaning, standardized `Low Fat` / `Regular` labels) & DAX calculated measures
* **Custom Theme:** Registered Blinkit JSON theme (`Blinkit6974028232610544.json`) with Fluent2 base styling
* **Interactivity:** Dynamic slicers for Outlet Location Type, Outlet Size, and Item Type with cross-filtering enabled across all pages

---

## Repository Structure

```text
├── Image/                    # Dashboard screenshots and visual previews
├── data/                     # Raw and processed datasets used for the report
├── Blinkit Dashboard.pbix    # Main Power BI report file (4 pages, 36 visuals)
└── README.md                 # Project documentation
