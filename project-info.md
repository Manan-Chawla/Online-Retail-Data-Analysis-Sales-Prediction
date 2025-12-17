# 📊 Online Retail Data Analysis & Sales Prediction

## Overview

This project demonstrates an **end‑to‑end data analytics workflow** on an online retail dataset, covering data cleaning, exploratory data analysis (EDA), feature engineering, visualization, and predictive modeling.

The objective is to **analyze sales patterns** and **build a regression model** to understand how pricing and temporal features influence product quantity sold.

This repository is designed to reflect the work of a **professional Data Analyst / Junior Data Scientist**, with a strong focus on clarity, business insights, and reproducibility.

---

## Dataset

* **Source:** Online Retail transactional data
* **Key Fields:**

  * `InvoiceNo`
  * `StockCode`
  * `Description`
  * `Quantity`
  * `InvoiceDate`
  * `UnitPrice`
  * `CustomerID`
  * `Country`

---

## Data Cleaning & Preprocessing

To ensure data quality and reliable analysis, the following steps were performed:

* Removed transactions with **negative or zero quantities**
* Filtered out **invalid unit prices**
* Dropped records with missing `CustomerID`
* Created additional **time‑based features**:

  * Hour of purchase
  * Day of week
  * Month
* Calculated **TotalPrice** per transaction

These steps helped eliminate noise and improved model stability.

---

## Exploratory Data Analysis (EDA)

Several visual analyses were conducted to uncover meaningful business insights:

### 📈 Sales Trends Over Time

* Daily sales aggregation highlights seasonal and demand patterns
* Helps identify peak sales periods

### ⏰ Hourly Sales Distribution

* Reveals customer purchasing behavior by time of day
* Useful for staffing and marketing decisions

### 💰 Price vs Quantity Relationship

* Explores the relationship between unit price and quantity sold
* Provides intuition for pricing strategies

### 🏆 Top Products & Customers

* Identifies high‑revenue products
* Highlights top customers contributing to total sales

---

## Feature Engineering

For predictive modeling, the following features were used:

* `UnitPrice`
* `Month`
* `Hour`
* `DayOfWeek`

Target variable:

* `Quantity`

This combination captures both **pricing** and **temporal effects** on sales volume.

---

## Model Building

A **Regression model** was trained to predict product quantity sold.

### Model Workflow:

* Train‑test split: **80% training / 20% testing**
* Feature scaling (where applicable)
* Model evaluation using:

  * Mean Squared Error (MSE)
  * R² Score

### Model Performance Visualization

* Actual vs Predicted quantity plots
* Error distribution analysis

These evaluations help assess model accuracy and real‑world applicability.

---

## Key Insights

* Sales show clear **time‑based patterns**, especially by hour and day
* Unit price has a measurable impact on quantity sold
* A combination of pricing and temporal features can reasonably predict demand

---

## Tech Stack

* **Python**
* **Pandas & NumPy** – Data manipulation
* **Matplotlib & Seaborn** – Data visualization
* **Scikit‑learn** – Machine learning & evaluation
* **Jupyter Notebook** – Analysis & experimentation

---

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

Open the notebook:

```bash
jupyter notebook app.ipynb
```

---

## Professional Note

This project reflects my approach to data analysis:

* Clean and structured workflow
* Business‑oriented insights
* Clear visual storytelling
* Practical machine learning application

📌 **Ideal for showcasing on GitHub or LinkedIn as a Data Analyst portfolio project.**

---

## Author

**Manan Chawla**
Founder @ByteEdu Tech and Learning | Columbia University


