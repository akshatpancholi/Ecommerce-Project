# 🛒 Ecommerce Sales Dashboard (Power BI)

A **Power BI (.pbix)** dashboard analyzing ecommerce sales performance — covering revenue trends, customer behavior, product sales, and geographical distribution.

## 📁 File

- `Ecommerce_Dashboard.pbix` — Power BI report file. Open it with **Power BI Desktop**.

> Unlike a `.pbit` template, a `.pbix` file has the **data embedded inside it**, so it opens ready-to-view — no need to reconnect to external data sources.

## 🖥️ Dashboard Pages

### 1. Year Wise Analysis
Overall business KPIs at a glance: Revenue, Quantity sold, Average Unit Price, and Customer count — each compared vs. previous year. Includes a monthly sales trend, a geographical sales distribution map, and top 5 selling units by quantity.

![Year Wise Analysis](screenshots/01_year_wise_analysis.png)

### 2. Customers and Product Insights
Customer-level metrics — total vs. active customers, returning customer %, active customers by order-frequency bucket, year-wise quantity sold trend, month-wise new customers vs. quantity sold, and location-wise total sales.

![Customers and Product Insights](screenshots/02_customers_product_insights.png)

## 🗄️ Data Model

Based on the tables visible in the Power BI data pane:

| Table | Likely Purpose |
|---|---|
| `fact_table` | Core fact table — sales transactions (quantity, unit price, total price) |
| `customer_dim` | Customer details |
| `item_dim` | Product/item details |
| `store_dim` | Store details |
| `time_dim` | Date/time dimension for trend analysis |
| `Trans_dim` | Transaction-level details |
| `DAX MEASURES` | Calculation group holding the report's DAX measures |

### Key Metrics Shown

- Revenue, Quantity, Average Unit Price (with YoY comparison)
- Customer count, Active Customers, Returning Customer %
- Monthly & Year-wise sales trends
- Geographical sales distribution (map by city — e.g. Dhaka, Chittagong, Rajshahi, Khulna, Rangpur)
- Top-selling units by quantity
- Active customers by order-frequency bucket

## ⚙️ Setup Instructions

1. Install **Power BI Desktop** (Windows only — free from Microsoft: [powerbi.microsoft.com/desktop](https://powerbi.microsoft.com/desktop)).
2. Download `Ecommerce_Dashboard.pbix` from this repo.
3. Double-click to open it in Power BI Desktop — since the data is embedded, the report loads immediately with no extra setup.
4. Use **Refresh** (Home tab) only if you've reconnected it to a live/updated data source.

## 📌 Notes / Future Improvements

- Add a data dictionary describing each column in the dimension tables.
- Publish to Power BI Service and share a live report link for viewers who don't have Power BI Desktop.
- Consider adding drill-through pages for individual products or customers.

## 📄 License

This project is open source and available for personal/educational use.
