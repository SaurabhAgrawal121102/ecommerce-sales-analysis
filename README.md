# E-Commerce Sales Analysis

An end-to-end data analytics project analyzing e-commerce sales, customers, profitability, returns, and regional/category performance using **Python, SQL, and Power BI**.

## 📌 Project Overview

This project follows a complete data analytics workflow:

**Data Understanding → Data Cleaning → Exploratory Data Analysis → Customer Analysis → SQL Analysis → Business Findings → Power BI Dashboard**

The objective is to turn raw e-commerce transaction data into actionable business insights around revenue, profitability, customer behavior, returns, categories, regions, and payment methods.

---

## 🎯 Business Questions

The analysis focuses on questions such as:

- How is overall sales performance changing over time?
- Which product categories generate the most revenue and profit?
- Which categories or segments contribute to losses?
- Which regions generate the most revenue?
- What are the customer purchasing and repeat-order patterns?
- What is the overall return rate and which categories have higher returns?
- Which payment methods are most frequently used?
- How do discounts, delivery time, and other factors relate to business performance?

---

## 🛠️ Tools & Technologies

| Tool | Purpose |
|---|---|
| Python | Data cleaning, EDA, customer analysis |
| Pandas | Data manipulation and analysis |
| NumPy | Numerical analysis |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL | Business-oriented data analysis |
| Power BI | Interactive dashboard and visualization |
| Jupyter Notebook | Analysis environment |
| Git & GitHub | Version control and portfolio presentation |

---

## 📂 Project Structure

```text
Project_01_Ecommerce_Sales_Analysis/
│
├── Dashboard/
│   └── Ecommerce_Sales_Dashboard.pbix
│
├── Data/
│   └── Ecommerce Sales.csv
│
├── Images/
│   ├── Customer & Returns.png
│   ├── Executive Summary.png
│   ├── Profitability Analysis.png
│   └── Sales & Category Analysis.png
│
├── Notebooks/
│   ├── 01_data_understanding.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_eda.ipynb
│   ├── 04_customer_analysis.ipynb
│   └── 05_Findings.ipynb
│
├── SQL_Notebooks/
│   └── sql_analysis.ipynb
│
├── .gitignore
├── requirements.txt
└── README.md
```

> File names in the structure above may differ slightly from the local project files.

---

## 📊 Dataset Overview

The dataset contains **34,500 e-commerce orders** across **17 columns**, covering order details, customers, products, payments, delivery, returns, revenue, shipping, profitability, age, and gender.

### Main fields

- `order_id`
- `customer_id`
- `product_id`
- `category`
- `price`
- `discount`
- `quantity`
- `payment_method`
- `order_date`
- `delivery_time_days`
- `region`
- `returned`
- `total_amount`
- `shipping_cost`
- `profit_margin`
- `customer_age`
- `customer_gender`

The analysis covers orders from **September 2023 to September 2025**.

---

## 🔎 Analysis Workflow

### 1. Data Understanding
Initial inspection of:

- Dataset dimensions
- Columns and data types
- Missing values
- Duplicate records
- Basic statistical characteristics
- Date range and categorical variables

### 2. Data Cleaning

The cleaning stage includes:

- Data type corrections
- Date conversion
- Missing-value checks
- Duplicate checks
- Validation of key analytical columns

### 3. Exploratory Data Analysis

The EDA examines:

- Revenue and order trends
- Category performance
- Regional performance
- Payment methods
- Quantity distribution
- Delivery times
- Discounts
- Profitability
- Returns

### 4. Customer Analysis

Customer-level analysis covers:

- Unique customers
- Orders per customer
- Revenue per customer
- Average order value
- Repeat customer behavior
- Customer purchasing patterns

### 5. SQL Analysis

SQL is used to answer business questions through:

- Aggregations
- GROUP BY analysis
- Filtering
- Sorting
- Conditional logic
- Customer-level analysis
- Category and regional analysis
- Profitability analysis

### 6. Power BI Dashboard

The final dashboard presents the analysis through multiple views:

- Executive Summary
- Sales & Category Analysis
- Profitability Analysis
- Customer & Returns

---

## 📈 Key Findings

Some important findings from the analysis include:

- **34,500** total orders were analyzed.
- **7,903** unique customers were identified.
- Total revenue was approximately **5.87M**.
- Total profit was approximately **970K**.
- Average order value was approximately **170**.
- Overall return rate was approximately **5.52%**.
- Electronics generated the largest share of revenue, approximately **56.6%**.
- South generated the largest regional revenue share at approximately **22.1%**.
- Credit Card was the most frequently used payment method.
- Grocery was the only category with negative total profit in the analyzed data.
- Fashion had the highest category return rate at approximately **8.28%**.

These findings are descriptive results from the analyzed dataset and are presented for business analysis purposes.

---

## 📊 Dashboard Preview

The Power BI dashboard contains four main analytical views:

### Executive Summary

![Executive Summary](Images/Executive%20Summary.png)

### Sales & Category Analysis

![Sales & Category Analysis](Images/Sales%20%26%20Category%20Analysis.png)

### Profitability Analysis

![Profitability Analysis](Images/Profitability%20Analysis.png)

### Customer & Returns

![Customer & Returns](Images/Customer%20%26%20Returns.png)

---

## 💡 Business Value

This project demonstrates how raw transactional data can be transformed into a structured business intelligence solution.

The workflow combines:

**Python → SQL → Power BI**

to support analysis of:

- Revenue growth
- Product/category performance
- Profitability
- Customer behavior
- Returns
- Regional performance
- Operational patterns

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd Project_01_Ecommerce_Sales_Analysis
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Open Jupyter Notebook

```bash
jupyter notebook
```

Open the notebooks inside the `Notebooks` and `SQL_Notebooks` folders.

### 4. Power BI

Open:

```text
Dashboard/Ecommerce_Sales_Dashboard.pbix
```

in Power BI Desktop to explore the interactive dashboard.

---

## 👤 Project Author

**Md Asad**

Aspiring Data Analyst | Python | SQL | Power BI | Excel

GitHub: https://github.com/mdasad-analytics

LinkedIn: https://www.linkedin.com/in/md-asad-20811028/
