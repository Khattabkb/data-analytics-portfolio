![Data Analytics Portfolio](portfolio-thumbnail.png)

# Khattab Salim — Data Analytics Portfolio

Data/Business Analyst | Power BI, SQL, Python, Advanced Excel | Dubai, UAE — linkedin.com/in/khattab-salim-analyst

Three end-to-end analytics projects demonstrating SQL, Python, and BI/visualization
skills across operations, retail, and customer-retention use cases.

| # | Project | Skills | Tools |
|---|---------|--------|-------|
| 1 | **Call Center Performance & CSAT Analysis** | KPI reporting, operational analytics, root-cause analysis | Python (pandas), SQL, data visualization |
| 2 | **Retail Sales & Profitability Analysis** | Sales analytics, margin/discount analysis, BI dashboards | SQL (window functions), Python, Power BI–style reporting |
| 3 | **Customer Churn Analysis & Prediction** | Segmentation, predictive modeling, driver analysis | Python (pandas, scikit-learn), logistic regression |

## Repository structure
```
data-analytics-portfolio/
├── README.md
├── portfolio-thumbnail.png
└── Khattab-portfolio/
    ├── README.md
    ├── data/      # datasets (CSV)
    ├── code/      # Python analysis scripts
    ├── sql/       # SQL query sets
    └── charts/    # generated visualizations
```

## Project summaries

### 1. Call Center Performance & CSAT Analysis
Analyzed 4,000 support tickets to explain what drives customer satisfaction.
**Key finding:** Team B scores 92.6% CSAT vs Team A's 80.1% — a 12.5-point gap — yet first-contact resolution is identical (79.6% for both) and handle time is the same (8.9 min). FCR helps overall (87.7% CSAT when resolved first time vs 83.1% when not), but it does not explain the team gap; the driver is likely case/channel mix or agent experience, which are not in this dataset.

### 2. Retail Sales & Profitability Analysis
Analyzed ~10.6M AED of sales across regions, segments, and categories using SQL and Python.
**Key finding:** Technology break-even sits between 20% and 30% discount: at 20% it still earns about +AED 120/order (4% margin), while at 30% it loses about AED 61/order (−2%). A 20% discount already leaves almost no buffer, so Technology deals above roughly 20% should need extra approval.

### 3. Customer Churn Analysis & Prediction
Built a logistic-regression model (ROC-AUC 0.82) to identify at-risk customers.
**Key finding:** Month-to-month contracts, low tenure, and frequent support calls are
the strongest churn drivers — a targeted retention offer to this segment is the clear play.

## Notes
Datasets are realistic simulations generated for demonstration; all analysis code,
SQL, and visualizations are fully reproducible from the scripts in this repository.
