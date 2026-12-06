# Credit Risk Analysis — Exploratory Data Analysis (EDA)

A Big Data Analytics (BDA) project analyzing consumer loan application data and historical credit records to identify key behavioral and demographic drivers of loan default (`TARGET = 1`).

---

## Project Overview
Financial institutions face significant losses when borrowers default on loans. This project cleans, merges, and explores applicant demographics, financial capacity, and past loan application history to uncover actionable risk patterns and validate findings statistically.

* **Baseline Default Rate:** ~8.05% across applicants
* **Core Focus:** Data Auditing & Cleaning, Feature Engineering, Univariate/Bivariate/Multivariate EDA, and Statistical Hypothesis Testing

---

## Repository Structure
```text
EDA_Credit_Risk_Analysis_BDA/
├── 01_Data_Cleaning.ipynb        # Data audit, outlier handling, imputation & master table merge
├── 02_EDA.ipynb                  # Univariate, bivariate, and multivariate visual analysis
├── 03_Hypothesis_Testing.ipynb   # Statistical validation of key risk factors
└── README.md                     # Project documentation
```
*(Note: Raw and cleaned `.csv` datasets exceed GitHub's 100 MB file size limit and are excluded via `.gitignore`.)*

---

## Methodology & Workflow

### 1. Data Cleaning & Preparation (`01_Data_Cleaning.ipynb`)
* **Data Audit:** Inspected `applicants` (307,511 rows) and `previous` loan history (1.67M rows) for missing values, duplicate IDs, extreme outliers, and sentinel codes.
* **Anomaly & Placeholder Handling:** Replaced sentinel employment/loan day values (`365243`) with `NaN` while preserving a binary `DAYS_EMPLOYED_ANOMALY` flag to retain pensioner/unemployed segments; converted negative day counts into positive years (`AGE`, `YEARS_EMPLOYED`).
* **Outlier Capping & Imputation:** Winsorized extreme income outliers at the 99.9th percentile (`472,500`), imputed low-missingness features (<5%) using median/mode, and dropped redundant/high-missingness (>60%) columns.
* **Feature Aggregation & Merge:** Aggregated historical loan counts, approval rates, and refusal rates per `SK_ID_CURR` from `previous` applications and joined them into a unified `master` dataset.

### 2. Exploratory Data Analysis (`02_EDA.ipynb`)
* **Univariate Analysis:** Examined skewed financial distributions (`AMT_INCOME_TOTAL`, `AMT_CREDIT`, `AMT_ANNUITY`), applicant age spread (21–69 years, median ~43.1), employment tenure (54% employed ≤ 5 years), and education levels.
* **Bivariate & Multivariate Analysis:** Benchmarked subgroup default rates against the ~8.05% baseline with sample-size (`n`) annotations, revealing that raw loan size alone does not drive default (defaulters actually carry slightly lower median loan amounts than repayers).

### 3. Hypothesis Testing (`03_Hypothesis_Testing.ipynb`)
* Tested key observed differences between repayers (`TARGET = 0`) and defaulters (`TARGET = 1`) for statistical significance.

---

## Tech Stack
* **Language:** Python 3
* **Libraries:** `pandas`, `numpy`, `matplotlib`, `seaborn`, `scipy` / `statsmodels`
* **Environment:** Jupyter Notebook / Google Colab

---

## How to Run Locally
1. Clone the repository:
   ```bash
   git clone https://github.com
   cd EDA_Credit_Risk_Analysis_BDA
   ```
2. Place the source datasets (`application_data.csv` and `previous_application.csv`) into your local `data/` directory.
3. Run the notebooks sequentially starting from `01_Data_Cleaning.ipynb`.
