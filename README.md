# 🏠 House Price Prediction using Linear, Ridge & Lasso Regression

## 📘 Overview
This project focuses on predicting **house prices** using different regression techniques — **Linear Regression**, **Ridge Regression**, and **Lasso Regression**.  
It demonstrates key concepts in machine learning such as **feature engineering**, **regularization**, **cross-validation**, and **model performance comparison**.

---

## 🧩 Dataset
The dataset used is the **Ames Housing Dataset** (a popular alternative to the Boston dataset).  
It contains **numerical and categorical features** describing various aspects of residential homes, such as:

- Lot size  
- Number of rooms and bathrooms  
- Neighborhood  
- Quality and condition ratings  

The target variable is **SalePrice** — the price of the house.

---

## ⚙️ Steps and Workflow

1. **Data Preprocessing**
   - Handled missing values  
   - Applied one-hot encoding for categorical features  
   - Scaled numerical columns using `StandardScaler`  

2. **Model Training**
   - Trained **Linear**, **Ridge**, and **Lasso** Regression models  
   - Used `GridSearchCV` for hyperparameter tuning  
   - Performed **5-fold cross-validation**  

3. **Model Evaluation**
   - Compared models based on **R² Score** and **RMSE**  
   - Ridge Regression achieved the best performance on test data  

---

## 📊 Results

| Model              | R² Score | RMSE        |
|--------------------|----------|-------------|
| Linear Regression  | 0.825    | 36619.96    |
| Ridge Regression   | **0.850** | **33903.04** |
| Lasso Regression   | 0.783    | 40731.47    |

Ridge Regression provided the best generalization by balancing bias and variance through regularization.

---

## 🧠 Key Learnings

- Importance of **regularization** to prevent overfitting  
- Difference between **L1 (Lasso)** and **L2 (Ridge)** penalties  
- How to use **cross-validation** and **GridSearchCV** effectively  
- Handling mixed data (categorical + numerical) with preprocessing pipelines  

---

## 🚀 Tech Stack

- **Python**
- **Pandas**, **NumPy**
- **Scikit-learn**
- **Matplotlib**, **Seaborn**

---

## ▶️ How to Run

1. Clone this repository:
   ```bash
   git clone https://github.com/yourusername/House-Price-Prediction-Using-Ridge-Lasso.git
