# Task 5: Exploratory Data Analysis (EDA) — Titanic Dataset

**Data Analyst Internship — Task 5**

## Objective
Extract actionable patterns, relationships, trends, and anomalies from the Titanic passenger manifest (`train.csv`, 891 rows × 12 columns) using statistical profiling and visual exploration in Python.

## Tools & Libraries
- **Python 3.10+**
- **Pandas & NumPy** — Data profiling (`.info()`, `.describe()`, `.value_counts()`), missingness & skewness audits, group aggregations
- **Matplotlib & Seaborn** — Histograms, KDEs, boxplots, scatterplots, `sns.heatmap()`, `sns.pairplot()`, and interaction charts
- **Scikit-Learn** — Variance Inflation Factor (VIF) multicollinearity checks
- **Jupyter Notebook** — Reproducible analysis with inline plots and per-visual observations

## Repository Contents
```text
├── Titanic_EDA.ipynb           # Fully executed Jupyter Notebook with code, outputs, visuals & observations
├── Titanic_EDA_Report.pdf      # 7-page executive PDF report of findings and recommendations
├── train.csv                   # Canonical Titanic dataset (891 passengers, 12 columns)
├── screenshots/                # Exported high-resolution EDA plots (01 through 10)
├── Interview_Questions_QA.md   # Prepared answers to the 7 Task 5 interview questions
├── requirements.txt            # Python dependencies
├── task 5.pdf                  # Original internship task brief
└── README.md                   # Project overview & summary
```

## What Was Done
1. **Statistical Audit:** Inspected schema, duplicate counts (`0`), missing data (`Cabin`: 77.10%, `Age`: 19.87%, `Embarked`: 0.22%), `.describe()`, and `.value_counts()`.
2. **Univariate Analysis:** Plotted histograms/KDEs, boxplots (IQR outlier bounds), skewness metrics, and categorical distributions; verified `np.log1p(Fare)` skewness normalization (`4.79 → 0.395`).
3. **Bivariate Analysis:** Analyzed survival drivers across `Sex`, `Pclass`, `Embarked`, `FamilySize`, `Age`, and `Fare`, plus scatterplots uncovering the £512.33 group-ticket outlier and 15 zero-fare (`£0.00`) adult male passengers.
4. **Multivariate Analysis:** Built `sns.heatmap()` and `sns.pairplot()` views alongside `Pclass × Sex`, `Embarked × Pclass` confounding checks, `AgeGroup × Sex` interactions, and VIF multicollinearity testing.
5. **Reporting:** Documented visual-by-visual observations inside `Titanic_EDA.ipynb` and compiled a formatted findings report in `Titanic_EDA_Report.pdf`.

## Key Findings Summary
- **Overall Survival:** **38.38%** (342 survived vs. 549 perished).
- **Strongest Predictors:** Gender (`74.20%` female vs. `18.89%` male, `r = +0.54`) and Passenger Class (`62.96%` 1st Class vs. `24.24%` 3rd Class, `r = -0.34`). **96.81%** of 1st-class women survived vs. **13.54%** of 3rd-class men.
- **Age & Evacuation Rule:** Children (`0–12`) survived at **57.35%** (boys `55.56%`), whereas male survival collapsed to **13.6%–19.7%** from age `12+`.
- **Optimal Family Size:** Small families of `2–4` achieved **55.28%–72.41%** survival vs. solo travelers (**30.35%**) and large families of `5+` (**0%–33.33%**).
- **Confounding & Anomalies:** Cherbourg's higher survival (**55.36%**) stems from its **50.60%** 1st-class passenger mix; `Cabin` missingness is strongly class-dependent (**97.56%** missing in 3rd Class vs. **18.52%** in 1st Class); `Fare` records total group ticket price rather than per-passenger fare.

## How to Run
```bash
pip install -r requirements.txt
jupyter notebook Titanic_EDA.ipynb
```
