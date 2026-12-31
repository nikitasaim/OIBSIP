# Sentiment Analysis

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To analyze user sentiment across Google Play Store reviews (googleplaystore_user_reviews.csv) and link review polarity to app categories and store metrics (googleplaystore.csv), helping identify which app segments generate the strongest satisfaction or friction.


## Dataset
Kaggle: Twitter Sentiment / IMDB / Amazon Reviews — file: `sentiment.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, scikit-learn, WordCloud, matplotlib, seaborn, Jupyter Notebook

## What I did
1. Archive Extraction & Setup: Unpacked the nested googleplaystore.csv+googleplaystore_user_reviews.csv archive in PowerShell so both CSVs were accessible in DataAnalytics-L2-PlayStoreAnalysis (and installed nbformat / used the browser renderer where needed for interactive charts).
2. Data Cleaning & Alignment: Cleaned the apps dataset (removing corrupted rows, duplicates, and missing key fields, and fixing the Type fillna ndarray issue) and prepared the user reviews dataset for sentiment aggregation.
3. Sentiment Scoring & Aggregation: Grouped review sentiment labels/scores (such as VADER-based Positive / Negative / Neutral breakdowns visible in your notebook) across app categories.
4. Visual Comparison & Synthesis: Plotted category-level sentiment distributions (including the horizontal stacked bar chart showing Positive vs. Negative shares) and paired those findings with app ratings, review counts, and installs.

## Key findings
* Category Extremes (Confirmed in Your Screenshot): Among the categories summarized in your notebook, COMICS had the most positive sentiment and SOCIAL had the most negative sentiment.
* Visible Mid-to-Lower-Tier Categories: In the visible slice of your stacked chart (LIBRARIES_AND_DEMO, MEDICAL, PERSONALIZATION, WEATHER, BOOKS_AND_REFERENCE), positive sentiment generally sits around the majority share while negative bars remain a noticeable minority—worth calling out as an example of steady baseline reception rather than extreme polarization.
* Volume vs. Polarity: High-engagement categories (like social/utility apps) tend to attract sharper negative feedback alongside high review counts, whereas niche categories can post cleaner sentiment ratios even with smaller audiences.
* Fill-In Metrics to Paste From Your Notebook:
* Total reviews analyzed & % Positive / Neutral / Negative: [paste values]
* Top 3 categories by positive share: [paste values]
* Correlation/relationship between sentiment polarity and Rating: [paste value or note]


## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L1_T4_Sentiment_Analysis.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1vwJUv775d7_SWvg9ZYjt4Vl0H9RKngdv/view?usp=drivesdk
