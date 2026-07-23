# 📊 E-Commerce Profitability Analysis

## 📌 Project Overview

BrightCart is a direct-to-consumer e-commerce company selling products across multiple categories and sales channels. Although the company generates over **$1M in revenue**, management suspects that several product categories and marketing channels are reducing overall profitability.

This project performs a complete profitability analysis by combining **order-level transaction data**, **product cost data**, and **marketing spend** to identify where the company is actually making and losing money.

The project follows a complete analytics workflow using **Python (Pandas)** for data cleaning and analysis and **Tableau** for interactive dashboard creation.

---

## 🎯 Business Questions

This analysis answers the following questions:

- Which product categories generate the highest and lowest profit margins?
- What factors drive profitability (shipping, discounts, refunds)?
- Which sales channels are the most profitable?
- How much revenue is lost because of product returns?
- Which marketing platforms deliver the highest Return on Ad Spend (ROAS)?
- Which marketing platforms should receive a 20% budget reduction?

---

## 🛠 Tech Stack

- Python
- Pandas
- NumPy
- Jupyter Notebook
- Tableau
- Excel

---

## 📂 Project Structure

```
E-Commerce-Profitability-Analysis
│
├── data
│   ├── orders.csv
│   ├── products.csv
│   └── marketing.csv
│
├── notebooks
│   └── analysis.ipynb
│
├── tableau
│   └── E-Commerce Profitability Dashboard.twb
│
├── images
│   ├── dashboard.png
│   ├── kpis.png
│   ├── category_profit.png
│   ├── sales_by_country.png
│   └── sales_by_month.png
│
├── README.md
└── requirements.txt
```

---

# 📈 Dashboard

## Executive Dashboard

![Dashboard](images/dashboard.png)

The dashboard provides a high-level overview of business performance, profitability, customer metrics, geographic sales distribution, and monthly sales trends.

---

## KPI Summary

![KPIs](images/kpis.png)

Key Performance Indicators include:

- Total Customers
- Total Orders
- Total Profit
- Return Rate

---

## Category Profitability

![Category Profit](images/category_profit.png)

The visualization compares total profit across all product categories while highlighting the overall average profit.

### Key Insights

- Electronics is the highest-performing category.
- Books generate the lowest profit.
- Electronics significantly outperform the company average.

---

## Sales by State

![Sales Map](images/sales_by_country.png)

A geographical visualization showing profit distribution across all 50 U.S. states.

---

## Monthly Sales Trend

![Monthly Sales](images/sales_by_month.png)

Monthly sales trend showing seasonality and sales performance throughout the year.

---

# 📊 Analysis Performed

## Data Validation

- Checked missing values
- Verified cost calculations
- Confirmed profit calculations
- Validated total costs

---

## Category Profitability

Calculated:

- Revenue
- Total Cost
- Profit
- Profit Margin
- Shipping %
- Discount %
- Refund %

---

## Channel Performance

Compared:

- Profit per Order
- Average Order Value
- Platform Fees
- Return Rate

Across:

- Website
- Mobile App
- Marketplace
- Social Commerce

---

## Marketing Performance

Calculated:

- Return on Ad Spend (ROAS)
- Cost per Click (CPC)
- Cost per Acquisition (CPA)

Identified underperforming marketing channels.

---

## Business Recommendations

Based on the analysis:

- Focus inventory and promotions on high-profit categories such as Electronics.
- Reduce shipping costs in low-margin categories.
- Increase investment in high-performing marketing platforms.
- Reduce spending on campaigns with consistently low ROAS.
- Monitor product returns to improve profitability.

---

# 📁 Dataset

The project uses three datasets:

- Orders Dataset
- Product Catalog
- Marketing Spend Dataset

---

# 🚀 How to Run

Clone the repository

```bash
git clone https://github.com/yourusername/E-Commerce-Profitability-Analysis.git
```

Install dependencies

```bash
pip install -r requirements.txt
```

Open

```
analysis.ipynb
```

Open the Tableau workbook

```
tableau/E-Commerce Profitability Dashboard.twb
```

---

# 📌 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Business Analytics
- Financial Analysis
- Marketing Analytics
- Tableau Dashboard Design
- Data Visualization
- KPI Reporting
- Business Recommendations

---

# ⭐ Future Improvements

- Predictive sales forecasting
- Customer segmentation
- Customer Lifetime Value (CLV) analysis
- Interactive Tableau filters
- Profit forecasting using Machine Learning