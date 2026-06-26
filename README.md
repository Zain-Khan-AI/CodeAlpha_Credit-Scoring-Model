# Creditworthiness Prediction Pipeline

An end-to-end machine learning project to predict individual credit risk and loan default probability using historical financial data.

## 🚀 Project Overview
This repository implements a classification workflow designed to evaluate credit applicants. The project addresses the critical banking challenge of credit risk assessment by benchmarking multiple algorithms, transforming raw financial records, and focusing on risk-minimizing evaluation metrics.

## 📊 Key Features
*   **Feature Engineering**: Derived financial health metrics from customer income, debts, and past payment history.
*   **Multi-Model Benchmarking**: Evaluated and compared Logistic Regression, Decision Trees, Random Forest, and Gradient Boosting.
*   **Risk-Centric Evaluation**: Optimization focused heavily on **Recall** to minimize financial lending losses by catching maximum potential defaults.

## 🛠️ Tech Stack
*   **Language**: Python 3.x
*   **Machine Learning**: Scikit-Learn
*   **Data Libraries**: Pandas, NumPy
*   **Visualization**: Matplotlib, Seaborn

## 📈 Model Performance Benchmark

Here is the performance summary across all tested models:

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
| :--- | :---: | :---: | :---: | :---: | :---: |
| **Logistic Regression** | 0.5054 | 0.6972 | 0.5231 | 0.5978 | 0.4933 |
| **Decision Tree** | 0.5288 | 0.7054 | 0.5652 | 0.6276 | 0.4979 |
| **Random Forest** | 0.6667 | 0.7030 | 0.9098 | 0.7932 | 0.4982 |
| **Gradient Boosting** | **0.6917** | **0.7021** | **0.9745** | **0.8162** | **0.5137** |

### 🔍 Key Insights:
*   **Best Performer**: **Gradient Boosting** achieved the highest Accuracy (69.17%) and an exceptional Recall (97.45%), making it the safest model for catching high-risk defaults.
*   **Next Steps (Future Scope)**: While Recall is high, the ROC-AUC across all models is near `0.50` (indicating random classifier behavior). Future updates will focus on hyperparameter tuning, handling class imbalance via SMOTE, and advanced feature selection to boost the ROC-AUC score.


