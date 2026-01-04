# 📊 Stock Market Risk Classification using Machine Learning  
### (Asian Paints Ltd – Capstone Project)

---

## 📌 Project Overview

This project focuses on **classifying market risk regimes** for a selected stock using machine learning techniques.  
Rather than predicting stock prices, the objective is to **identify risk levels** based on statistical deviation in daily returns and use this information to support **risk-aware decision making**.

The project uses historical stock data of **Asian Paints Ltd** and applies multiple classification algorithms to determine whether the market condition falls under **High Risk, Medium Risk, or Low Risk**.

> **If today is stormy 🌩️, you carry an umbrella tomorrow.  
You don’t predict rain — you prepare for risk.**

---

## 📑 Table of Contents

- [📁 Dataset Description](#dataset-description)
- [🔬 Methodology](#methodology)
- [⚠️ Risk Classification Logic](#risk-classification-logic)
- [🤖 Machine Learning Models Used](#machine-learning-models-used)
- [📈 Model Performance Summary](#model-performance-summary)
- [🚀 Deployment & Live Prediction](#deployment--live-prediction)
- [📊 Visual Insights](#visual-insights)
- [🏁 Conclusion](#conclusion)
- [⚠️ Limitations](#limitations)
- [📁 Project Structure](#-project-structure)
- [🛠️ Tools & Libraries Used](#-tools--libraries-used)
- [👨‍💻 Authors and Contact](#-authors-and-contact)

---

## 📁 Dataset Description

- **Source:** Yahoo Finance (`yfinance`)
- **Stock:** Asian Paints Ltd (NSE)
- **Time Period:** January 2025 to 30 December 2025
- **Frequency:** Daily trading data

### Features Used:
- Open  
- High  
- Low  
- Close  
- Volume  
- Daily Return  
- Z-Score of Daily Return  

---

## 🔬 Methodology

1. Downloaded historical stock price data  
2. Cleaned and preprocessed the dataset  
3. Calculated **daily percentage returns**  
4. Standardized returns using **Z-score**  
5. Assigned **risk classes** based on statistical thresholds  
6. Trained multiple classification models  
7. Compared model performance  
8. Saved the best model and scaler  
9. Applied the model to **out-of-sample (post-30 Dec) data**

---

## ⚠️ Risk Classification Logic

Risk is defined using **Z-score of daily returns**, which measures how unusual a price movement is compared to historical behavior.

| Z-Score Range | Risk Class |
|--------------|-----------|
| Z < −1 | High Risk |
| −1 ≤ Z ≤ 1 | Medium Risk |
| Z > 1 | Low Risk |

### Rationale:
- **High Risk:** Abnormal negative deviation, elevated uncertainty  
- **Medium Risk:** Normal market behavior  
- **Low Risk:** Strong positive deviation, relatively stable conditions  

This approach focuses on **volatility and deviation**, not price direction.

---

## 🤖 Machine Learning Models Used

The following classification models were trained and evaluated:

- K-Nearest Neighbors (KNN)  
- Decision Tree Classifier  
- Support Vector Machine (SVM)  
- Random Forest Classifier  

All models were trained using the same feature set and evaluated on out-of-sample test data.

---

## 📈 Model Performance Summary

| Model | Accuracy |
|-----|----------|
| KNN | 94% |
| Decision Tree | 96% |
| SVM | 94% |
| **Random Forest** | **96%** |

### Final Model Selection:
**Random Forest Classifier**

**Reason:**
- Highest overall accuracy  
- Better balance between precision and recall  
- Robust performance on minority risk classes  
- Reduced overfitting due to ensemble learning  

---

## 🚀 Deployment & Live Prediction

Deployment refers to **using a trained model on new, unseen data without retraining**.

### How deployment was implemented:
- The trained model and scaler were saved using `joblib`
- A separate Jupyter notebook was created for inference
- Fresh stock data **after 30 December 2025** was fetched
- The same preprocessing pipeline was applied
- Risk classes were predicted for each new trading session

Each predicted risk class represents the **current market regime**, which is practically used to guide **next-session decisions**.

---

## 📊 Visual Insights

### Z-Score Risk Indicator
This visualization shows how daily returns deviate from their historical mean.  
Horizontal threshold lines at +1 and −1 standard deviations represent abnormal market movements and form the basis of risk classification.

![Z-Score Risk Indicator](images/z_score_risk_indicator.png)

---

### Risk Class Distribution
This plot displays the frequency of High, Medium, and Low risk observations.  
It highlights the natural imbalance in financial risk data, where extreme risk events occur less frequently.

![Risk Class Distribution](images/risk_class_distribution.png)

## 🏁 Conclusion

This project demonstrates how machine learning can be applied to **financial risk classification** rather than price forecasting. By leveraging statistical deviation through Z-scores and combining it with robust classification models, the system effectively identifies prevailing market risk regimes.

The Random Forest model achieved the best overall performance and was successfully deployed on new trading data, showcasing a complete end-to-end machine learning pipeline from data acquisition to real-world inference.

The project emphasizes **risk awareness over prediction**, aligning with practical financial decision-making frameworks.

---

## ⚠️ Limitations

- The dataset exhibits **class imbalance**, with medium-risk observations dominating  
- The model does not forecast future prices or returns  
- Sudden overnight news events or macroeconomic shocks are not captured  
- Risk classification assumes short-term persistence of market conditions  
- Model performance depends on historical volatility patterns  

---
## 📁 Project Structure
```
asian-paints-risk-classification/
│
├── notebooks/
│   ├── Asian_Paints_Risk_Model.ipynb
│   └── Asian_Paints_Risk_Prediction.ipynb
│
├── models/
│   ├── Risk_Classification_Model.pkl
│   ├── Scaler.pkl
│   ├── mean_return.pkl
│   └── std_return.pkl
│
├── images/
│   ├── z_score_risk_indicator.png
│   └── risk_class_distribution.png
│
├── README.md
└── requirements.txt
```

---

## 🛠️ Tools & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook
- Joblib

---

## 👨‍💻 Author & Contact
**Author:** Mohd Walid Ansari  
**Email:** [walidmohd2532001@gmail.com](mailto:walidmohd2532001@gmail.com)  
**GitHub:** [mohdwalid253](https://github.com/mohdwalid253)   
**LinkedIn:** [Mohd Walid Ansari](https://www.linkedin.com/in/mohdwalidansari/)