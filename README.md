# 📊 Google Play Store Exploratory Data Analysis (EDA)

## Project Overview

This project performs an Exploratory Data Analysis (EDA) on the Google Play Store dataset using Python. The goal is to understand the dataset through descriptive statistics, data visualization, correlation analysis, and outlier detection after completing the data cleaning process.

This project was completed as part of the **DecodeLabs Data Analytics Industrial Training**.

---

## Objectives

- Explore the cleaned Google Play Store dataset.
- Perform descriptive statistical analysis.
- Analyze numerical and categorical features.
- Detect missing values and duplicate records.
- Visualize feature distributions.
- Identify potential outliers.
- Analyze correlations between numerical variables.
- Generate meaningful business insights.

---

## Dataset

The dataset contains information about Android applications available on the Google Play Store.

### Features

- App
- Category
- Rating
- Reviews
- Size
- Installs
- Type
- Price
- Content Rating
- Genres
- Last Updated
- Current Version
- Android Version

---

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook (VS Code)

---

## Exploratory Data Analysis Steps

### 1. Dataset Inspection

- Loaded the cleaned dataset
- Checked dataset dimensions
- Displayed dataset information
- Examined data types

### 2. Data Quality Check

- Verified missing values
- Confirmed there were no duplicate records

### 3. Descriptive Statistics

Calculated:

- Mean
- Median
- Mode
- Standard Deviation
- Minimum
- Maximum

### 4. Distribution Analysis

Created histograms for:

- Rating
- Reviews
- Size
- Installs
- Price

### 5. Outlier Detection

Used boxplots to identify outliers in numerical variables.

### 6. Correlation Analysis

Generated a correlation heatmap to understand relationships between numerical features.

---

## Key Findings

- The dataset contains no missing values.
- No duplicate records were found.
- Most applications have ratings between 4.0 and 4.5.
- The majority of applications are free.
- Reviews and installs are highly right-skewed.
- Reviews and installs have a positive correlation.
- Several outliers represent highly popular applications rather than incorrect data.




