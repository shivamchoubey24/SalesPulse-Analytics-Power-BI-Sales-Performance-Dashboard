# 📊 SalesPulse Analytics — Power BI Sales Performance Dashboard

End-to-end sales data analytics project combining **MySQL** for data storage/querying and **Power BI** for interactive visualization — analyzing transactional sales data across Indian and international markets from 2017–2020.

---

## 📌 Overview

This project simulates a real-world business intelligence workflow for a hardware/electronics distribution company. It covers the full analytics pipeline: from raw relational data in MySQL, through data modeling, to a fully interactive Power BI dashboard that surfaces revenue trends, profitability, customer segmentation, and market performance.

**Business Questions Answered:**
- What are the total sales, revenue, and profit margin trends over time?
- Which markets and customers contribute the most revenue?
- How does performance differ between *Own Brand* vs *Distribution* products?
- Which customer segments (Brick & Mortar vs E-Commerce) are growing fastest?
- Where are the profit margin risks (negative-margin transactions)?

---

## 🗂️ Repository Structure

```
├── sales_sql.sql          # MySQL database schema + seed data (DDL + DML dump)
├── Sales_dashboard.pbix   # Power BI dashboard (data model, DAX measures, visuals)
├── README.md              # Project documentation (this file)
```

---

## 🧱 Data Model

The database (`sales`) follows a **star schema** with one fact table and three dimension tables:

| Table          | Type      | Key Fields                                                                 |
|-----------------|-----------|-----------------------------------------------------------------------------|
| `transactions`  | Fact      | product_code, customer_code, market_code, order_date, sales_qty, sales_amount, profit_margin, profit_margin_percentage, cost_price |
| `customers`     | Dimension | customer_code, customer_name, customer_type (Brick & Mortar / E-Commerce)   |
| `markets`       | Dimension | markets_code, markets_name, zone (North/South/Central)                      |
| `products`      | Dimension | product_code, product_type (Own Brand / Distribution)                       |
| `date`          | Dimension | date, cy_date, year, month_name, date_yy_mmm                                |

**Relationships:** `transactions` connects to all dimension tables via their respective code fields, enabling slicing and dicing by time, geography, customer segment, and product category.

---

## 🛠️ Tools & Technologies

| Tool          | Purpose                                      |
|---------------|-----------------------------------------------|
| **MySQL**     | Data storage, schema design, SQL querying      |
| **Power BI**  | Data modeling, DAX calculations, dashboarding  |
| **DAX**       | Calculated measures (revenue, margin %, YoY growth, etc.) |
| **Power Query** | Data transformation and cleaning             |

---

## 🚀 Key Features

- 📈 **Sales & Revenue Trends** — Monthly/yearly performance tracking
- 💰 **Profitability Analysis** — Margin % by product, customer, and market
- 🌍 **Geographic Insights** — Zone-wise (North/South/Central) performance breakdown
- 🛒 **Customer Segmentation** — Brick & Mortar vs E-Commerce comparison
- 🏷️ **Product Category Analysis** — Own Brand vs Distribution performance
- 🎛️ **Interactive Filters** — Slicers for year, market, customer, and product type

---

## ⚙️ How to Use / Reproduce

### 1. Set Up the Database
```bash
mysql -u root -p < sales_sql.sql
```
This creates the `sales` database with all tables and seed data pre-loaded.

### 2. Connect Power BI to MySQL
1. Open `Sales_dashboard.pbix` in Power BI Desktop
2. Go to **Home → Transform Data → Data Source Settings**
3. Update the connection to point to your local MySQL instance
4. Refresh the data model

### 3. Explore the Dashboard
Use the slicers and interactive visuals to filter by date range, market zone, customer type, or product category.

---

## 📊 Sample Insights *(customize with your actual findings)*

- Revenue is concentrated among a small set of high-volume customers/markets
- E-Commerce customers show different margin patterns compared to Brick & Mortar
- Own Brand products generally carry stronger margins than Distribution products
- Certain transactions show negative profit margins — flagged for pricing review

---

## 📈 Future Enhancements

- [ ] Add YoY and MoM growth DAX measures
- [ ] Build a forecasting model for future sales trends
- [ ] Integrate real-time data refresh via scheduled Power BI Gateway
- [ ] Add RFM (Recency, Frequency, Monetary) customer segmentation
- [ ] Publish dashboard to Power BI Service with row-level security

---

## 👤 Author

Shubham Choubey

---

## 📄 License

This project is open-sourced under the [MIT License](LICENSE).
