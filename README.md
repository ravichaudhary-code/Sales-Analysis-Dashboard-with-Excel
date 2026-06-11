# 📊 Sales Performance Dashboard | Excel

## 🚀 Project Overview

This project focuses on analyzing **42,000+ sales transaction records** using Microsoft Excel. The objective was to transform raw sales data into an interactive dashboard that provides actionable business insights on sales performance, profitability, customer channels, and regional trends.

The project demonstrates Excel skills including **VLOOKUP, Pivot Tables, KPI Cards, Slicers, Data Cleaning, and Dashboard Design**.

---

## 📁 Dataset Information

The original data was distributed across **4 separate tables**:

1. Sales Orders
2. Products
3. Customers
4. Region

### Data Integration Process

To create a unified dataset:

- Merged data from multiple sheets using **VLOOKUP**
- Created a consolidated master table containing all required fields
- Final dataset size: **42,000+ records**

---

## 🧹 Data Cleaning & Transformation

Performed the following preprocessing steps:

- Removed duplicate records
- Checked and handled missing values
- Standardized date formats
- Verified numerical fields
- Created calculated columns

### Calculated Fields

| Field | Formula |
|---------|---------|
| Profit | Sales - Cost |
| Profit Margin % | Profit / Sales |
| Year | YEAR(OrderDate) |
| Month | TEXT(OrderDate,"mmmm") |
| Month Number | MONTH(OrderDate) |

---

## 📈 Key Performance Indicators (KPIs)

The dashboard includes the following KPIs:

- 💰 Total Sales
- 📊 Total Profit
- 📦 Total Orders
- 🛒 Total Quantity Sold
- 📈 Profit Margin %

---

## 📊 Dashboard Visualizations

### 1️⃣ Monthly Sales Trend
- Line Chart
- Tracks sales performance over time

### 2️⃣ Top 10 States by Sales
- Horizontal Bar Chart
- Identifies highest revenue-generating states

### 3️⃣ Sales by Channel
- Donut Chart
- Compares sales contribution by:
  - Wholesale
  - Distributor
  - Export

### 4️⃣ Product Performance Analysis
- Column Chart
- Shows top-performing products/categories

### 5️⃣ Profit by State
- Bar Chart
- Highlights profitable regions

### 6️⃣ Warehouse Performance
- Column Chart
- Compares sales across warehouses

---

## 🎛 Interactive Features

Added dynamic slicers for:

- Year
- State
- Channel
- Category
- Warehouse

Users can filter the dashboard and instantly update all charts and KPIs.

---

## 🛠 Tools Used

- Microsoft Excel
- VLOOKUP
- Pivot Tables
- Pivot Charts
- KPI Cards
- Slicers
- Conditional Formatting

---

## 📷 Dashboard Preview

### Main Dashboard

<img width="963" height="413" alt="image" src="https://github.com/user-attachments/assets/442a52e8-e174-4b15-a18f-0926b8aad6d1" />


---

## 🔍 Business Insights Generated

- Identified top-performing states contributing maximum revenue
- Analyzed channel-wise sales contribution
- Tracked monthly sales growth trends
- Evaluated warehouse performance
- Identified high-profit product categories
- Monitored overall profit margin

---

## 📂 Project Structure

```
Sales-Performance-Dashboard/
│
├── Dataset/
│   ├── Sales_Orders.xlsx
│   ├── Products.xlsx
│   ├── Customers.xlsx
│   └── Region.xlsx
│
├── Dashboard/
│   └── Sales_Performance_Dashboard.xlsx
│
├── Images/
│   └── dashboard.png
│
└── README.md
```

---

## 🎯 Project Outcome


Successfully transformed raw sales data into an interactive Excel dashboard capable of tracking business performance through KPIs, visualizations, and dynamic filtering, helping stakeholders make data-driven decisions.

---

## 👨‍💻 Author

**Ravi Prakash Chaudhary**

📧 Email: 26ravichaudhary@gmail.com

🔗 LinkedIn: https://www.linkedin.com/in/ravi-chaudhary-8ab3a1233/

🔗 https://github.com/ravichaudhary-code/Sales-Analysis-Dashboard-with-Excel/new/main?filename=README.md

---
⭐ If you found this project useful, feel free to star the repository.
