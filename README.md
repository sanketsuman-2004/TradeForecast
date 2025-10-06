# 📈 TradeForecast

This project focuses on **predicting stock market prices and trends** using both **regression and classification models**. The dataset contains key financial features such as *Open, High, Low, Previous Close, Last Traded Price, Change, Percentage Change, Volume, Industry,* and *Series*.  

The aim is to build models that can:  
- **Predict stock prices** (regression task)  
- **Classify market trends** (classification task: positive vs. negative change)  

---

## 🚀 Features  
- End-to-end **data preprocessing** (cleaning, encoding, scaling).  
- **Regression models** to predict stock prices.  
- **Classification models** to predict stock trend directions.  
- Model evaluation using **industry-standard metrics**.  
- Comparison between **SVM, Logistic Regression, Random Forest, and Linear Regression**.  

---

## 🛠️ Tech Stack  

**Languages & Libraries:**  
- Python  
- NumPy, Pandas  
- Matplotlib, Seaborn  
- Scikit-learn  

**Preprocessing Tools:**  
- StandardScaler, RobustScaler  
- One-Hot Encoding (Industry)  
- Label Encoding (Series)  

---

## 🔍 Methodology  

### 1. Data Preprocessing  
- Cleaned dataset and handled missing values.  
- Applied encoding techniques for categorical features.  
- Used scaling methods to normalize input features.  

### 2. Regression Models  
- Built models to predict **Last Traded Price**.  
- Evaluated performance using **RMSE** and **MAE**.  

### 3. Classification Models  
- Converted **Percentage Change** into binary target (positive/negative).  
- Implemented **SVM, Linear SVM, and Logistic Regression**.  
- Tuned hyperparameters with **GridSearchCV**.  
- Evaluated with **accuracy, precision, recall, F1-score, and confusion matrix**.  

### 4. Random Forest Models  
- Applied **Random Forest** for both regression (price prediction) and classification (trend prediction).  
- Compared results against SVM and Linear Regression models.  

---

## 📊 Model Evaluation  

**Regression Metrics:**  
- Root Mean Squared Error (RMSE)  
- Mean Absolute Error (MAE)  

**Classification Metrics:**  
- Accuracy  
- Precision, Recall, F1-score  
- Confusion Matrix  

---

## 📌 Results  
- Regression models successfully predicted **Last Traded Price** with acceptable error margins.  
- Classification models provided reliable predictions of **stock movement trends**.  
- **Random Forest** outperformed other models in terms of **robustness and generalization**.  

---

## 🎯 Key Takeaways  
- Built, optimized, and evaluated **machine learning models** for financial datasets.  
- Applied **feature engineering, model selection, and performance evaluation** in a real-world inspired project.  
- Compared traditional ML models with ensemble learning (Random Forest).  
