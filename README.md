# Network Intrusion Detection System — UNSW-NB15

A machine learning pipeline that classifies network traffic as benign or malicious using the UNSW-NB15 dataset.

## Results

| Model | AUC-ROC | Attack Recall | Training Time |
|---|---|---|---|
| Logistic Regression | 0.9989 | 1.00 | 4.6s |
| Random Forest | 0.9996 | 1.00 | 12.5s |
| XGBoost | 0.9997 | 1.00 | 2.7s |

## Key Findings

- All three models achieved 100% recall on attack traffic — zero attacks missed
- Top predictive features: TTL values (sttl, dttl), destination load, and byte transfer volumes
- TTL anomalies are the strongest signal: attack tools craft packets with inconsistent TTL values that don't match real OS behavior

## Dataset

UNSW-NB15 — Australian Centre for Cyber Security  
2,540,044 records · 49 features · 9 attack categories

## Stack

Python · pandas · scikit-learn · XGBoost · imbalanced-learn

## Structure

notebooks/01_eda.ipynb — full pipeline from raw data to trained models  
results/figures/ — visualizations  
results/xgboost_ids_model.pkl — saved XGBoost model
