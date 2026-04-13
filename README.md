# 📊 Bitcoin Price Prediction using Machine Learning

## 📌 Project Overview

This project focuses on analyzing Bitcoin price trends and predicting whether the price will go up or down using machine learning models.

The goal is not just prediction, but understanding how financial data behaves and how machine learning can be applied to time-series data.

---

## 📊 Data Source

- Bitcoin historical data collected using Python (`yfinance`)
- Data includes Open, High, Low, Close, and Volume

---

## ⚙️ Steps Performed

### 🔹 1. Data Cleaning

- Handled missing values
- Ensured correct data types

### 🔹 2. Feature Engineering

- Created Moving Averages:
  - MA50 (50-day average)
  - MA200 (200-day average)

- Calculated Daily Returns
- Created target variable:
  - 1 → Price goes UP
  - 0 → Price goes DOWN

---

### 🔹 3. Model Building

Trained multiple machine learning models:

- Logistic Regression
- Random Forest
- XGBoost

---

### 🔹 4. Model Evaluation

Models were evaluated using:

- Accuracy
- Recall
- ROC-AUC Score

---

## 📈 Visualizations

- Bitcoin Price Over Time
- Bitcoin Price with 50-Day & 200-Day Moving Averages
- Daily Return Distribution
- 30-Day Smoothed Price Trend
- Bitcoin Volatility
- ROC Curve
- Model Comparison (Accuracy, Recall, AUC)
- Prediction Comparison (0 vs 1)

---

## 📊 Results

| Model               | Accuracy | Recall | ROC-AUC |
| ------------------- | -------- | ------ | ------- |
| Logistic Regression | ~50%     | ~0.59  | ~0.86   |
| Random Forest       | ~52%     | ~0.45  | ~0.83   |
| XGBoost             | ~49%     | ~0.48  | ~0.83   |

👉 Logistic Regression was selected as the final model due to its simplicity and comparable performance.

---

## 🧠 Key Learnings

- Financial data is highly volatile and difficult to predict
- Accuracy alone is not sufficient for evaluation
- ROC-AUC is an important metric for classification problems
- Feature engineering plays a crucial role
- Data visualization helps in understanding trends better

---

## 🚀 Future Improvements

- Use advanced time-series models (LSTM, ARIMA)
- Improve feature engineering with lag features
- Deploy the model using Streamlit

---

## 💻 Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn
- XGBoost

---

## 📌 Conclusion

This project demonstrates how machine learning can be applied to financial data. Even though prediction accuracy is moderate, the project highlights the importance of data understanding, feature engineering, and proper evaluation techniques.

---
