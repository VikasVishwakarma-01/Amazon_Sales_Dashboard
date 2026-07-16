# Amazon Sales Dashboard

**Power BI | DAX | Power Query | Excel**

An interactive Power BI dashboard analyzing Amazon sales data, providing actionable insights into revenue performance, payment method trends, product & category performance, and city-wise sales distribution.

## 📌 Project Overview

The objective of this project is to transform raw Amazon sales data into meaningful business insights using Power BI.

The dashboard enables stakeholders to:

- 💰 Monitor total sales, orders, and quantity trends
- ⭐ Track average customer rating and delivery performance
- 💳 Analyze payment method preferences
- 📈 Identify monthly sales trends
- 📦 Compare category and product-wise performance
- 📍 Identify high-performing cities

## 📂 Dataset Information

| Attribute | Details |
|---|---|
| Dataset | Amazon Sales Dataset |
| Total Orders | 500+ |
| Total Sales | 54M+ |
| Tool Used | Microsoft Excel |
| Dashboard Tool | Power BI |
| Data Modeling | Power Query |
| Calculations | DAX |

### Dataset Includes

- Order ID
- Order Date (Month / Year)
- Customer Name
- Product
- Category
- Sales Amount
- Quantity
- City
- Seller
- Payment Method
- Rating
- Delivery Performance

## 📸 Dashboard Preview

![Amazon Sales Dashboard](images/home.png)

The dashboard includes:

- Amazon-branded header and logo
- KPI summary cards
- Interactive filter panel (Month, Year, Category, City, Seller, Payment Method)
- Multiple chart visuals and a detailed order-level table

## 📈 Dashboard Features

### 📊 KPI Summary Cards

- Total Sales
- Total Orders
- Total Quantity
- Average Rating
- Average Delivery

### 💳 Payment Method Analysis

- Donut chart showing sales distribution across Cash, Card, Net Banking, and UPI

### 📅 Monthly Sales Trend

- Line chart tracking total sales across all 12 months to identify seasonal patterns

### 📦 Category & Product Performance

- Bar chart of total sales by category (Books, Beauty, Fashion, Electronics, Home)
- Bar chart of total sales by top-selling products

### 📍 City-Wise Sales

- Bar chart ranking cities by total sales (Mumbai, Kolkata, Lucknow, Hyderabad, Jaipur, Pune, Bengaluru, Delhi)

### 🧾 Order-Level Detail Table

- Order ID, Customer Name, Product, Category, Sum of Sales, and City for row-level drill-down

## 📊 Key KPIs

- 💰 Total Sales
- 🛒 Total Orders
- 📦 Total Quantity
- ⭐ Average Rating
- 🚚 Average Delivery
- 💳 Payment Method Distribution
- 📍 Top-Performing Cities
- 🏆 Top-Selling Products

## 🛠 Tech Stack

| Technology | Purpose |
|---|---|
| Power BI | Dashboard Development |
| Power Query | Data Cleaning & Transformation |
| DAX | Calculated Measures & KPIs |
| Excel | Dataset |

## 📈 Business Insights

This dashboard helps answer important business questions such as:

- Which category generates the highest sales?
- Which cities contribute the most revenue?
- Which payment method is most preferred by customers?
- How do sales trend across months — are there seasonal spikes?
- Which products are the top sellers?
- How does average delivery performance compare across regions?

## 📁 Repository Structure

```
Amazon_Sales_Dashboard
│
├── images
│   ├── home.png
│   ├── icons8-total-sales-48 (1).png
│   ├── motorbike.png
│   ├── quantity.png
│   ├── rating.png
│   └── shopping-cart.png
│
├── Amazon_Sales_Dashboard.pbix
├── amazon_sales.xlsx
├── README.md
└── LICENSE
```

## 🚀 Getting Started

1. Clone the repository

   ```
   git clone https://github.com/VikasVishwakarma-01/Amazon_Sales_Dashboard.git
   ```

2. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/)
3. Open `Amazon_Sales_Dashboard.pbix`
4. Refresh the data (if required)
5. Explore the dashboard using the filter panel

## 📄 License

This project is licensed under the terms specified in the LICENSE file.
