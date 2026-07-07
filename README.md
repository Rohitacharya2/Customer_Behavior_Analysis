# 🛍️ Customer Shopping Behavior Analysis

> An End-to-End Data Analytics Project using **Python, PostgreSQL, SQL & Power BI**

## 📌 Overview

This project performs an **end-to-end customer shopping behavior analysis** using Python, PostgreSQL, SQL, and Power BI.

The objective is to uncover customer purchasing patterns, identify revenue-driving factors, analyze product performance, and build an interactive business dashboard for decision-making.

The complete analytics workflow includes:

- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- PostgreSQL Database Integration
- SQL Business Analysis
- Interactive Power BI Dashboard

---

## 🎯 Business Objectives

This project answers key business questions such as:

- Which gender generates the highest revenue?
- Which age groups spend the most?
- Do subscribers spend more than non-subscribers?
- What impact do discounts have on purchasing?
- Which products have the highest ratings?
- Which shipping methods lead to higher purchases?
- Who are the loyal, returning, and new customers?

---

## 📊 Dataset Information

| Feature | Value |
|----------|-------|
| Total Records | 3,900 |
| Original Columns | 18 |
| Final Columns | 19 |
| Product Categories | 4 |
| Products | 25 |
| Customer Age | 18–70 |
| Average Purchase | $59.76 |
| Average Rating | 3.75/5 |

---

## 🛠️ Tech Stack

- **Python**
  - Pandas
  - NumPy
  - SQLAlchemy
  - Psycopg2
- **Jupyter Notebook**
- **PostgreSQL**
- **SQL**
- **Power BI Desktop**

---

## 📂 Project Structure

```
Customer-Shopping-Behavior-Analysis/
│
├── data analysis.ipynb              # Data cleaning & EDA
├── world.sql                        # SQL business queries
├── customer shopping dashboard.pbix # Power BI Dashboard
├── Customer Shopping Behavior Analysis.docx
├── Customer-Shopping-Behavior-Analysis.pptx
├── README.md
└── dataset.csv
```

---

## 🔄 Project Workflow

```text
Raw Dataset
      │
      ▼
Python (EDA)
      │
      ▼
Data Cleaning
      │
      ▼
Feature Engineering
      │
      ▼
PostgreSQL Database
      │
      ▼
SQL Business Analysis
      │
      ▼
Power BI Dashboard
      │
      ▼
Business Insights
```

---

## 🧹 Data Cleaning

✔ Handled missing values

✔ Standardized column names

✔ Removed redundant columns

✔ Created SQL-friendly dataset

✔ Feature Engineering

### Engineered Features

- Age Group
- Purchase Frequency (Days)

---

## 📈 Exploratory Data Analysis

Some insights obtained during EDA:

- Male customers account for **68%** of transactions.
- Clothing contributes nearly **45%** of total purchases.
- Average purchase amount is **$59.76**.
- Review ratings average **3.75/5**.
- Blouse is the highest-selling product.

---

## 🗄️ SQL Analysis

The project answers **10 business questions** using SQL techniques including:

- GROUP BY
- Aggregate Functions
- CASE WHEN
- Subqueries
- Common Table Expressions (CTE)
- Window Functions
- ROW_NUMBER()
- Conditional Aggregation

Example:

```sql
SELECT gender,
SUM(purchase_amount) AS revenue
FROM customer
GROUP BY gender;
```

---

## 📊 Power BI Dashboard

The interactive dashboard includes:

- KPI Cards
- Revenue Analysis
- Sales Analysis
- Subscription Analysis
- Revenue by Age Group
- Revenue by Category
- Interactive Filters
- Customer Segmentation

Dashboard Filters:

- Gender
- Category
- Subscription Status
- Shipping Type

---

## 📌 Key Insights

- Clothing is the most purchased category.
- Male customers generate the majority of sales due to higher representation.
- Average transaction value is nearly **$60**.
- Customer ratings are consistently high.
- Subscribers and repeat customers contribute significantly to revenue.

---

## 🚀 Future Improvements

- Deploy dashboard to Power BI Service
- Implement RFM Customer Segmentation
- Add predictive analytics
- Build recommendation system
- Automate ETL pipeline
- Integrate real-time data

---

## 💻 How to Run

### Clone Repository

```bash
git clone https://github.com/yourusername/customer-shopping-behavior-analysis.git
```

### Install Dependencies

```bash
pip install pandas sqlalchemy psycopg2
```

### Run Notebook

```bash
jupyter notebook
```

### Execute SQL

Import the cleaned dataset into PostgreSQL and execute the SQL queries.

### Open Dashboard

Open the `.pbix` file using **Power BI Desktop**.

---

## 📸 Dashboard Preview

> Add your Power BI dashboard screenshot here.

```
images/dashboard.png
```

---

## 📚 Skills Demonstrated

- Data Cleaning
- Exploratory Data Analysis
- Feature Engineering
- SQL Query Writing
- PostgreSQL
- Database Integration
- Power BI Visualization
- Business Intelligence
- Data Storytelling

---

## 👨‍💻 Author

**Rohit Acharya**

B.Tech CSE (AI & ML)

📧 Email:rohitacharya221@gmail.com

🔗 LinkedIn:https://www.linkedin.com/in/rohit-acharya-0b1322246/


---

## ⭐ If you found this project useful

Give it a ⭐ on GitHub!
