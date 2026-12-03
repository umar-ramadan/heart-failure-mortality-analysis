# Factors Associated with Mortality Among Patients with Heart Failure

**Healthcare Data Analytics Project | Python, Data Cleaning, Statistical Analysis & Machine Learning**

## 1. Project Overview

This project investigates the clinical and demographic factors associated with mortality among patients with heart failure and evaluates how accurately these factors can predict death during follow-up.

Using 299 real-world patient records, I examined two questions:

1. Which clinical and demographic characteristics are associated with a higher risk of death among patients with heart failure?
2. How accurately can these characteristics predict whether a patient dies during follow-up?

The analysis involved data cleaning, distribution assessment, hypothesis testing, effect-size analysis and logistic regression.

**Tools:** Python, pandas, NumPy, SciPy, scikit-learn, Matplotlib and Jupyter Notebook.

**Important:** This project uses a publicly available real-world clinical dataset. The findings describe associations within this dataset only. They do not establish causation, provide clinical evidence or constitute medical advice.

## 2. Project Files

- [**View Full Project Report (PDF)**](https://github.com/umar-ramadan/heart-failure-mortality-analysis/blob/main/Heart_Failure_Mortality_Analysis_Report.pdf)
- [**View Dirty (Raw) Dataset (Excel)**](https://github.com/umar-ramadan/heart-failure-mortality-analysis/blob/main/Dirty_Heart_Failure_Mortality_Analysis_Dataset.xls)
- [**View Cleaned Dataset (CSV)**](https://github.com/umar-ramadan/heart-failure-mortality-analysis/blob/main/Cleaned_Heart_Failure_Mortality_Analysis_Dataset.csv)
- [**View Analysis Notebook (ipynb)**](https://github.com/umar-ramadan/heart-failure-mortality-analysis/blob/main/Heart_Failure_Mortality_Analysis_Code.ipynb)

## 3. Data Cleaning

The original dataset contained 299 patient records and 13 columns.

The cleaning process involved:

- Inspecting dataset structure, data types and descriptive statistics.
- Checking for duplicate records.
- Assessing data quality and consistency.
- Identifying missing values.
- Detecting statistical outliers using the 1.5 × IQR rule.
- Grouping patient ages into four categories.
- Validating the final dataset.

No duplicate records, missing values or confirmed data-entry errors were found. A total of 85 outlying values across five variables were identified and retained because there was no evidence that they were incorrect.

No patient records were removed or imputed.

**Final dataset: 299 records and 14 columns**, including the newly created age_group variable.

## 4. Statistical Analysis

I used:

- Descriptive statistics to summarise clinical and demographic characteristics.
- Shapiro–Wilk tests to assess normality.
- Levene's test to assess equality of variances.
- Student's t-test and Welch's t-test for group comparisons.
- Mann–Whitney U tests as the main tests for continuous variables.
- Chi-square tests to examine associations between categorical variables and mortality.
- Cohen's d and rank-biserial correlation to measure differences between outcome groups.
- Cramér's V to measure associations between categorical variables.

## 5. Machine Learning

I used Binary Logistic Regression to predict whether a patient died during follow-up.

The model used 11 clinical and demographic predictors:

- Age
- Creatinine phosphokinase
- Ejection fraction
- Platelets
- Serum creatinine
- Serum sodium
- Anaemia
- Diabetes
- High blood pressure
- Sex
- Smoking

The follow-up time and derived age groups were excluded from the predictors.

The dataset was divided into training (239 patients) and test (60 patients) sets using a stratified 80:20 split. The six continuous predictors were standardised using training data only.

A class-balanced Logistic Regression model was used to account for the unequal distribution of the two outcome groups.

A majority-class baseline, which always predicts no recorded death, was used for comparison.

**Evaluation metrics:** Accuracy, precision, recall, F1-score and ROC-AUC.

## 6. Key Findings

### Statistical Associations

Four of the six continuous variables differed significantly between patients who died and those with no recorded death:

| **Variable** | **Mean (No Death)** | **Mean (Died)** | **Cohen's d** |
|---|---:|---:|---:|
| Age (years) | 58.76 | 65.22 | 0.56 |
| Ejection fraction (%) | 40.27 | 33.47 | -0.60 |
| Serum creatinine (mg/dL) | 1.18 | 1.84 | 0.66 |
| Serum sodium (mEq/L) | 137.22 | 135.38 | -0.42 |

All four differences were statistically significant (Mann–Whitney p < 0.001).

Creatinine phosphokinase and platelet count showed no significant differences.

Among categorical variables, age group was the only variable significantly associated with mortality (p < 0.001; Cramér's V = 0.25).

Mortality increased across age groups:

| **Age Group** | **Mortality Rate** |
|---|---:|
| 40–54 | 23.2% |
| 55–69 | 28.3% |
| 70–83 | 44.4% |
| 84–95 | 71.4% |

The oldest group contained only 14 patients, so its mortality estimate should be interpreted cautiously.

Anaemia, diabetes, high blood pressure, sex and smoking showed no statistically significant association with mortality.

### Predictive Performance

The balanced Logistic Regression model achieved:

| **Metric** | **Result** |
|---|---:|
| Accuracy | 70.0% |
| Macro-F1 | 0.65 |
| Macro Recall | 0.65 |
| ROC-AUC | 0.741 |

The majority-class baseline achieved 68.3% accuracy.

**Recall by patient outcome:**

| **Outcome** | **Recall** |
|---|---:|
| No recorded death | 78% |
| Died | 53% |

The model identified approximately half of the patients who died during follow-up. Its accuracy was only 1.7 percentage points higher than the baseline.

**Conclusion:** The model showed some ability to distinguish between the two outcome groups, but its predictive performance was modest and insufficient for reliably identifying individual patient outcomes.

## 7. Limitations

- The dataset contains only 299 patient records from one source.
- The findings are observational and do not establish causation.
- Follow-up periods varied between 4 and 285 days.
- Statistical comparisons were conducted one variable at a time without adjustment for other factors.
- No correction for multiple testing was applied.
- The oldest age group contained only 14 patients.
- The model was evaluated using one train-test split, with only 60 test patients.
- No cross-validation or confidence intervals were used.
- Only Logistic Regression was evaluated.
- Extreme values were retained but not independently verified against original patient records.
- No external validation using data from another hospital was performed.

## 8. Conclusion

Four clinical characteristics—age, ejection fraction, serum creatinine and serum sodium—showed statistically significant differences between patients who died and those with no recorded death.

Age group was also significantly associated with mortality, while the other categorical characteristics showed no significant associations.

However, the Logistic Regression model achieved only 70.0% accuracy compared with the 68.3% baseline, with a recall of 53% for patients who died.

The project demonstrates an important distinction: **identifying factors associated with mortality does not necessarily mean those factors can accurately predict an individual patient's outcome.**

## Disclaimer

This project uses a publicly available real-world clinical dataset for educational and analytical demonstration. The findings describe patterns within the dataset only. They do not establish causation, constitute clinical evidence or provide medical advice. The model must not be used to make patient-care decisions.
