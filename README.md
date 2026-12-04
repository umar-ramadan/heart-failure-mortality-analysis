# Factors Associated with Mortality Among Patients with Heart Failure

**Healthcare Data Analytics Project | Python, Data Cleaning, Statistical Analysis & Machine Learning**

> **Disclaimer:** This project uses a publicly available, real-world clinical dataset of 299 heart failure patients (Chicco & Jurman, 2020) for educational and analytical demonstration. The findings describe observational associations within this single cohort only—they do not establish causation, constitute clinical evidence, or provide medical advice.

---

## 1. Project Overview & Business Problem

Heart failure carries substantial mortality during follow-up, yet clinicians often lack clear risk stratification to prioritise early monitoring and intensive management for vulnerable patients.

Using **299 real-world clinical patient records**, this project answers two core questions:
1. **Risk Factor Identification:** Which clinical and demographic characteristics are associated with mortality during follow-up, and how large are the practical differences?
2. **Predictive Feasibility:** How accurately can these 11 baseline characteristics together predict whether an individual patient dies during follow-up?

**Tools & Libraries:** Python 3, pandas, NumPy, SciPy, scikit-learn, Matplotlib, Jupyter Notebook

---

## 2. Project Files

* [View Full Project Report (PDF)](Heart_Failure_Mortality_Analysis_Report.pdf)
* [View Dirty (Raw) Dataset (CSV)](Dirty_Heart_Failure_Mortality_Analysis_Dataset.csv)
* [View Cleaned Dataset (CSV)](Cleaned_Heart_Failure_Mortality_Analysis_Dataset.csv)
* [View Analysis Notebook (ipynb)](Heart_Failure_Mortality_Analysis_Code.ipynb)

---

## 3. Key Findings

### Statistical Associations (Univariate Analysis)
Overall, **96 of 299 patients (32.1%)** died during follow-up (4 to 285 days), while **203 (67.9%)** had no recorded death. Because Shapiro–Wilk tests rejected normality ($p < 0.05$) across all six continuous variables, the rank-based **Mann–Whitney $U$ test** served as the primary test alongside Student/Welch $t$-tests:

| Variable | Mean (No Death) | Mean (Died) | Cohen's $d$ | Rank-Biserial $r$ | Interpretation |
| :--- | :---: | :---: | :---: | :---: | :--- |
| **Serum creatinine (mg/dL)** | 1.18 | 1.84 | **0.66** | **0.46** | Medium effect ($p < 0.001$; strongest factor) |
| **Ejection fraction (%)** | 40.27 | 33.47 | **-0.60** | **-0.35** | Medium effect ($p < 0.001$) |
| **Age (years)** | 58.76 | 65.22 | **0.56** | **0.27** | Medium/small effect ($p < 0.001$) |
| **Serum sodium (mEq/L)** | 137.22 | 135.38 | **-0.42** | **-0.26** | Small effect ($p < 0.001$) |
| **Creatinine phosphokinase (mcg/L)** | 540 | 670 | **0.13** | **0.03** | Not significant ($p = 0.684$) |
| **Platelets (platelets/mL)** | 266,657 | 256,381 | **-0.11** | **-0.06** | Not significant ($p = 0.426$) |

<img width="1392" height="572" alt="hf_page_18_img_1_FormXob acb77482966b44c405bc6930210e2862" src="https://github.com/user-attachments/assets/f53cafdb-c68c-4bb5-b0f1-8f56236a1ecb" />


* **Categorical Factors & Age Stratification:** Derived **age group** was the only categorical variable significantly associated with mortality ($\chi^2 = 18.64, p < 0.001$, Cramér's $V = 0.250$):
  * **40–54 years:** 23.2% mortality ($n = 95$)
  * **55–69 years:** 28.3% mortality ($n = 127$)
  * **70–83 years:** 44.4% mortality ($n = 63$)
  * **84–95 years:** 71.4% mortality ($n = 14$ — interpret cautiously due to small group size)
* **Non-Significant Comorbidities & Demographics:** Anaemia ($p = 0.307$), high blood pressure ($p = 0.214$), smoking ($p = 0.932$), diabetes ($p = 1.000$), and sex ($p = 1.000$) showed no statistically significant association with mortality in this cohort.

### Predictive Performance (Multivariable Logistic Regression)
A class-balanced Binary Logistic Regression model trained on 239 patients (11 baseline clinical and demographic predictors, excluding follow-up `time`) and evaluated on **60 unseen test patients** (41 no death, 19 died) achieved:

| Metric | Test Set Result | Benchmark / Context |
| :--- | :---: | :--- |
| **ROC-AUC** | **0.741** | Fair ranking ability above random chance (0.500) |
| **Accuracy** | **70.0%** | Only +1.7% above the majority-class baseline (68.3%) |
| **Recall (Died)** | **53.0%** | Identifies roughly half of actual deaths (10 of 19) |
| **Precision (Died)** | **53.0%** | Roughly half of positive mortality flags are false alarms |
| **Macro-F1 / Macro Recall** | **0.65 / 0.65** | Reflects strong class-0 performance (0.78) vs. class-1 (0.53) |

<img width="1392" height="518" alt="hf_page_22_img_0_FormXob 8f9321a22086c0348d0c8cba1cc03220" src="https://github.com/user-attachments/assets/21249e77-eeb5-4c3d-9232-f3103a92efc5" />


* **Core Takeaway:** Even when four clinical biomarkers show statistically significant, medium-sized differences between outcome groups, substantial overlap between individuals limits single-patient classification accuracy—demonstrating that **group-level association does not guarantee individual-level prediction**.

---

## 4. Illustrative Recommendations & Next Steps

### Clinical & Analytical Recommendations (Illustrative)
* **Prioritise Renal, Cardiac & Electrolyte Markers:** Closely monitor heart failure patients presenting with elevated **serum creatinine**, reduced **ejection fraction**, or lower **serum sodium**.
* **Intensify Monitoring for Older Adults (70+):** Mortality rises steeply from age 70 onward, warranting structured follow-up protocols for older cohorts.
* **Use Risk Scores as Decision Support Only:** Because the model misses ~47% of deaths on unseen data, treat predicted probabilities as a secondary risk-ranking aid alongside clinical judgement—never as a standalone triage rule.
* **Do Not Dismiss Traditional Risk Factors:** Absence of univariate significance for diabetes, hypertension, anaemia, or smoking in a 299-patient sample does not negate their clinical importance.

### Technical Next Steps
1. **Survival Analysis:** Incorporate the `time` variable (4–285 days) using **Kaplan–Meier survival curves** and **Cox proportional hazards models** to account for variable follow-up duration.
2. **Model Diagnostics & Threshold Tuning:** Generate ROC/Precision-Recall curves, inspect confusion matrices, and tune classification thresholds to prioritise sensitivity (recall) for mortality detection.
3. **Multivariable Inference & Resampling:** Report adjusted odds ratios with 95% confidence intervals via `statsmodels`, benchmark tree-based ensembles (Random Forest, Gradient Boosting), and replace the single 60-patient split with stratified $k$-fold cross-validation.
4. **External Validation:** Validate findings across larger, multi-centre cohorts enriched with heart failure etiology, medication regimens, and longitudinal lab trends.

---

## 5. Methodology & Reproducibility

<details>
<summary><strong>Click to expand Data Cleaning, Assumption Checks & Modelling Details</strong></summary>

### Data Cleaning & Validation Pipeline
The raw dataset (`299 rows × 13 columns`) underwent a logged, non-destructive validation workflow:
* **Data Integrity:** Confirmed **0 duplicate rows**, **0 missing values**, and valid binary coding (`0`/`1`) across all categorical fields. No records were dropped or imputed.
* **Outlier Retention:** Flagged **85 statistical outliers** across five continuous variables using the $1.5 \times \text{IQR}$ rule—`creatinine_phosphokinase` (29), `serum_creatinine` (29), `platelets` (21), `serum_sodium` (4), and `ejection_fraction` (2)—and retained all values as clinically plausible heart failure extremes.
* **Feature Engineering:** Created a 4-tier `age_group` variable (`40–54`, `55–69`, `70–83`, `84–95`), bringing the analytic dataset to **299 rows × 14 columns**.

### Statistical & Machine Learning Setup
* **Assumption Testing:** Checked within-group normality via **Shapiro–Wilk** and variance homogeneity via median-centred **Levene's test** before selecting **Mann–Whitney $U$** (with rank-biserial correlation $r$) as the primary continuous test, backed by Student/Welch $t$-tests (with pooled Cohen's $d$). Categorical variables were tested via **Chi-square** with Cramér's $V$.
* **Preprocessing & Split:** Stratified 80:20 train-test split (`239` train / `60` test, `random_state=42`). The six continuous predictors were standardised using `StandardScaler` fit exclusively on the training set; follow-up `time` and derived `age_group` were excluded.
* **Algorithm:** `LogisticRegression(class_weight="balanced", max_iter=1000)` benchmarked against a majority-class baseline (`DEATH_EVENT = 0`).

</details>

---

## 6. Limitations

* **Small Single-Centre Sample:** Contains 299 records from one regional hospital cohort (Faisalabad, Pakistan), limiting generalisability across broader populations.
* **Unadjusted Follow-Up Duration:** Follow-up spans 4 to 285 days; `"No recorded death"` reflects status during observation rather than long-term survival.
* **Univariate Confounding & Multiple Testing:** Part A tested 12 variables individually without multivariable adjustment or Bonferroni/FDR correction, and the `84–95` age bracket contained only 14 patients.
* **Small Test Split & Single Model:** Evaluation relied on a single 60-patient hold-out split (19 deaths) without cross-validation, confidence intervals, or non-linear model comparisons.

---

**Author:** Nrs Umar Ramadan — Healthcare / Clinical Data Analyst | Registered Nurse  
**Connect:** [LinkedIn](https://www.linkedin.com/in/umar-ramadan-b11a1a445) | [Email](mailto:umarramadan206@gmail.com)
