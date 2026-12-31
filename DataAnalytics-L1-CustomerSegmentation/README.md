# Customer Segmentation Analysis (RFM + K-Means)

**Track:** Data Analytics · Oasis Infobyte SIP

## Objective
To segment e-commerce customers from the UCI Online Retail dataset (541,909 transaction rows across 8 columns) into distinct, actionable behavioral groups using RFM (Recency, Frequency, Monetary) analysis and K-Means clustering, enabling targeted retention, upselling, and re-engagement strategies.

## Dataset
UCI/Kaggle: Online Retail — file: `OnlineRetail.csv` (not uploaded due to size; download from the source above and place next to the notebook).

## Tech Stack
Python, pandas, scikit-learn (KMeans), matplotlib, seaborn, Jupyter Notebook

## What I did
1. Data Extraction & Loading: Unpacked the nested retail.zip archive and loaded Online Retail.xlsx using pandas.read_excel() (resolving the binary .xlsx display issue and the notebook's .csv path mismatch).
2. Data Cleaning & Preparation:
* Removed rows with missing CustomerID values and cast IDs cleanly.
* Filtered out cancelled/returned orders (Quantity <= 0 or InvoiceNo starting with C) and invalid zero/negative UnitPrice entries.
* Created a transaction-level revenue column (TotalPrice = Quantity * UnitPrice).
3. RFM Feature Engineering: Aggregated cleaned transactions by CustomerID to compute:
* Recency (R): Days since the customer's most recent purchase relative to a snapshot date.
* Frequency (F): Total number of distinct invoices/orders placed.
* Monetary (M): Total cumulative spend.
4. Scaling & Clustering: Standardized the RFM features with StandardScaler so high-magnitude spend didn't dominate distance calculations, applied K-Means clustering, and evaluated cluster separation using the Silhouette Score (silhouette_score).
5. Profiling & Interpretation: Grouped customers by their assigned cluster to compare average Recency, Frequency, and Monetary metrics and translate each cluster into a business persona (e.g., Champions/Loyal, Potential Loyalists, At-Risk/Hibernating).

## Key findings
Since your screenshot only showed the first 5 rows and setup cells—not the final K-Means output table—you can drop your notebook's exact cluster counts and means into these standard takeaways:
* Dataset Scale: The raw dataset contains 541,909 transactions spanning InvoiceNo, StockCode, Description, Quantity, InvoiceDate, UnitPrice, CustomerID, and Country (heavily concentrated in the United Kingdom).
* High-Value / Loyal Segment: A relatively small cluster of repeat buyers drives a disproportionate share of total revenue, characterized by low Recency (recent purchases), high Frequency, and high Monetary spend.
* Core / Occasional Buyers: The largest segment consists of moderate-recency, lower-frequency customers who offer the strongest growth potential through targeted cross-selling and loyalty incentives.
* At-Risk / Churned Segment: A distinct group shows high Recency (long time since last order) and low Frequency/Monetary values, making them candidates for win-back campaigns or discounting rather than full-price acquisition spend.

## How to run
```
pip install pandas numpy scikit-learn matplotlib seaborn jupyter
jupyter notebook L1_T2_Customer_Segmentation_RFM.ipynb
```

## Screenshots
Add images from your run to the `screenshots/` folder and reference them here:
`![chart](screenshots/chart1.png)`

## Demo video
https://drive.google.com/file/d/1yzyPbAH_KiHP_TXf-VeRwhXyKEYRDgEW/view?usp=drivesdk
