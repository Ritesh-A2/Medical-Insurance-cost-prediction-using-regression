
# 🏥 Medical Insurance Cost Prediction Using Regression

A machine learning web application built using **Python, NumPy, and Streamlit** to predict medical insurance charges using custom regression algorithms implemented from scratch.

The project explores and compares five regression techniques using a real-world medical insurance dataset.

[![Live Demo](https://img.shields.io/badge/Live_Demo-Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white)](https://medical-insurance-cost-prediction-using-regression-7d9pkopjhxv.streamlit.app/)
![Python](https://img.shields.io/badge/Python-3.x-blue?style=for-the-badge&logo=python&logoColor=white)
![NumPy](https://img.shields.io/badge/NumPy-Regression-013243?style=for-the-badge&logo=numpy&logoColor=white)

### 🚀 [Launch Live Application](https://medical-insurance-cost-prediction-using-regression-7d9pkopjhxv.streamlit.app/)

---

## 📸 Application Screenshots

### Insurance Cost Prediction Dashboard

![Insurance Prediction Dashboard](Images/Screenshot1.png)

### Model Comparison and Analytics

![Regression Model Comparison](Images/Screenshot2)

---

## 📌 Project Overview

This project predicts medical insurance charges based on selected personal and health-related characteristics using five custom NumPy regression models.

Unlike typical implementations using prebuilt regression estimators, the learning algorithms here use manually implemented batch gradient descent.

The application allows users to select a regression model, enter their details, and view estimated annual charges along with actual test-set performance metrics.

### ✨ Key Features

- Interactive insurance cost prediction
- Five custom NumPy regression models
- Real-time predictions using trained model weights
- Model selection and comparison
- R², RMSE, and MSE evaluation metrics
- Visual comparison of model predictions
- Lightweight Streamlit interface
- Cloud-hosted public demo

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| NumPy | Regression algorithms and numerical computation |
| Pandas | Dataset processing |
| Streamlit | Interactive web application |
| Plotly | Interactive model comparison charts |
| GitHub | Version control |
| Streamlit Community Cloud | Application hosting |

---

## 📊 Dataset Information

**Dataset:** Medical Insurance Dataset (Kaggle)

- Total records: 1,338
- Input features: 6
- Target variable: `charges`
- Train-test split: 80:20
- Training samples: 1,070
- Testing samples: 268
- Random seed: 42

The original dataset includes:

`age`, `sex`, `bmi`, `children`, `smoker`, `region`, `charges`

**Note:** The deployed regression models use selected features, primarily smoking status, age, and BMI. The polynomial model additionally uses BMI squared.

---

## 🤖 Regression Models and Performance

All models were evaluated on the same reproducible test split.

| Regression Model | R² Score | RMSE (USD) | MSE |
|---|---:|---:|---:|
| Simple Linear | 0.6666 | $7,306.60 | 53,386,346.73 |
| Multiple Linear | 0.7952 | $5,726.33 | 32,790,902.07 |
| **Polynomial Regression ⭐** | **0.7955** | **$5,722.81** | **32,750,525.62** |
| Ridge (L2) | 0.7822 | $5,906.06 | 34,881,495.24 |
| Lasso (L1) | 0.7907 | $5,789.00 | 33,512,476.90 |

### 🏆 Best Performing Model

**Polynomial Regression**

- R² Score: **0.7955**
- RMSE: **$5,722.81**
- MSE: **32,750,525.62**

The polynomial model achieves the highest R² and lowest RMSE among the five evaluated models.

---

## ⚙️ How It Works

1. User selects a regression algorithm.
2. User enters age, BMI, and smoking status.
3. The application prepares the input features.
4. Saved training normalization parameters are applied.
5. Custom NumPy model weights generate a prediction.
6. The predicted charge is converted back to its original USD scale.
7. Prediction results and model evaluation metrics are displayed.

---

## 💻 Run Locally

Clone the repository:

```bash
git clone https://github.com/Ritesh-A2/Medical-Insurance-cost-prediction-using-regression.git
cd Medical-Insurance-cost-prediction-using-regression
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Start the Streamlit application:

```bash
python -m streamlit run app.py
```

Open:

http://localhost:8501

---

## ☁️ Deployment

The application is deployed using **Streamlit Community Cloud**.

**Live Application:**

https://medical-insurance-cost-prediction-using-regression-7d9pkopjhxv.streamlit.app/

The trained model artifacts are stored in the `models/` directory and loaded directly by the Streamlit application.

---

## 📚 Original Research

The original academic project includes Jupyter notebooks covering:

1. Data Preprocessing
2. Exploratory Data Analysis and Visualization
3. Feature Selection
4. Simple Linear Regression
5. Multiple Linear Regression
6. Polynomial Regression
7. Ridge and Lasso Regression

The original notebooks and datasets have been preserved alongside the deployed application.

---

## 👨‍💻 Team Members

- **Ritesh Chourasia**
- **Pawan Kumar**
- **Rajdeep Ranjan**

---

## ⚠️ Disclaimer

Predictions are estimates based on historical US medical insurance data. They are intended for educational and research purposes only and do not represent actual insurance quotations or medical advice.
