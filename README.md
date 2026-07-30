# Yelp Rating Drop Early-Warning System

This project builds an end-to-end early-warning system that predicts which restaurants on Yelp are likely to experience a rating decline in the near future. It integrates time-series feature engineering, an optimized Random Forest model, LLM-based complaint classification, and interactive dashboards to provide both predictive and explanatory insights.

The system is implemented across five reproducible Jupyter notebooks, each producing structured outputs used by subsequent stages.

---

## 1. Project Overview

The goal of this project is to detect restaurants at risk of a meaningful decline in customer satisfaction, defined as a drop of at least 0.3 stars in the future 7-day rolling average rating.  
The system combines:

- Data cleaning and time-series aggregation  
- A leakage-free, optimized Random Forest prediction model  
- SHAP-based interpretability  
- LLM complaint analysis using Llama 3.2 (via Ollama)  
- Plotly dashboards for monitoring and insight generation  

---

## 2. System Architecture

1. **Data Preparation**  
   - Load business and review data  
   - Clean text and timestamps  
   - Compute sentiment (VADER)  
   - Create rolling rating and sentiment features  
   - Output: `data/processed/reviews_features.csv`

2. **Optimized Rating-Drop Model**  
   - Business-driven label: future 7-day rating drop ≥ 0.3 stars  
   - Leakage-free feature engineering (29 numeric features)  
   - Dynamic SMOTE for imbalance  
   - Threshold tuning (optimal = 0.250)  
   - SHAP model interpretability  
   - Output: files in `models/` + `data/processed/reviews_features_optimized.csv`

3. **LLM Root Cause Analysis**  
   - Select negative reviews (stars ≤ 3)  
   - Classify complaints into seven categories  
   - Extract severity and explanations  
   - Output: `results/llm_complaint_analysis.csv`

4. **Dashboards and Reporting**  
   - Compute restaurant-level risk metrics  
   - Generate HTML dashboards  
   - Save a textual summary report  

---

## 3. Model Summary

- ROC AUC: 0.753  
- Accuracy: 0.703  
- Precision: 0.396  
- Recall: 0.661  
- F1-Score: 0.495  
- Optimal Threshold: 0.250  
- Features Used: 29 numeric, leakage-free features  

The model excludes all future-derived columns (such as `rating_7d_future`, 
`future_rating_14d`, or older `rating_drop`) to ensure realistic, deployable 
performance with zero data leakage.

Performance interpretation:
- ROC AUC of 0.753 represents strong discriminative ability
- 66% recall catches two-thirds of actual rating drops
- 40% precision is acceptable for early-warning systems
- All metrics reflect true production performance

---

## 4. LLM Root Cause Analysis

Negative reviews are processed using a locally deployed Llama 3.2 model
(via Ollama).  
For each review, the system extracts:

- Primary complaint issue  
- Seven structured complaint flags  
- Severity level  
- A brief explanatory summary  

Output saved to:

```
results/llm_complaint_analysis.csv
```

---

## 5. Dashboards

Three Plotly HTML dashboards are generated:

1. `dashboards/dashboard_overview.html`
   - Trends in average rating and risk score  
2. `dashboards/dashboard_alerts.html`
   - Top high-risk restaurants  
3. `dashboards/dashboard_llm_complaints.html`
   - Complaint and severity distribution from LLM analysis  

A textual summary is saved as `reports/4_dashboard.txt`.

---

## 6. Repository Structure

All pipeline paths are relative to the repository root. The notebooks locate
that root automatically when launched from either the root or `notebooks/`.

```
project_yelp_rating_alert_system/
├── data/
│   ├── raw/
│   └── processed/
├── models/
│   ├── rating_drop_model_optimized.pkl
│   ├── model_summary_optimized.csv
│   ├── model_comparison_summary.csv
│   └── feature_list_optimized.txt
├── figures/
│   ├── model_results_optimized.png
│   ├── threshold_optimization.png
│   └── shap_summary_optimized_rf.png
├── results/
│   ├── llm_complaint_analysis.csv
│   └── priority_reviews.csv
├── dashboards/
│   ├── dashboard_overview.html
│   ├── dashboard_alerts.html
│   └── dashboard_llm_complaints.html
├── reports/
│   ├── 1_data prep.txt
│   ├── 2_optimized model.txt
│   ├── 3_llm root cause analysis.txt
│   ├── 4_dashboard.txt
│   └── final_project report.txt
├── notebooks/
│   ├── 1_data_prep.ipynb
│   ├── 2_model_random_forest_OPTIMIZED_new.ipynb
│   ├── 3_llm_root_cause_analysis.ipynb
│   ├── 4_dashboard_and_report_OPTIMIZED.ipynb
│   └── 5_final_project_SIMPLE.ipynb
├── Yelp JSON/                 # Local source dataset; ignored by Git
├── README.md
├── .gitignore
└── .gitattributes
```

---

## 7. How to Run the Pipeline

Start Jupyter from the repository root (recommended) or from `notebooks/`.
Keep the Yelp business and review JSON files in `data/raw/`.

1. **Data Preparation**  
   Run: `notebooks/1_data_prep.ipynb`

2. **Model Training**  
   Run: `notebooks/2_model_random_forest_OPTIMIZED_new.ipynb`
   Produces optimized model + processed features

3. **LLM Analysis**  
   Run: `notebooks/3_llm_root_cause_analysis.ipynb`

4. **Dashboards & Reporting**  
   Run: `notebooks/4_dashboard_and_report_OPTIMIZED.ipynb`

5. **Full Pipeline**  
   Run: `notebooks/5_final_project_SIMPLE.ipynb`

---

## 8. Future Enhancements

- Time-based cross-validation  
- Generalize model to other cities  
- LLM-based action recommendations  
- Real-time risk scoring API  
- Full BI dashboard deployment  

---

## 9. Author

Fancheng  
UC San Diego – Master of Science in Business Analytics
