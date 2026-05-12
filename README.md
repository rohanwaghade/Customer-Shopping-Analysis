# Customer Shopping Behavior Analytics

## Project Overview
This project analyzes customer shopping behavior using Python, SQL, and Power BI. The objective is to identify customer purchasing trends, top-performing product categories, seasonal sales patterns, payment preferences, and the impact of discounts on customer spending.

The project includes:
- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- SQL Business Queries
- Power BI Interactive Dashboard
- Business Insights and Recommendations

---

# Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SQL (SQLite)
- Power BI
- Jupyter Notebook

---

# Dataset Information
The dataset contains customer shopping behavior data including:
- Customer demographics
- Product categories
- Purchase amount
- Payment methods
- Review ratings
- Seasonal sales
- Discount usage
- Shipping types
- Subscription status

---

# Business Questions Solved
1. Which product category generates the highest revenue?
2. Which season has the highest sales?
3. Which payment method is most preferred by customers?
4. Does discount usage increase purchase amount?
5. Which customer segment spends the most?
6. What is the average purchase amount?
7. Which shipping type is most used?

---

# Python Analysis
The project uses Python for:
- Data cleaning
- Data preprocessing
- Exploratory data analysis
- Visualization generation

---

# SQL Analysis
SQL queries were used to analyze business metrics such as:
- Total Revenue
- Top Categories
- Seasonal Sales
- Customer Spending
- Payment Method Usage

Example SQL Query:

```sql
SELECT Category,
SUM(Purchase_Amount_USD) AS Revenue
FROM shopping
GROUP BY Category
ORDER BY Revenue DESC;
```

---

# Power BI Dashboard
The Power BI dashboard includes:

## Dashboard Pages
### 1. Sales Overview
- Total Revenue KPI
- Average Purchase KPI
- Revenue by Category
- Seasonal Sales Trend

### 2. Customer Insights
- Gender Distribution
- Age Analysis
- Subscription Status

### 3. Marketing & Discounts
- Discount Impact Analysis
- Payment Method Distribution
- Shipping Type Analysis

---

# Key Insights
- Clothing category generated the highest revenue.
- Winter season showed peak sales.
- Customers using discounts spent more on average.
- Credit Card was the most preferred payment method.
- Subscribed customers made more frequent purchases.

---

# Project Structure

```text
customer-shopping-analysis/
│
├── data/
│   └── customer_shopping_behavior.csv
│
├── notebooks/
│   └── analysis.ipynb
│
├── sql/
│   └── queries.sql
│
├── dashboard/
│   └── customer_shopping_dashboard.pbix
│
├── visuals/
│
├── README.md
├── requirements.txt
└── analysis.py
```

---

# How to Run the Project

## Step 1 — Install Requirements

```bash
pip install -r requirements.txt
```

## Step 2 — Run Jupyter Notebook

```bash
jupyter notebook
```

## Step 3 — Open Power BI Dashboard

Open:
customer_shopping_dashboard.pbix

---

# Future Improvements
- Customer Segmentation using Machine Learning
- Sales Forecasting
- Streamlit Web Application
- Recommendation System

---

# Conclusion
This project demonstrates end-to-end Data Analytics skills including data preprocessing, SQL analysis, visualization, dashboard creation, and business insight generation using real-world customer shopping data.
