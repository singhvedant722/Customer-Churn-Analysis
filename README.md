# Customer Churn Analysis & Prediction

End-to-end analysis of telecom customer churn using Python and machine learning: exploratory data analysis, two predictive models, and business insights to improve customer retention.


## Objective
Identify which customers are likely to churn and which factors drive churn, so a business can target retention efforts.

## Dataset
Telco customer churn data (customer demographics, services, contract and billing details). About 26.5% of customers churned, so the classes are imbalanced.

## Tools
Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Jupyter Notebook

## Approach
1. **Data cleaning**: fixed data types, handled missing values, encoded categorical variables
2. **EDA**: churn by contract, tenure, charges and services
3. **Modelling**: Logistic Regression (scaled data) and Random Forest (300 trees, max depth 8), both with `class_weight="balanced"`, trained on a stratified 80/20 split
4. **Evaluation**: precision, recall, F1, ROC-AUC, confusion matrices
5. **Interpretation**: Random Forest feature importance and Logistic Regression coefficients

## Results

| Model | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|
| Logistic Regression | 0.507 | 0.786 | 0.616 | 0.841 |
| Random Forest | 0.533 | 0.783 | 0.634 | 0.844 |

![Model evaluation](images/06_model_evaluation.png)

Both models catch about 78% of customers who actually churn. Precision is about 52%, which is the trade-off of favouring recall on imbalanced data.

## Key Findings
- **Tenure**: new customers are the highest churn risk
- **Contract type**: month-to-month customers churn far more than 1 or 2 year contracts
- **Fiber optic internet** and **electronic check payment** are associated with higher churn

![Feature importance](images/07_feature_importance.png)

## Business Recommendations
1. Focus retention efforts on customers in their first months
2. Offer incentives to move month-to-month customers to longer contracts
3. Investigate fiber optic service quality and pricing
4. Encourage automatic payment methods

## Limitations and Next Steps
Hyperparameter tuning, decision threshold adjustment, and gradient boosting models.

## How to Run
```bash
git clone https://github.com/singhvedant722/Customer-Churn-Analysis.git
cd Customer-Churn-Analysis
pip install -r requirements.txt
jupyter notebook churn-analysis.ipynb
```
**Author:** Vedant Singh | [GitHub](https://github.com/singhvedant722)
## Power BI Dashboard

![Churn Dashboard](dashboard/churn_dashboard.png)

**Key insights:**
- Month-to-month customers churn at 42.7%, versus only 2.8% for two-year contracts.
- Customers paying by electronic check churn the most (45.3%).
- Fiber optic users churn at 41.9%, far above DSL users (19.0%).

The Power BI file is in the `dashboard` folder (`churn_dashboard.pbix`).