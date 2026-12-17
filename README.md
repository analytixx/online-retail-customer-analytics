# Online Retail E-Commerce & RFM Customer Analytics

**🚀 Live Interactive Dashboard:** [Open Streamlit App](https://online-retail-customer-analytics.streamlit.app)

An end-to-end data analytics and interactive Streamlit dashboard project analyzing **541,909** raw retail transactions (cleaned to **392,732** valid records generating **£8.89M** in revenue).

## Project Highlights
- **Data Cleaning & EDA:** Handled missing `CustomerID`s, duplicates, cancelled invoices (`C` prefix), and anomalous prices/quantities.
- **Business Overview Dashboard (Page 1):** Tracks monthly revenue & order trends, top 10 global markets, and inferred product category shares.
- **Customer RFM Segmentation (Page 2):** Scores customers (1–5) on Recency, Frequency, and Monetary value, mapping them into 6 actionable cohorts (*Champions, Loyal Customers, Potential Loyalists, At Risk, Can't Lose Them, Hibernating / Lost*) with a live Customer ID lookup and tailored retention recommendations.

## Files
- `online_retail_analysis.ipynb` – Complete EDA, data cleaning, and RFM segmentation notebook.
- `app.py` – 2-page interactive Streamlit + Plotly dashboard.
- `cleaned_online_retail.csv.gz` & `RFM_analysis_result.csv` – Processed datasets powering the app.
- `requirements.txt` – Python dependencies for deployment.

## Tech Stack
Python • Pandas • NumPy • Plotly • Matplotlib • Seaborn • Streamlit
