# 💳 Credit Card Fraud Detection & Business Intelligence Dashboard

## 📌 Project Overview

This project uses Machine Learning to detect fraudulent credit card transactions and Power BI to visualize key business insights.

The objective is to accurately classify fraudulent transactions while handling a highly imbalanced dataset using appropriate evaluation metrics such as Precision, Recall, and F1-Score.

In addition to the machine learning models, an interactive Power BI dashboard was developed to present fraud statistics and business insights in a user-friendly manner.
## 🚀 Features

- Detects fraudulent credit card transactions using Machine Learning.
- Handles highly imbalanced data using appropriate evaluation metrics.
- Implements and compares multiple classification models:
  - Logistic Regression
  - Decision Tree
  - Random Forest
- Evaluates models using Accuracy, Precision, Recall, F1-Score, and Confusion Matrix.
- Interactive Power BI dashboard for business insights.
## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Power BI
- Jupyter Notebook
## 📂 Project Structure

```text
credit-card-fraud-detection/
│
├── dashboard/
│   └── dashboard.png
│
├── notebook/
│   └── Credit_Card_Fraud_Detection.ipynb
│
├── README.md
├── requirements.txt
└── .gitignore
```
## 📂 Dataset

The dataset used in this project is publicly available on Kaggle.

**Dataset:** [Credit Card Fraud Detection Dataset](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)

> **Note:** The dataset is not included in this repository because of GitHub's file size limits. Download it from the Kaggle link above and update the dataset path in the notebook if necessary before running the project.

## 📊 Model Performance

| Model | Accuracy | Precision | Recall | F1-Score |
|--------|----------|-----------|--------|----------|
| Logistic Regression | 93% | 97% | 89% | 93% |
| Decision Tree | 91% | 93% | 89% | 91% |
| Random Forest | 92% | 98% | 87% | 92% |

**Observation:** Logistic Regression provided the best balance between Precision and Recall for this dataset, making it the preferred model for fraud detection.
## 💡 Business Insights

- Fraudulent transactions account for only **0.17%** of all transactions, indicating a highly imbalanced dataset.
- Fraud transactions have a higher average transaction amount than legitimate transactions.
- Accuracy alone is not sufficient for evaluating fraud detection models because of class imbalance.
- The Power BI dashboard provides an interactive overview of fraud statistics and transaction patterns.
## 📈 Power BI Dashboard

The dashboard provides an interactive overview of fraud statistics, transaction distribution, and business insights.

### Dashboard Preview

![Credit Card Fraud Dashboard](dashboard/dashboard.png)

## 🔮 Future Improvements

- Experiment with advanced ensemble models such as XGBoost and LightGBM.
- Perform hyperparameter tuning to improve model performance.
- Deploy the trained model as a web application using Flask or Streamlit.
- Integrate real-time fraud detection with live transaction data.
