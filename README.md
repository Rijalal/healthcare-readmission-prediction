# Healthcare Patient Readmission Prediction

## Overview
Machine learning project predicting 30-day hospital readmission for 
diabetic patients using clinical data from 130 US hospitals (1999-2008).
Built to demonstrate responsible healthcare ML with full explainability,
ethical considerations, and clinical context.

## Key Results
- XGBoost model achieved AUC 0.6248 on holdout test set
- Consistent with published literature benchmark of 0.60-0.75
  for administrative data readmission models
- SHAP explainability provides audit trail for every prediction
- Ethical considerations section addresses fair lending and bias

## Key Clinical Findings
- Diabetes medication status is the strongest predictor of readmission
- Discharge disposition significantly impacts readmission risk
- Older patients (70+) readmit at 10.4% vs 6.2% for under 30
- Patients on 15+ medications readmit at 10.1% vs 5.9% for 1-5 meds
- Insulin dose increases during admission signal higher readmission risk

## Model Performance

| Model | AUC-ROC |
|-------|---------|
| XGBoost | 0.6248 |
| Random Forest | 0.5902 |
| Logistic Regression | 0.5774 |

## Project Structure

| Notebook | Description |
|----------|-------------|
| 01_data_loading | Load 101k admissions, explore target variable |
| 02_cleaning | Remove leakage, encode features, impute missing |
| 03_eda | 5 clinical charts exploring readmission patterns |
| 04_modeling | Train and compare 3 ML models |
| 05_explainability | SHAP feature importance and waterfall analysis |
| 06_insights | Clinical insights report with ethical considerations |
| 07_dashboard | Interactive Plotly dashboard |

## Tools Used
Python, Pandas, NumPy, Scikit-learn, XGBoost, SHAP,
Imbalanced-learn, Matplotlib, Seaborn, Plotly

## Data
Download the dataset from UCI ML Repository:
https://archive.ics.uci.edu/dataset/296/diabetes+130-us+hospitals+for+years+1999-2008

Place diabetic_data.csv in the data/ folder before running notebooks.

## How to Run
1. Clone this repo
2. Download dataset from link above
3. Run pip install -r requirements.txt
4. Open notebooks in order 01 through 07
5. Open dashboard/readmission_dashboard.html for interactive visualization

## Ethical Considerations
This model is intended as decision support only. It must not be used
to deny care. Predictions should always be reviewed by qualified
healthcare professionals before any clinical decision is made.
Full ethical considerations are discussed in notebook 06_insights.
