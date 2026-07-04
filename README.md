# E-Commerce Exploratory Data Analysis (EDA) Pipeline

## 📌 Project Overview
This repository contains the official milestone submission for **Project 2** of the **DecodeLabs Data Analytics Internship**. The purpose of this phase is to construct an analytical Exploratory Data Analysis framework to interrogate a 1,200-row e-commerce transaction dataset, extracting distribution shapes, identifying revenue outliers, and establishing structural data logic before applying predictive models.

## 📂 Project Structure
* `eda_project2.ipynb`: Python execution notebook containing calculations, statistical logic checks, and data visualization.
* `DecodeLabs_Project2_Report.pdf`: Final formal business intelligence report detailing analytical findings and operational recommendations.

## 🧪 Analytical Framework Covered
1. **Descriptive Baseline Statistics:** Implemented data summary calculations to isolate the Count, Minimum, Maximum, and Interquartile benchmarks (Q1, Median, Q3).
2. **Distribution & Anomaly Diagnostics:** Tested the operational variance between Calculated Mean vs. True Median values to assess data skewness.
3. **Outlier Filtering Logic:** Programmed the standard mathematical Interquartile Range (IQR) rule to automatically tag transaction anomalies.

## 📈 Core Insights
* **Symmetrical Metrics:** `Quantity`, `UnitPrice`, and `ItemsInCart` show stable, balanced geometric structures where the Mean serves as a reliable center of gravity.
* **Right-Skewed Metric:** `TotalPrice` exhibits high anomaly variance (Mean: $1,053.97 vs Median: $823.62), making the Median the required robust indicator.
* **Outlier Verdict:** The data isolated 8 significant high-revenue transaction outliers driven by basket-stacking compounding effects (high item volume paired with high unit prices).
