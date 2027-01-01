# 🏥 Data Cleansing: Patient Health Records

Handling missing values and outliers in a patient health dataset, to prepare it for predicting **disease risk**.

![Python](https://img.shields.io/badge/Python-3.10%2B-blue) ![pandas](https://img.shields.io/badge/pandas-data-150458) ![scikit-learn](https://img.shields.io/badge/scikit--learn-ML-F7931E)

## 🎯 Goal
Load the data, find missing values and extreme readings, fix them and save a clean dataset.
The target is `disease_risk` (1 = high risk, 0 = low risk), a binary classification problem.

---
# 🎥 Video Explanation

[![Watch the video](https://img.youtube.com/vi/hGUGVRVwXQM/hqdefault.jpg)](https://youtu.be/hGUGVRVwXQM)

**[▶️ Or click here to watch directly](https://youtu.be/hGUGVRVwXQM)**

## 📁 Project Structure
```
Data-Cleanser/
├── Data/
│   ├── Cleaned_Data/
│   │   └── cleaned_patient_health_records.csv
│   └── patient_health_records.csv
├── images/
│   ├── 01_missing_values.png
│   ├── 02_mean_median_bmi.png
│   ├── 03_imputation_rmse.png
│   ├── 04_outliers_before.png
│   ├── 05_outliers_after.png
│   ├── 06_cleaned_distributions.png
│   └── 07_correlation_heatmap.png
├── Data_Cleanser_PR.ipynb
├── Data_Cleanser_Report.pdf
├── README.md
├── Theory_Concepts.pdf

```

## 🗂️ Dataset
A **synthetic** dataset with 5,000 rows and 9 columns, made for learning. It is not real medical data.

| Group | Columns |
|---|---|
| Patient details | patient_id, age, gender, region |
| Health readings | bmi, blood_pressure, cholesterol, glucose |
| Target | disease_risk |

## 🧩 Part A: Missing Values
![Missing values](images/01_missing_values.png)

| Column | Missing | Final fix |
|---|---|---|
| cholesterol | 550 (11%) | MICE |
| bmi | 450 (9%) | MICE |
| glucose | 400 (8%) | MICE |
| age | 300 (6%) | MICE |
| region | 250 (5%) | Mode (North) |
| gender | 200 (4%) | Mode (Male) |

**Techniques tried:** Mean, Median, Most Frequent, Missing Indicator + Random Sample, KNN and MICE.

![Mean and median imputation](images/02_mean_median_bmi.png)

### Method comparison (RMSE, lower is better)
10% of the known numeric values were hidden, filled again and compared with the real values.

| Method | age | blood_pressure | bmi | cholesterol | glucose |
|---|---|---|---|---|---|
| **MICE** | **15.69** | **21.33** | **5.21** | **28.67** | **40.42** |
| Mean | 19.49 | 23.90 | 5.45 | 32.94 | 41.12 |
| Median | 19.47 | 24.06 | 5.45 | 32.99 | 41.41 |
| KNN | 17.94 | 24.44 | 5.92 | 37.45 | 49.30 |
| Random sample | 27.63 | 31.98 | 8.41 | 58.45 | 61.73 |

![Imputation error](images/03_imputation_rmse.png)

MICE had the lowest error for every numeric column in this test.

## 🚨 Part B: Outliers
![Outliers before](images/04_outliers_before.png)

| Method | Applied on | Rows left |
|---|---|---|
| Z-score (±3) | cholesterol, glucose | 4869 |
| IQR | bmi | 4899 |
| Percentile capping (1-99) | all 4 health readings | 5000 |
| Winsorization (2-98) | all 4 health readings | 5000 |

## ✅ Part C: Final Clean Data
Health readings were capped to the **2nd–98th percentile** range, so no rows were removed.

| Column | Lower limit | Upper limit |
|---|---|---|
| bmi | 16.2 | 33.4 |
| blood_pressure | 89.6 | 153.6 |
| cholesterol | 112.2 | 255.1 |
| glucose | 57.7 | 135.0 |

`age` was also kept between 18 and 85 and rounded to a whole number.

![Outliers after](images/05_outliers_after.png)

![Cleaned distributions](images/06_cleaned_distributions.png)

![Correlation heatmap](images/07_correlation_heatmap.png)

`age` has the strongest correlation with `disease_risk` (0.57), followed by `blood_pressure` (0.46).
About **39.4%** of patients are high risk.

## 🤖 Model Check
Logistic Regression with 5-fold cross-validation. Capping, imputation, scaling and encoding are inside one pipeline, so there is no data leakage.

**Mean ROC AUC: 0.859** (standard deviation 0.0085)

## ▶️ How to Run
```bash
pip install -r requirements.txt
jupyter notebook Data_Cleanser_PR_simple_english.ipynb
```
Before running, change the CSV path in the first code cell to `Data/patient_health_records.csv`.

## 📝 Summary
- Numeric values filled with MICE and text values with mode.
- Outliers capped using the 2nd–98th percentiles.
- All 5,000 patients kept, and the result saved as `cleaned_patient_health_records.csv`.

## 🛠️ Tools Used
Python · pandas · NumPy · Matplotlib · Seaborn · scikit-learn · Jupyter

## Author
**Darshan Patil** · GitHub: [@Darshan-Patil115](https://github.com/Darshan-Patil115)
