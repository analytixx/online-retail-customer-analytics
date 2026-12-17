# Online Retail E-Commerce & RFM Customer Analytics

**Live Interactive Dashboard:** [Open Streamlit App](https://online-retail-customer-analytics.streamlit.app)

> **Business Question:** *Which customer segments drive the majority of net revenue, and which high-value buyers are showing signs of churn so marketing can prioritize retention spend?*

An end-to-end **Data & Business Analytics** project analyzing **541,909** raw transactions from the UCI Online Retail dataset (Dec 2010 – Dec 2011), cleaned to **392,732** valid customer-linked records (**~72.5%** of raw rows) generating **£8.89M** in net revenue.

---

## Key Findings
* **Extreme Revenue Concentration:** **Champions** represent just **22.1%** of active customers (**957** buyers) yet generate **65.2%** of total revenue (**£5.79M**), averaging **11.1 orders** and **£6,052** lifetime spend per customer.
* **Core Retention Base:** **Champions + Loyal Customers** combined are **39.7%** of customers (**1,721**) but account for **80.9%** of total revenue (**£7.19M**)—confirming a classic Pareto distribution.
* **Immediate Win-Back Opportunity:** **Can't Lose Them** is only **3.9%** of buyers (**168** customers) with an average spend of **£2,205**, making them the highest-ROI target for urgent reactivation campaigns (**£370K** at risk).
* **Dormant Volume:** **Hibernating / Lost** is the largest group by headcount (**24.6%**, **1,065** buyers) but contributes only **5.8%** of revenue (**£518K**) after averaging **218 days** since their last order.
* **Geographic Skew:** The **United Kingdom** drives **82.0%** of net revenue (**£7.29M** across **16,649** orders), while international wholesale markets like the **Netherlands** (**£3,005** AOV) and **Australia** (**£2,429** AOV) show much higher average order values than the UK (**£438** AOV)[cite: 4].

---

## Dashboard Preview

### Page 1: Business Overview
![Business Overview - KPIs & Monthly Trends](assets/Business%20Overview-2.png)
![Business Overview - Geographic & Category Share](assets/Business%20Overview-1.png)

### Page 2: Customer RFM Explorer
![Customer RFM Explorer - Cohort & Scores](assets/Customer%20RMF-1.png)
![Customer RFM Explorer - Profile & Category Share](assets/Customer%20RMF-2.png)
![Customer RFM Explorer - Top Products](assets/Customer%20RMF-3.png)

---

## Methodology & Segment Rules

### 1. Data Cleaning & Revenue Caveat
* Raw dataset: **541,909** rows (Dec 2010 – Dec 2011).
* Removed **5,268** duplicate rows, **135,080** rows with missing `CustomerID`, **1,454** rows with missing `Description`, and **9,288** cancelled invoices (`C` prefix / negative quantities or prices).
* **Revenue Caveat:** The reported **£8.89M** net revenue and **18,536** unique orders reflect **only the 392,732 cleaned, customer-identified rows (~72.5% of raw data)**. Guest/unidentified transactions without a `CustomerID` are excluded so customer-level RFM metrics stay consistent[cite: 4].

### 2. RFM Scoring & Snapshot Date
* **Snapshot / Reference Date:** `2011-12-10` (1 day after the latest transaction).
* **Scoring:** Each metric is scored **1–5 using quintiles** (`pd.qcut`; `Frequency` uses `rank(method='first')` to break ties from one-time buyers).
  * `R_score` (Recency): `5` = most recent, `1` = least recent.
  * `F_score` (Frequency) & `M_score` (Monetary): `5` = highest, `1` = lowest.

### 3. Cohort Mapping Rules (125 RFM combinations → 6 Segments)
Rules are evaluated in order:
| Segment | Rule | Recommended Action |
| :--- | :--- | :--- |
| **Champions** | `R ≥ 4, F ≥ 4, M ≥ 4` | VIP early access, loyalty perks, priority support |
| **Loyal Customers** | `R ≥ 3, F ≥ 3, M ≥ 3` | Cross-sell & loyalty multipliers |
| **Potential Loyalists** | `R ≥ 3, F ≥ 1, M ≥ 1` | Bundle offers / second-purchase vouchers |
| **Can't Lose Them** | `R ≤ 2, F ≥ 4, M ≥ 4` | Urgent outreach & high-value win-back offers |
| **At Risk** | `R ≤ 2, F ≥ 3` | Automated "We Miss You" discount campaigns |
| **Hibernating / Lost** | All remaining combinations | Low-cost quarterly reactivation emails |

### 4. Inferred Product Categories (Note)
The raw UCI dataset has no category column. Categories in this project are **keyword-inferred from product `Description`** using rule-based matching (*Bags & Luggage, Christmas & Holiday, Home Decor & Lighting, Kitchen & Dining, Toys/Crafts & Gifts, Storage & Organization*). **35.0%** of revenue falls into `Other/Uncategorized` and is kept visible for transparency[cite: 4].

---

## Limitations
* **Single-Year Window:** Data spans only 12 months (Dec 2010 – Dec 2011), so year-over-year seasonality cannot be separated from growth, and Recency scores skew heavily toward Q4 holiday buyers.
* **Historical Dataset:** Because the data is from 2010–2011, this project demonstrates analytical methodology and dashboard deployment rather than current market benchmarks.
* **Guest Checkout Exclusion:** Dropping rows without `CustomerID` removes ~25% of raw records, meaning total revenue reflects identified customers only.
* **No Product Margin / Cost Data:** Analysis optimizes for revenue rather than profit margin.

---

## Files
* `online_retail_analysis.ipynb` – Complete data cleaning, EDA, and RFM segmentation notebook.
* `app.py` – 2-page interactive Streamlit + Plotly dashboard (cached via `@st.cache_data`).
* `cleaned_online_retail.csv.gz` & `RFM_analysis_result.csv` – Processed datasets powering the app.
* `requirements.txt` – Python dependencies for deployment.

## Tech Stack
Python • Pandas • NumPy • Plotly • Matplotlib • Seaborn • Streamlit
