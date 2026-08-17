# Sales Prediction Using Python

**Oasis Infobyte Data Science Internship — Project 3**

## Overview

This project builds a regression model that predicts product sales based on advertising spend across three media channels: **TV**, **Radio**, and **Newspaper**. It covers exploratory data analysis, correlation analysis, two regression models (Linear Regression and Random Forest Regressor), full evaluation, residual diagnostics, and an interpretation of which advertising channel drives sales the most.

## Dataset

- **Source:** The classic `Advertising.csv` dataset (200 rows), originally used in *An Introduction to Statistical Learning* (James, Witten, Hastie, Tibshirani), widely available on Kaggle and mirrored on GitHub.
- **Features:** `TV`, `Radio`, `Newspaper` — advertising budgets in thousands of dollars.
- **Target:** `Sales` — product sales in thousands of units.
- No missing values; all features are numeric.

## Pipeline

1. **Data Loading** — loaded directly from a public CSV URL for full reproducibility.
2. **EDA** — null check, descriptive statistics, pairplot of all features.
3. **Visualization** — individual scatter plots (Sales vs. each channel), correlation heatmap.
4. **Train/Test Split** — 80/20 split, fixed random state for reproducibility.
5. **Modeling:**
   - **Linear Regression** (baseline) — interpretable coefficients.
   - **Random Forest Regressor** — captures non-linear relationships and interactions; provides feature importances.
6. **Evaluation** — MAE, RMSE, R² on the held-out test set.
7. **Residual Analysis** — residual plot for the best-performing model to check for systematic error patterns.
8. **Interpretation** — compared Linear Regression coefficients and Random Forest feature importances to identify the most impactful advertising channel.

## Results

| Model | MAE | RMSE | R² |
|---|---|---|---|
| Linear Regression | 1.461 | 1.782 | 0.899 |
| **Random Forest Regressor** | **0.613** | **0.740** | **0.983** |

**Random Forest was the best-performing model**, substantially outperforming the linear baseline on every metric — a sign that the true relationship between advertising spend and sales has some non-linearity/interaction effects that the linear model can't capture.

### Channel Impact

| Channel | Linear Regression Coefficient | Random Forest Feature Importance | Correlation with Sales |
|---|---|---|---|
| **TV** | 0.0447 | 0.625 | 0.782 |
| **Radio** | 0.1892 | 0.362 | 0.576 |
| **Newspaper** | 0.0028 | 0.013 | 0.228 |

**Conclusion:** Both models agree — **TV advertising spend has the highest impact on sales**, followed by Radio, with Newspaper spend showing the weakest relationship. (Note: the raw Linear Regression coefficient for Radio is numerically larger than TV's because the two are on different scales/variance, but the Random Forest importance and the correlation with Sales both point clearly to TV as the dominant driver — this nuance is discussed in full in the notebook and PDF report.)

## Tech Stack

- **Python 3** — core language
- **pandas / numpy** — data manipulation
- **matplotlib / seaborn** — visualization
- **scikit-learn** — modeling (`LinearRegression`, `RandomForestRegressor`) and evaluation metrics
- **Jupyter Notebook** — development environment

## How to Run

1. Clone this repository.
2. (Recommended) create a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # Windows: venv\Scripts\activate
   ```
3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
4. Launch Jupyter and open the notebook:
   ```bash
   jupyter notebook Sales_Prediction.ipynb
   ```
5. Run all cells top to bottom. The dataset is fetched automatically from a public URL — no manual download needed.

## Repo Contents

- `Sales_Prediction.ipynb` — full, executed notebook with EDA, visualizations, modeling, and evaluation
- `README.md` — this file
- `requirements.txt` — Python dependencies
- `Sales_Prediction_Report.pdf` — detailed plain-language project report

## Future Improvements

- Hyperparameter tuning for the Random Forest (e.g., `GridSearchCV`) to further improve performance.
- Try additional models (Gradient Boosting, XGBoost) for comparison.
- Explore interaction terms explicitly in the linear model (e.g., TV × Radio) since the Random Forest's outperformance suggests interaction effects exist.
- Cross-validation instead of a single train/test split, given the small dataset size (200 rows).

---
*Part of the Oasis Infobyte Data Science Internship (#oasisinfobyte)*
