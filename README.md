# Food Product Analyzer

An end-to-end exploratory data analysis (EDA), data cleaning, statistical profiling, and rule-based nutritional evaluation project built on packaged food product data from India (`india_products.csv`). Using **Python, Pandas, NumPy, Matplotlib, and Seaborn** in Google Colab, this project processes raw crowdsourced food labels into a clean analytical dataset and assigns each eligible product a transparent **1 to 5 Nutritional Profile Rating**.

---

## Project Objectives

1. **Dataset Curation & Reduction (Phase 0):** Filter a noisy raw dataset of 25,894 records down to ~10,000 unique, high-completeness packaged food products while maintaining an itemized removal audit trail.
2. **Exploratory Data Analysis (Phase 1):** Classify all attributes by variable type (numerical vs. categorical, discrete vs. continuous) and measurement scale (nominal, ordinal, ratio), and examine missingness, food categories, and brand diversity.
3. **Data Cleaning & Transformation (Phase 2):** Standardize measurement bases (`100g` vs. `100ml`), resolve physically impossible entries and logical sub-nutrient conflicts without blind mean/median imputation, investigate IQR outliers, and engineer derived features.
4. **Statistical Analysis (Phase 3):** Compute central tendency, dispersion, quartiles, skewness/kurtosis, category-wise aggregations, and Pearson/Spearman nutrient correlations.
5. **Data Distribution & Visualization (Phase 4):** Build publication-ready histograms, KDE density plots, outlier boxplots, scatterplots, and correlation heatmaps.
6. **Nutritional Profile Rating System (Phase 5):** Develop an explainable, rule-based 0–100 score and 1–5 rating grounded in established per-100g/100ml nutrient cutoffs (UK FSA / Nutri-Score / WHO & FSSAI guidance), and validate the results against existing Nutri-Score grades.

---

## Repository Structure

```text
Food-Product-Analyzer/
├── 00_Dataset_Preparation.ipynb     # Phase 0: Filtering, deduplication & quality selection
├── 01_EDA.ipynb                     # Phase 1: Attribute taxonomy, distributions & missingness
├── 02_Data_Cleaning.ipynb           # Phase 2: Unit validation, derivations & feature engineering
├── 03_Statistical_Analysis.ipynb    # Phase 3: Descriptive stats, category summaries & correlations
├── 04_Data_Visualization.ipynb      # Phase 4: Visual exploration with Matplotlib & Seaborn
├── 05_Nutritional_Health_Rating.ipynb # Phase 5: Rule-based 1–5 rating engine & validation
│
├── india_products.csv               # Original untouched raw dataset (25,894 × 36)
├── india_products_selected.csv      # Phase 0 curated subset (10,093 × 26)
├── india_products_cleaned.csv       # Phase 2 cleaned dataset (10,093 × 31)
├── india_products_rated.csv         # Phase 5 final rated dataset (10,093 × 21)
│
├── validation_report.csv            # Step-by-step Phase 0 row removal audit log
├── cleaning_audit_report.csv        # Itemized Phase 2 value-level cleaning audit log
├── statistical_summary.csv          # Exported Phase 3 central tendency & dispersion metrics
└── README.md
