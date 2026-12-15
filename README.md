# 🛒 E-commerce Sales Dashboard (Power BI)

An interactive Power BI dashboard that analyzes e-commerce sales performance across categories, customers, states, payment modes, and time periods.

![E-commerce Sales Dashboard](Sales_Dashboard.png)
## 📌 Project Overview

This dashboard helps business users understand **what is selling, where, to whom, and how much profit it generates**. It turns raw order data into clear visuals so decisions on inventory, pricing, and regional focus can be made quickly.

## 🎯 Objectives

- Track overall sales, quantity, profit, and average order value (AOV)
- Identify top-performing categories, sub-categories, customers, and states
- Analyze monthly profit trends and spot loss-making months
- Understand customer payment preferences

## 📊 Key Metrics (KPIs)

| Metric | Value |
|--------|-------|
| Total Amount (Sales) | 438K |
| Total Quantity | 5,615 |
| Total Profit | 37K |
| Average Order Value (AOV) | 121.01 |

## 🔍 Dashboard Visuals

- **Sum of Quantity by Category** – Donut chart showing category share (largest category ≈ 62.6% of quantity)
- **Sum of Amount by Customer Name** – Top customers by sales, colored by profit
- **Sum of Amount by State** – Sales by state (Maharashtra, Madhya Pradesh, Uttar Pradesh, Delhi)
- **Sum of Quantity by Payment Mode** – COD, UPI, Debit Card, Credit Card split
- **Profit by Month** – Monthly profit trend showing both profit and loss months
- **Sum of Profit by Sub Category** – Printers, Bookcases, Saree, Accessories, Tables
- **Slicers** – Filter by Quarter (Qtr 1–4) and State

## 💡 Key Insights

- **Maharashtra** is the highest-selling state, followed by Madhya Pradesh.
- **COD (Cash on Delivery)** is the most used payment mode (~43.7%), followed by UPI (~20.6%).
- **Printers** generate the highest profit among sub-categories, followed by Bookcases.
- Profit is strongest in **January–March and November**, while **May, July, September, and December** show losses.
- One category contributes over 60% of total quantity sold.

## 🛠️ Tools & Technologies

- **Power BI Desktop** – data modeling and visualization
- **DAX** – measures such as Profit, AOV, Total Quantity
- **Power Query** – data cleaning and transformation
- [Excel / CSV – source data]

## 📁 Repository Structure

```
├── E-commerce_Sales_Dashboard.pbix   # Power BI file
├── data/                             # Dataset (CSV/Excel)
├── images/                           # Dashboard screenshots
└── README.md
```

## ▶️ How to Use

1. Clone this repository
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   ```
2. Open the `.pbix` file in **Power BI Desktop**
3. Use the **Quarter** and **State** slicers to explore the data

## 🧮 Sample DAX Measures

```DAX
Total Profit = SUM(Orders[Profit])
Total Quantity = SUM(Orders[Quantity])
AOV = DIVIDE(SUM(Orders[Amount]), DISTINCTCOUNT(Orders[OrderID]))
```

## 📈 Future Improvements

- Add year-over-year comparison
- Add customer segmentation
- Publish to Power BI Service for live sharing

## 👤 Author

**[Pratiksha Badakh]**
