# Fraud Detection

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To identify fraudulent transactions in creditcard.csv with high recall and precision despite extreme class imbalance, minimizing missed fraud (false negatives) while keeping customer friction from false alarms (false positives) manageable.

## Dataset
Kaggle: Credit Card Fraud Detection — file: `creditcard.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, scikit-learn, imbalanced-learn (SMOTE), Jupyter Notebook

## What I did
1. Archive Extraction & Setup: Unpacked the nested ZIP disguised as creditcard.csv in DataAnalytics-L2-FraudDetection using PowerShell so VS Code and pandas could read the real CSV rather than binary PK output.
2. Exploratory Data Analysis & Preprocessing: Checked schema, missing values, class distribution (fraud vs. legitimate), and feature scales across Time, anonymized PCA components (V1–V28), and Amount.
3. Imbalance Handling & Train/Test Split: Used a stratified split so both sets preserved the fraud ratio, and applied appropriate scaling/resampling (e.g., StandardScaler / RobustScaler on Amount/Time, class weights, or SMOTE where used).
4. Modeling & Evaluation: Trained classification models (such as Logistic Regression, Random Forest, or gradient boosting) and evaluated them using PR-AUC / ROC-AUC, Precision, Recall, F1-score, and the Confusion Matrix rather than raw accuracy.

## Key findings
* Accuracy Is Misleading: Because fraudulent transactions make up a tiny fraction of the dataset, a naive model predicting "legitimate" for everything would still look highly accurate while catching zero fraud.
* Threshold & Metric Trade-Off: Lowering the classification threshold improves fraud recall (fewer missed thefts) at the cost of more false positives (more declined valid cards), so operating points should match operational review capacity.
* Amount & Feature Signals: Scaling skewed Amount values and inspecting precision-recall curves gives a much clearer picture of separation than ROC-AUC alone on heavily imbalanced data.
* Fill-In Metrics to Paste From Your Notebook:
* Total rows & fraud rate (% / count): [paste values]
* Best model & ROC-AUC / PR-AUC: [paste values]
* Fraud class Precision, Recall, F1: [paste values]
* Confusion matrix (TP, FP, FN, TN): [paste values]


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L2_T3_Fraud_Detection.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1Pg84QNpEhlYFL2J2zq9yMp1w4K39ILdK/view?usp=drivesdk