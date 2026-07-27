# Customer Churn Analysis

An end-to-end data analytics project that explores customer churn behavior using SQL and Python. This project demonstrates the complete analytics workflow, including data extraction from a relational database, data cleaning, feature engineering, exploratory data analysis (EDA), visualization, and business insight generation.

---

## Project Overview

Customer churn is one of the most important business metrics for subscription-based companies. Understanding why customers leave helps businesses improve customer retention and increase revenue.

In this project, customer information is stored in an SQLite relational database containing multiple tables. The data is extracted using SQL, processed with Python, and analyzed through various visualizations to identify patterns and factors influencing customer churn.

---

## Project Objectives

- Extract data from a relational SQLite database
- Merge multiple tables into a unified dataset
- Clean and preprocess raw data
- Perform feature engineering
- Conduct Exploratory Data Analysis (EDA)
- Analyze customer churn patterns
- Generate meaningful business insights using visualizations

---

## Dataset

The project uses an SQLite database containing three related tables:

| Table | Description |
|--------|-------------|
| **db_customer** | Customer demographic and profile information |
| **db_subscription** | Subscription plan and billing details |
| **db_support** | Customer support interactions and service history |

The cleaned and merged dataset is exported as **churn_data.csv** for analysis.

---

## Technologies Used

| Category | Tools |
|----------|------|
| Programming Language | Python |
| Database | SQLite |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Development Environment | Jupyter Notebook |

---

## Project Workflow

```
SQLite Database
        │
        ▼
Load Multiple Tables
        │
        ▼
SQL Queries
        │
        ▼
Data Cleaning
        │
        ▼
Feature Engineering
        │
        ▼
Merge Datasets
        │
        ▼
Exploratory Data Analysis (EDA)
        │
        ▼
Data Visualization
        │
        ▼
Business Insights
```

---

## Visualizations

### Monthly Churn Trend

Shows how customer churn changes over time.

![Monthly Churn Trend](images/monthly_churn_trend.png)

---

### Churn by Subscription Plan

Compares churn across different subscription plans.

![Churn by Plan Type](images/churn_by_plan_type.png)

---

### Churn by State

Visualizes churn distribution across different states.

![Churn by State](images/churn_by_state.png)

---

### Multi-dimensional Catplot

Compares average monthly charges by plan type, gender, and churn risk.

![Catplot](images/catplot.png)

---

### Pairplot

Displays relationships between numerical variables used in the analysis.

![Pairplot](images/pairplot.png)

---

## Key Features

- SQLite Database Integration
- SQL Data Extraction
- Data Cleaning & Preprocessing
- Missing Value Handling
- Feature Engineering
- Multi-table Data Merging
- Exploratory Data Analysis (EDA)
- Statistical Data Visualization
- Business Insight Generation

---

## Business Insights

The analysis highlights several important observations:

- Customer churn varies significantly across different subscription plans.
- Monthly charges influence customer churn behavior.
- Customer support interactions provide useful indicators of churn risk.
- Churn patterns change over different time periods.
- Customer demographics and subscription details contribute to churn prediction.
- Feature engineering improves the overall analytical capability of the dataset.

---

## Project Structure

```
Customer-Churn-Analysis/
│
├── images/
│   ├── catplot.png
│   ├── churn_by_plan_type.png
│   ├── churn_by_state.png
│   ├── monthly_churn_trend.png
│   └── pairplot.png
│
├── churn_data.csv
├── customer_churn.db
├── customer_churn_analysis.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

## Installation

Clone the repository

```bash
git clone https://github.com/lakshaysukhija/Customer-Churn-Analysis
```

Move into the project directory

```bash
cd Customer-Churn-Analysis
```

Install the required libraries

```bash
pip install -r requirements.txt
```

Launch Jupyter Notebook

```bash
jupyter notebook
```

Open

```
customer_churn_analysis.ipynb
```

Run all notebook cells.

---

## Future Improvements

- Build a Machine Learning model for churn prediction
- Deploy an interactive Streamlit dashboard
- Develop a Power BI dashboard
- Automate data reporting
- Add predictive analytics and customer segmentation

---

## Author

**Lakshay Sukhija**

