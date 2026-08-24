# QuickCart Stockout Risk Prediction

> **Predicting inventory stockout risk before it becomes a business problem.**

An end-to-end Machine Learning project that analyzes QuickCart's inventory, product, supplier, store, and event data to classify products into **Safe, At-Risk, and Imminent** stockout categories.

## What This Project Does

- Analyzes **21,600 daily inventory records**
- Combines data from **5 business datasets**
- Identifies patterns behind stockout risk
- Engineers inventory and supplier-related features
- Compares multiple Machine Learning models
- Identifies the most important risk signals
- Converts model results into actionable business insights

## Models

- Logistic Regression
- Random Forest
- Gradient Boosting
**Best overall model:** Gradient Boosting  
**Accuracy:** ~95%  
**Macro F1:** ~0.91
Logistic Regression achieved the strongest recall for the **Imminent** stockout class, making it particularly useful when catching potential stockouts is the priority.

## Key Insights

**Festival periods** showed substantially higher stockout risk.
**Supplier reliability** was an important factor in inventory risk.
Products with lower **days of cover** were more likely to become Imminent.
**Bakery** showed the highest Imminent stockout rate among categories.
Inventory coverage and replenishment-related features were among the strongest predictive signals.

##  Tech Stack
Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter Notebook

## Business Impact
The project demonstrates how Machine Learning can support proactive inventory management by identifying risky products early, helping teams prioritize replenishment and reduce potential stockout situations.

## Author
Deepshikha Jhala
