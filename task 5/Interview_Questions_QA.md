# Task 5: EDA Interview Questions & Answers

Concise, interview-ready answers grounded in the Titanic EDA findings from `Titanic_EDA.ipynb`.

---

### 1. What is EDA and why is it important?
**Exploratory Data Analysis (EDA)** is the systematic process of inspecting a dataset using summary statistics and visualizations before formal modeling or hypothesis testing.
- **Why it matters:**
  - Uncovers missingness mechanisms (e.g., `Cabin` missing in 97.56% of 3rd-class passengers vs. 18.52% in 1st class — informative MNAR/MAR rather than random noise).
  - Surfaces anomalies and data definitions (e.g., `Fare = £0` for 15 adult male passengers, or `Fare = £512.33` representing a shared 3-person group ticket rather than individual fare).
  - Reveals distributions, skewness, non-linear relationships (child survival bump, inverted-U `FamilySize` trend), and confounding factors (`Embarked` vs. `Pclass`), guiding imputation, feature engineering, and model choice.

---

### 2. Which plots do you use to check correlation?
- **Correlation Heatmap (`sns.heatmap`):** Best for quickly scanning linear (Pearson) or rank (Spearman) correlation coefficients across many numerical/encoded variables at once.
- **Scatterplots & Regplots (`sns.scatterplot` / `sns.regplot`):** Best for inspecting two continuous variables in detail, detecting non-linear curves, clusters, heteroscedasticity, and outliers.
- **Pairplot (`sns.pairplot`):** Combines pairwise scatterplots with diagonal univariate distributions (histograms/KDEs), useful for checking relationships and class separation across 4–8 variables simultaneously.
- *(For categorical vs. categorical or categorical vs. numeric relationships: stacked/grouped barplots, boxplots, and violin plots.)*

---

### 3. How do you handle skewed data?
First inspect skewness mathematically (`.skew()`) and visually (histograms/KDEs, boxplots). Depending on whether the skew reflects genuine tail behavior and what model is used:
- **Mathematical Transformations (for right-skewed positive data):**
  - `np.log1p(x)` (`log(1 + x)`): Ideal when zeros exist — e.g., in Titanic, `log1p(Fare)` reduced skewness from **4.79** down to **0.395**.
  - Square root (`np.sqrt(x)`), Box-Cox (strictly positive), or Yeo-Johnson (supports zero/negative values).
- **Winsorization / Capping:** Capping extreme percentiles (e.g., 1st/99th percentile) when outliers distort scale without wanting to drop rows.
- **Binning / Quantile Discretization:** Converting continuous skewed variables into quantile bins (e.g., fare quartiles).
- **Model Selection:** Tree-based models (Random Forest, XGBoost, LightGBM) are invariant to monotonic transformations and tolerate skewness naturally, whereas linear/logistic regression, SVMs, and k-NN benefit directly from skew normalization and scaling.

---

### 4. How to detect multicollinearity?
Multicollinearity occurs when two or more predictor variables are strongly linearly correlated, inflating regression coefficient variance and destabilizing interpretability.
- **Correlation Matrix / Heatmap:** Flags strong pairwise correlations (`|r| > 0.7–0.8`), such as `FamilySize` with `SibSp` (`r = 0.89`) and `Parch` (`r = 0.78`), or `Pclass` with `HasCabin` (`r = -0.73`).
- **Variance Inflation Factor (VIF):** Measures how well one feature is explained by *all* other predictors combined (`VIF = 1 / (1 - R²)`), catching multivariate collinearity that pairwise correlations miss:
  - `VIF = 1`: No collinearity
  - `1 < VIF < 5`: Low/acceptable (all 5 base Titanic numeric columns had `VIF = 1.23–1.71`)
  - `VIF ≥ 5` (or `10`): High/severe multicollinearity (adding `FamilySize = SibSp + Parch + 1` alongside `SibSp` and `Parch` produces `VIF = ∞`)
- **Remedies:** Drop redundant linear composites, combine correlated predictors, or use regularization (Ridge/Lasso) or PCA.

---

### 5. What are univariate, bivariate, and multivariate analyses?
- **Univariate Analysis:** Examines **one variable at a time** to understand center, spread, shape, missingness, and outliers (e.g., `Age` histogram, `Fare` boxplot, `Pclass` `.value_counts()`).
- **Bivariate Analysis:** Examines the **relationship between two variables** — typically a feature vs. target or two features (e.g., `Sex` vs. `Survived`, `Age` vs. `Fare` scatterplot, `Fare` vs. `Pclass` boxplot).
- **Multivariate Analysis:** Examines **three or more variables simultaneously** to uncover interactions, confounding, and joint structure (e.g., `sns.heatmap()`, `sns.pairplot(hue='Survived')`, `Pclass × Sex` survival rate matrix, or checking `Embarked × Pclass` confounding).

---

### 6. Difference between heatmap and pairplot?
| Aspect | Correlation Heatmap (`sns.heatmap`) | Pairplot (`sns.pairplot`) |
|---|---|---|
| **What it displays** | A color-coded 2D matrix of **summary numbers** (e.g., Pearson `r` or group means). | A grid of **actual data plots**: scatterplots off-diagonal + histograms/KDEs on the diagonal. |
| **Strength** | Scales cleanly to 15–30+ features; gives exact numeric strength/direction at a glance. | Reveals **non-linear patterns, clusters, outliers, multimodal peaks**, and class overlap (via `hue`). |
| **Limitation** | Captures only the chosen metric (e.g., linear `r` misses Titanic's child survival bump and U-shaped `FamilySize` curve). | Gets slow and cluttered beyond ~6–8 features; only works naturally on numeric columns. |

---

### 7. How do you summarize your insights?
Follow a clear, structured **Top-Down Pyramid**:
1. **Context & Baseline:** State dataset size, data quality/missingness scope, and baseline KPI (`891 passengers`, `38.38%` survival).
2. **Headline Drivers (Ranked by Impact):** Lead with the strongest quantified findings (`Sex`: 74.2% vs. 18.9%; `Pclass`: 63.0% vs. 24.2%; `Pclass × Sex` extremes: 96.8% vs. 13.5%).
3. **Nuance, Non-Linearities & Confounders:** Explain *why* trends appear (e.g., Cherbourg's apparent advantage is confounded by 50.6% 1st-class share; `FamilySize` peaks at 2–4).
4. **Anomalies & Data Caveats:** Call out caveats that affect downstream decisions (group-ticket `Fare` totals, zero-fare male records, class-linked `Cabin` missingness).
5. **Actionable Next Steps:** Translate insights into concrete preprocessing/feature engineering recommendations (`log1p(Fare)`, group-median `Age` imputation, `HasCabin`, `Title` extraction).
