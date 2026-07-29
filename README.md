# Task 1: Data Cleaning and Preprocessing - Iris Dataset

**Intern Name:** Deepak Verma  
**Company:** Codveda Technologies  
**Domain:** Data Analytics Internship  
**Tools Used:** Python, Pandas, NumPy  

---

## 📌 Tast 1 Overview
This project focuses on cleaning, preprocessing, and engineering features for the raw Iris dataset. The primary objective is to handle missing values, remove duplicates, standardize inconsistent formatting, and prepare a clean dataset ready for analytical modeling and dashboard visualization.

---

## 🛠️ Data Cleaning & Preprocessing Steps

1. **Column Standardization:** Cleaned column headers by removing whitespaces, converting to lowercase, and replacing dots/spaces with underscores (`_`).
2. **Duplicate Removal:** Identified and dropped duplicate records to maintain data integrity.
3. **Missing Value Imputation:** Checked for null values across numeric columns and imputed them using the column median.
4. **Categorical Consistency:** Standardized the `species` column values into lowercase string format.
5. **Feature Engineering:**
   - **Ratios:** Calculated `sepal_ratio` and `petal_ratio` using NumPy.
   - **Areas:** Calculated `sepal_area` and `petal_area` for richer dimensional features.

---

## 📁 Repository Structure

```text
├── iris_dataset.csv          # Raw Dataset
├── data_cleaning.ipynb       # Python Script for Cleaning
├── cleaned_iris_dataset.csv  # Output Cleaned Dataset
├── Task1_Report.pdf          # Detailed Task Report
└── README.md                 # Project Documentation
```

---

## 🚀 How to Run the Project

1. **Clone the Repository:**
   ```bash
   git clone [https://github.com/your-username/codveda-task1.git](https://github.com/your-username/codveda-task1.git)
   cd codveda-task1
   ```

2. **Install Requirements:**
   ```bash
   pip install pandas numpy
   ```

3. **Execute Cleaning Script:**
   ```bash
   python data_cleaning.py
   ```