
# 📊 Customer Behavior Analysis

### Turning Customer Data into Meaningful Business Insights

An end-to-end Data Analytics project focused on understanding customer purchasing patterns, spending behaviour, subscription trends, and product preferences using **Python, SQL, and Power BI**.

---

## 📌 Table of Contents

- [Project Overview](#-project-overview)
- [Project Objectives](#-project-objectives)
- [Tools and Technologies](#-tools-and-technologies)
- [Project Workflow](#-project-workflow)
- [Exploratory Data Analysis](#-exploratory-data-analysis-eda)
- [SQL Analysis](#-sql-analysis)
- [Power BI Dashboard](#-power-bi-dashboard)
- [Key Findings](#-key-findings)
- [Business Improvement Opportunities](#-business-improvement-opportunities)
- [Project Structure](#-project-structure)
- [Conclusion](#-conclusion)

---

## 📖 Project Overview

The objective of this project is to analyze customer shopping behaviour and identify meaningful patterns from purchasing data.

The analysis explores customer demographics, purchase amounts, product categories, subscription status, discounts, and customer loyalty.

The project follows a complete analytics workflow, from data exploration to business insights and dashboard visualization.

## 🎯 Project Objectives

- Understand customer purchasing behaviour.
- Identify popular product categories.
- Analyze customer spending patterns.
- Explore subscription and discount trends.
- Segment customers based on previous purchases.
- Develop an interactive Power BI dashboard.
- Identify potential business improvement opportunities.

## 🛠️ Tools and Technologies

| Tool | Purpose |
|---|---|
| Python | Data exploration and analysis |
| Jupyter Notebook | Exploratory Data Analysis |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Matplotlib / Seaborn | Data visualization |
| SQL | Business analysis |
| MySQL | Query execution |
| Power BI | Dashboard development |

## 🔄 Project Workflow

```text
Raw Dataset
     ↓
Data Exploration
     ↓
Data Cleaning
     ↓
Exploratory Data Analysis
     ↓
SQL Business Analysis
     ↓
Power BI Dashboard
     ↓
Insights & Recommendations
```

## 🐍 Exploratory Data Analysis (EDA)

Performed EDA using Python and Jupyter Notebook.

Activities included:

- Understanding dataset structure.
- Checking data types and statistical summaries.
- Identifying missing values.
- Checking duplicate records.
- Exploring customer demographics.
- Analyzing purchasing patterns.
- Creating visualizations to identify trends.

### Missing Value Analysis

Used Pandas to identify missing values:

```python
df.isnull().sum()
```

The analysis identified 37 missing values in the `Review_Rating` column.

## 💻 SQL Analysis

Used SQL to investigate business questions and customer purchasing patterns.

### Key SQL Concepts Used

- SELECT and WHERE
- GROUP BY and ORDER BY
- Aggregate Functions
- CASE WHEN
- Subqueries
- Common Table Expressions (CTEs)
- Window Functions
- ROW_NUMBER()

### Business Questions Explored

1. Do subscribed customers spend more?
2. Which products have the highest discount rates?
3. How can customers be segmented into New, Returning, and Loyal?
4. What are the top 3 purchased products within each category?
5. Which customers make above-average purchases using discounts?
6. Which product categories have the highest qualifying purchase counts?

## 📊 Power BI Dashboard

Developed a Customer Behavior Dashboard to visualize important business metrics and purchasing patterns.

### Dashboard Highlights

- Total Customers: 3.9K
- Average Purchase Amount: $59.76
- Average Review Rating: 3.75
- Subscription Status Distribution
- Revenue by Product Category
- Sales by Product Category
- Revenue by Age Group
- Sales by Age Group

## 🔍 Key Findings

Based on the analysis of 3,900 customer records:

- 73% of customers were non-subscribers.
- Clothing generated the highest revenue.
- Young adults contributed the highest revenue among the displayed age groups.
- Identified 839 discounted-purchase records with purchase amounts equal to or above the overall average. All qualifying records belonged to male customers.
- Category distribution of these 839 records:
  - Clothing: 378
  - Accessories: 257
  - Footwear: 144
  - Outerwear: 60

### Customer Segmentation

| Customer Segment | Count |
|---|---:|
| Loyal | 3,116 |
| Returning | 701 |
| New | 83 |

## 💡 Business Improvement Opportunities

Based on the observations, the following opportunities were identified:

1. **Subscription Growth:** Encourage more customers to subscribe through attractive benefits.
2. **Product Strategy:** Optimize inventory based on category performance.
3. **Targeted Marketing:** Develop campaigns based on customer age groups and preferences.
4. **Discount Optimization:** Evaluate discount effectiveness and spending patterns.
5. **Customer Retention:** Introduce personalized offers and loyalty programs.

## 🏁 Conclusion

This project provided practical experience in the complete Data Analytics process, from exploring raw data to identifying patterns and presenting insights through an interactive dashboard.

It strengthened my understanding of Python, SQL, Power BI, and analytical thinking.

---

## 👩‍💻 Author

**Krishita Singh**

Aspiring Data Analyst | Data Scientist | Data Science Student

📌 Skills: Python | SQL | Power BI | Data Analytics

---

⭐ If you find this project interesting, feel free to explore the repository!
