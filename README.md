# Patient Health Data Cleaning & Preprocessing
Video link 🔗
https://drive.google.com/file/d/1F2_bKMtCtlqsRIasSbizqu92bMtjUXuy/view?usp=sharing

### PR2 – Data Cleaning, Missing Value Imputation & Outlier Treatment

## 📌 Project Overview

This project focuses on cleaning and preprocessing a Patient Health Records dataset using Python and statistical techniques.

The primary objective is to identify and handle missing values, detect statistical outliers, apply different imputation techniques, and prepare a structured dataset for further data analysis.

This project demonstrates practical data preprocessing techniques commonly used in real-world data analytics workflows.

## 📂 Dataset Information

- **Total Records:** 500
- **Total Columns:** 9
- **Domain:** Healthcare / Patient Health Records

### Dataset Features

| Column | Description |
|---|---|
| patient_id | Unique patient identifier |
| age | Patient age |
| gender | Patient gender |
| region | Patient region |
| bmi | Body Mass Index |
| blood_pressure | Blood pressure |
| cholesterol | Cholesterol level |
| glucose | Glucose level |
| disease_risk | Disease risk indicator |

## 🛠️ Technologies & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
- Scikit-learn
- Jupyter Notebook

## 🔍 Project Workflow

### Part A: Handling Missing Values

Identified missing values and applied different imputation techniques.

**Techniques Implemented:**

1. Mean Imputation
2. Median Imputation
3. Most Frequent Imputation
4. Random Sample Imputation
5. Missing Value Indicators
6. KNN Imputation
7. MICE (Multiple Imputation by Chained Equations)

### Part B: Outlier Detection & Treatment

Applied statistical methods to identify and handle extreme values in numerical columns.

**Methods Implemented:**

1. Z-Score Method
2. Interquartile Range (IQR) Method
3. Percentile Method
4. Winsorization Technique

Winsorization was used to limit the influence of extreme values without removing entire observations.

### Part C: Final Dataset Preparation

Prepared the final dataset using:

- MICE Imputation for numerical columns.
- Most Frequent Imputation for categorical columns.
- Removal of records with missing disease risk values.

## 📊 Key Learning Outcomes

- Understanding real-world data quality issues.
- Identifying and analyzing missing values.
- Applying multiple imputation techniques.
- Understanding numerical and categorical data preprocessing.
- Detecting outliers using statistical methods.
- Comparing data before and after outlier treatment.
- Preparing structured datasets for further analysis.

## 📁 Project Structure

```text
Data-Cleanser-PR2/
│
├── Data Cleanser Pr_2.ipynb
│
├── patient_health_records_requested_columns.csv
│
└── README.md
```

## ▶️ How to Run This Project

**Step 1:** Clone or download this repository.

**Step 2:** Install the required libraries.

```bash
pip install pandas numpy matplotlib seaborn scipy scikit-learn jupyter
```

**Step 3:** Open Jupyter Notebook.

```bash
jupyter notebook
```

**Step 4:** Open `Data Cleanser Pr_2.ipynb`.

**Step 5:** Update the dataset file path according to your system and execute the notebook cells.

## 🎯 Conclusion

This project provided practical experience in data cleaning and preprocessing using Python.

By implementing multiple missing value imputation techniques and statistical outlier detection methods, the project demonstrates how raw healthcare data can be prepared for reliable downstream analysis.

---

## 👨‍💻 Author

**Nitin Singh**

Aspiring Data Analyst

**Skills:** Python | SQL | Microsoft Excel | Power BI | Data Analysis

---

⭐ If you find this project useful, feel free to explore the repository.
