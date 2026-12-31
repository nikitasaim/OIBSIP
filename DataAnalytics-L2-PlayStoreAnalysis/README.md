# Unveiling the Android App Market (Google Play Store Analysis)

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To analyze Android app market dynamics, pricing, ratings, and review sentiment across Google Play Store apps (googleplaystore.csv) and user reviews (googleplaystore_user_reviews.csv), translating store metrics into actionable takeaways for a new app developer.


## Dataset
Kaggle: Google Play Store Apps — file: `googleplaystore.csv, googleplaystore_user_reviews.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, numpy, seaborn, Plotly, NLTK VADER, Jupyter Notebook

## What I did
- _(Bullet your main steps: cleaning, analysis, models, charts.)_1. Archive Extraction & Environment Setup: Unpacked the nested archive (googleplaystore.csv+googleplaystore_user_reviews.csv) in PowerShell so both CSVs were available in DataAnalytics-L2-PlayStoreAnalysis, installed nbformat for Plotly rendering, and used the browser renderer where inline rendering needed a fallback.
2. Data Cleaning & Type Normalization:
* Filtered out the corrupted category row ("1.9"), removed duplicate app records, and parsed Installs, Price, Reviews, and Size (converting size strings into a numeric Size_MB field).
* Dropped rows missing core metrics (Rating, Installs, Price) and fixed the Type missing-value imputation so fillna received a Series rather than a NumPy ndarray.
3. Exploratory & Sentiment Analysis: Examined category distributions, rating/install behavior, and review polarity breakdowns (Positive / Negative / Neutral sentiment across categories).
4. Interactive Visualization: Built a Plotly bubble scatter plot (Ratings vs review volume (bubble = installs)) with a log-scaled review axis, colored by category and sized by installs, and restarted/re-ran the notebook from the top so all variables (px, apps) were initialized cleanly.

## Key findings
* Category Polarity Contrast: Sentiment varies sharply across categories—in your outputs, COMICS stood out on the positive side while SOCIAL leaned most negative.
* Scale vs. Reception: High-install and high-review categories draw intense scrutiny and larger negative-feedback tails, while smaller/niche categories can sustain cleaner sentiment ratios.
* Visualizing Volume Properly: Using a log scale on Reviews and bubble sizing on Installs prevents mega-apps from flattening the rest of the catalog when comparing ratings.
* Fill-In Metrics to Paste From Your Notebook:
* Cleaned apps shape & duplicates removed
* Top categories by app count / installs
* Free vs. Paid share & average rating difference
* 3 developer recommendations from Section 9


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L2_T4_Google_Play_Store_Analysis.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1U2wITi2jXqhZsdLfQKRldtpy2no2lLGt/view?usp=drivesdk
