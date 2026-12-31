# Wine Quality Prediction

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To predict red wine quality scores (quality) from physicochemical attributes in winequality-red.csv (such as acidity, residual sugar, chlorides, sulfur dioxide, density, pH, sulphates, and alcohol), comparing model performance and identifying the chemical factors most tied to higher ratings.

## Dataset
UCI Wine Quality — file: `winequality-red.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, numpy, scikit-learn (RandomForest, SGD, SVC), Jupyter Notebook

## What I did
1. Archive Extraction & Setup: Unpacked the nested ZIP disguised as winequality-red.csv in DataAnalytics-L2-WineQualityPrediction using PowerShell so VS Code stopped rendering binary PK output and the notebook could read the real dataset.
2. Delimiter & Schema Check: Loaded the semicolon-delimited CSV (sep=";") and verified column types, missing values, and summary statistics across the physicochemical features and quality target.
3. EDA & Preprocessing: Inspected feature distributions, outliers, and correlation heatmaps; split the data into train/test sets and applied feature scaling (StandardScaler where needed for margin- or distance-based models).
4. Modeling & Evaluation: Trained and compared regression/classification models on quality (e.g., Linear/Ridge Regression, Random Forest, or classifiers if binned into low/medium/high quality) using RMSE / MAE / R² (or accuracy/F1 for binned classes).
## Key findings
* Concentrated Middle Ratings: Wine quality labels cluster heavily around average scores (typically 5 and 6), making extreme high- or low-quality bottles harder to predict accurately.
* Chemical Drivers: Alcohol content and sulphates generally show positive association with higher quality ratings, while volatile acidity tends to pull scores down—though exact strengths depend on your dataset slice.
* Non-Linearity Matters: Tree/ensemble models often capture interactions among acidity, alcohol, and sulfates better than a purely linear fit, especially when evaluating exact score predictions.
* Fill-In Metrics to Paste From Your Notebook:
* Dataset shape & class/score distribution: [paste values]
* Best model & R² / RMSE / MAE (or Accuracy / F1 if classified): [paste values]
* Top positively & negatively correlated features with quality:


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L2_T2_Wine_Quality_Prediction.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1xVcSwIuW6nwvTI0NrvQY0mOTVGPIs_lw/view?usp=drivesdk
