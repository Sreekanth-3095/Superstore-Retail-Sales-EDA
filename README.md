# Superstore Retail Sales – Exploratory Data Analysis

## Project Overview

This project focuses on analyzing Superstore retail sales data using Python.

The objective is to understand customer purchasing behaviour, sales trends, product category performance, regional performance, and the relationship between discounts and profitability.

## Tools and Technologies

- Python
- Pandas
- Matplotlib
- Jupyter Notebook

## Project Objectives

- Analyze customer purchasing volume.
- Identify monthly sales seasonality.
- Evaluate category-wise sales and profitability.
- Compare regional business performance.
- Analyze discount sensitivity.
- Identify loss-making transactions.
- Develop actionable business recommendations.

## Data Cleaning

- Removed 806 unwanted rows containing incomplete sales information.
- Handled missing values.
- Checked duplicate records.
- Converted date columns into datetime format.
- Converted Quantity into integer format.

Final dataset: 9,994 rows and 21 columns.

## Key Business Findings

1. November recorded the highest monthly sales from 2015 to 2018.
2. Higher discount levels were strongly associated with negative profitability.
3. Technology generated the highest total sales and profit.
4. The West region recorded the highest sales and profit.
5. Consumer customers contributed the highest total sales.
6. Higher sales did not always result in higher monthly profit.
7. Identified 1,871 loss-making sales records.
## Visualizations

The following charts were created using Matplotlib to understand sales trends, profitability, discount sensitivity, and regional performance.

### 1. Monthly Sales Trend

![Monthly Sales Trend](Visualizations/monthly_sales_trend.png)

### 2. Average Profit by Discount Across Categories

![Discount Category Profit](Visualizations/discount_category_profit.png)

### 3. Discount vs Profit Relationship

![Discount vs Profit](Visualizations/discount_vs_profit.png)

### 4. Total Sales by Product Category

![Category Sales](Visualizations/category_sales.png)

### 5. Total Profit by Product Category

![Category Profit](Visualizations/category_profit.png)

### 6. Total Sales by Region

![Regional Sales](Visualizations/regional_sales.png)

### 7. Total Profit by Region

![Regional Profit](Visualizations/regional_profit.png)


## Project Deliverable

The complete analysis is available in:

`Notebooks/Superstore_EDA.ipynb`

## Author

Sandagiri Sreekanth
