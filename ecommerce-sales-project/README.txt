# E-commerce Sales Data Analysis Project

## 📌 Objective
The goal of this project is to analyze an e-commerce dataset to understand sales trends, identify the most profitable categories, and evaluate the impact of discounts on overall profit.

## 📊 Dataset Source
The dataset contains 12 records of sales transactions, including Order Date, Category, Region, Sales, Quantity, Discount, and Profit. (The data was generated and embedded directly into the notebook to ensure reproducibility without external downloads).

## ⚙️ Data Preparation Steps
1. **Data Understanding:** Checked shape, columns, data types, and missing values.
2. **Cleaning:** Removed duplicates, handled missing values (replaced NaN in 'Sales' with the mean), and converted 'Order_Date' to datetime format.
3. **Transformation (1):** Created a new column `Profit_Margin` = (Profit / Sales) * 100.
4. **Transformation (2):** Extracted the `Month` from the order date for time-series analysis.
5. **Aggregation:** Grouped the data by `Category` to sum Sales and Profit.

## 📈 Key Visual Findings
1. **Sales by Category:** Electronics generates the highest revenue, followed by Furniture.
2. **Sales Trend:** Sales peaked in May 2023 and dipped in February.
3. **Discount vs Profit:** Higher discounts negatively impact profit margins, especially for the Furniture category.

## 👥 Team Contributions
*   **Student 1 (اسمك الأول):** Wrote the Python code, data cleaning, and transformations.
*   **Student 2 (اسم زميلك):** Created the visualizations and wrote the interpretations.
*   **Student 3 (اسم زميلك):** Managed the GitHub repository, README file, and presentation preparation.
