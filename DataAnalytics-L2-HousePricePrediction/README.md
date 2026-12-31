# Predicting House Prices with Linear Regression

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To predict residential property sale prices (SalePrice) from structural, quality, and location features using Linear Regression (and compare it against a baseline/regularized reference if included), establishing an interpretable pricing benchmark and quantifying prediction error.

## Dataset
Kaggle: House Prices - Advanced Regression Techniques — file: `train.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, scikit-learn, matplotlib, seaborn, Jupyter Notebook

## What I did
1. Archive Extraction & Setup: Unpacked the nested ZIP disguised as train.csv in DataAnalytics-L2-HousePricePrediction (which also bundled data_description.txt) using PowerShell so the notebook could load the actual dataset.
2. Data Cleaning & Feature Prep: Inspected missing values, outliers, and data types; imputed or dropped incomplete fields, encoded categorical variables (e.g., one-hot/ordinal encoding), and scaled numeric features where appropriate.
3. Target Transformation & Split: Checked right-skewness in SalePrice (often log-transformed with np.log1p for linear models) and split the data into training and validation/test sets.
4. Model Training & Evaluation: Fit a Linear Regression model and evaluated it using RMSE, MAE, R², and residual plots to check linearity, variance, and high-error outliers.

## Key findings
- _(3 specific, quantified insights from your results.)_* Strong Linear Baseline, Limited Tail Fit: Linear Regression captures broad price drivers (overall quality, living area, neighborhood tier) cleanly, but tends to under-predict luxury or unusually large homes without non-linear terms or regularization.
* Skewness & Residuals Matter: Housing prices are naturally right-skewed; evaluating errors in both original dollar units and log space prevents extreme listings from distorting model comparison.
* Feature Sensitivity: Multicollinearity among correlated size/room columns and rare categorical levels can inflate coefficients, making residual diagnostics and feature selection essential.
* Fill-In Metrics to Paste From Your Notebook:
* Dataset shape & missing-value count: [paste values]
* Validation/Test R²: [paste value]
* RMSE & MAE (and log-scale RMSE if used)
* Top positive / negative feature coefficients


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L2_T1_House_Price_Linear_Regression.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1XMpP3OjIsxeaqQaPGVsaDPabq7CRf9oQ/view?usp=drivesdk
