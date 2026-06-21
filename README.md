# Employee Performance Analysis — INX Future Inc.

**Platform:** IABAC Certified Data Scientist Capstone Project
**Author:** Reema Mohamed Sulthan | PharmD | Clinical Data Scientist | AI Expert (IABAC)
**Tools:** Python · Pandas · Scikit-learn · Matplotlib · Seaborn

## Project Overview
End-to-end employee performance analysis on **1,200 employee records** from INX Future Inc., a data analytics and automation solutions company.

## Business Problem
INX Future Inc. management needs to identify the key factors affecting employee performance and productivity to improve workforce efficiency, employee satisfaction, and business outcomes.

## Analysis Sections
1. **Data Understanding** — 28 features, 3-class target (Rating 2/3/4), no missing values
2. **EDA** — Performance distribution, department-wise analysis, job involvement, work-life balance, environment satisfaction
3. **Correlation Heatmap** — Relationships between numerical features
4. **ML Pipeline** — Label encoding, stratified train-test split (80/20)
5. **Random Forest Classifier** — `class_weight='balanced'` for class imbalance (874/194/132)
6. **Hyperparameter Tuning** — n_estimators=300, max_depth=15, class_weight='balanced'
7. **5-Fold Cross-Validation** — Average accuracy: 93.3%
8. **Feature Importance** — Top predictors identified
9. **Model Persistence** — `joblib.dump()` for deployment

## Key Findings
| Rank | Factor | Importance |
|---|---|---|
| 1 | Employee Environment Satisfaction | 27.9% |
| 2 | Last Salary Hike Percentage | 25.2% |
| 3 | Years Since Last Promotion | 10.8% |
| 4 | Department | 4.2% |
| 5 | Job Role | 4.1% |

## Model Performance
- **Test Accuracy:** 95.0%
- **5-Fold CV Accuracy:** 93.3%
- **Class 4 (High Performance) Precision:** 100%

## Dataset
INX Future Inc. Employee Performance Dataset — provided as part of IABAC Certified Data Scientist program.
File: `INX_Future_Inc_Employee_Performance_CDS_Project2_Data_V1.8.xls`

## How to Run
```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl joblib
```
Place `INX_Future_Inc_Employee_Performance_CDS_Project2_Data_V1.8.xls` in the same folder as the notebook, then run all cells.
