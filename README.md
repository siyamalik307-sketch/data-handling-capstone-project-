# AI-Ready Data Engineering & Visualization Workflow

## 📌 Project Overview

The AI-Ready Data Engineering & Visualization Workflow is an end-to-end Machine Learning and Analytics project designed for a Subscription Churn and Net Revenue Retention (NRR) Platform.

The project focuses on building a reproducible data engineering pipeline that collects, validates, cleans, analyzes, and transforms customer data into machine-learning-ready datasets.

It combines data acquisition, data validation, exploratory data analysis (EDA), feature engineering, visualization, and experiment tracking to generate meaningful business insights and improve customer retention.

## 🎯 Project Objectives

- Collect data from multiple sources such as CRM, billing, product usage, and support tickets.
- Validate and clean datasets using data contracts.
- Perform exploratory data analysis and visualization.
- Identify customer churn patterns and revenue risks.
- Create meaningful features for machine learning models.
- Build reusable preprocessing pipelines.
- Track model experiments and evaluation metrics.
- Monitor data drift and maintain model reliability.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Streamlit
- Plotly
- SQL
- REST API
- Parquet
- CSV
- JSON

## 📂 Project Structure

```text
AI-Ready-Data-Engineering/
│
├── src/
│   ├── ingest.py
│   ├── validate_clean.py
│   ├── eda_plots.py
│   ├── features.py
│   └── train_track.py
│
├── data/
│   ├── raw/
│   ├── validated/
│   └── processed/
│
├── dashboards/
│   └── retention_app.py
│
├── artifacts/
│   └── experiments.jsonl
│
├── README.md
```

## 🚀 Project Workflow

### 1. Data Acquisition

- Extract data from CRM systems.
- Collect billing information.
- Retrieve product usage logs.
- Collect customer support tickets.
- Store immutable raw data snapshots in CSV or Parquet format.

### 2. Data Validation & Cleaning

- Validate required columns and data types.
- Remove duplicate customer records.
- Handle missing values.
- Normalize subscription plan categories.
- Apply range constraints.
- Handle extreme values using the 99th percentile.

**Supported Plan Categories:**
- Starter
- Growth
- Pro
- Enterprise

### 3. Exploratory Data Analysis (EDA) & Visualization

The visualization dashboard provides important business insights through:

- Executive KPI Dashboard.
- Tier-wise Churn and MRR Analysis.
- Customer Engagement Decay Curves.
- High-Risk Customer Identification.
- Revenue at Risk Analysis.
- Customer Retention Insights.

### 4. Feature Engineering

The project creates meaningful features to improve machine learning performance.

**Features include:**

- Engagement Ratio (30 Days).
- Support Tickets per 10 Active Days.
- Annual Recurring Revenue Proxy (ARR).
- New Customer Indicator.
- Log Tenure Days.

A reusable Scikit-learn ColumnTransformer pipeline is used for:

- Median Imputation.
- Standard Scaling.
- Most Frequent Imputation.
- One-Hot Encoding.

### 5. Experiment Tracking & Model Governance

- Train baseline Gradient Boosting models.
- Track model hyperparameters.
- Record ROC-AUC, PR-AUC, and F1 evaluation metrics.
- Generate SHA-256 dataset fingerprints.
- Serialize trained model pipelines.
- Maintain experiment records.
- Monitor data drift using Population Stability Index (PSI).

## 📊 Dashboard Components

| Component | Purpose |
|---|---|
| Executive KPI Strip | Displays active accounts, MRR and churn rate |
| Tier Churn & MRR Chart | Compares churn and revenue loss |
| Engagement Decay Curve | Identifies customer inactivity patterns |
| High-Risk Triage Table | Identifies customers at risk of churn |

## 📁 Output Artifacts

- Raw Parquet/CSV snapshots.
- Validated customer datasets.
- Validation audit reports.
- Interactive dashboards.
- `train_features.parquet`
- `val_features.parquet`
- `churn_pipeline.joblib`
- `experiments.jsonl`

## 🎯 Business Benefits

- Helps identify customers likely to leave.
- Improves customer retention strategies.
- Identifies revenue at risk.
- Supports data-driven business decisions.
- Improves data quality and reliability.
- Provides reusable machine learning workflows.

## 🔐 Data Quality & Model Reliability

The project follows important data governance practices:

- Schema validation.
- Duplicate record removal.
- Point-in-time feature engineering.
- Chronological training and validation splits.
- Prevention of temporal data leakage.
- Dataset fingerprinting.
- Continuous data drift monitoring.

## 🏁 Conclusion

The AI-Ready Data Engineering & Visualization Workflow provides a structured approach to transforming raw customer data into meaningful business insights and machine-learning-ready datasets.

By integrating data engineering, visualization, feature engineering, and experiment tracking, the platform supports better churn prediction, customer retention, and Net Revenue Retention (NRR) analysis.

## 👩‍💻 Author

**Name:** Your Name

**GitHub:** Add your GitHub Profile Link

---

⭐ If you find this project useful, don't forget to star the repository!
