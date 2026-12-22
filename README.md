# Medical Insurance Cost Prediction Using Regression

Lightweight Streamlit web application powered by the **custom NumPy batch gradient descent regression models** from the original academic project ([Ritesh-A2/Medical-Insurance-cost-prediction-using-regression](https://github.com/Ritesh-A2/Medical-Insurance-cost-prediction-using-regression)).

All original Jupyter notebooks, datasets, and images are preserved untouched in `Medical-Insurance-cost-prediction-using-regression-main/`.

## Team Credits
- **Ritesh Chourasia**
- **Pawan Kumar**
- **Rajdeep Ranjan**

## Models Included (Pure NumPy)

Evaluated on a shared reproducible **80/20 split** (`seed=42`, `train=1,070`, `test=268`):

| Model | Features Used | R² | RMSE (USD) | MSE |
| :--- | :--- | ---: | ---: | ---: |
| Simple Linear Regression | `smoker` | 0.6666 | $7,306.60 | 53,386,346.73 |
| Multiple Linear Regression | `smoker`, `age`, `bmi` | 0.7952 | $5,726.33 | 32,790,902.07 |
| **Polynomial Regression ★** | `smoker`, `age`, `bmi`, `bmi_sq` | **0.7955** | **$5,722.81** | **32,750,525.62** |
| Ridge Regression (L2, λ=0.1) | `smoker`, `age`, `bmi` | 0.7822 | $5,906.06 | 34,881,495.24 |
| Lasso Regression (L1, λ=0.05) | `smoker`, `age`, `bmi` | 0.7907 | $5,789.00 | 33,512,476.90 |

## Run Locally

```powershell
pip install -r requirements.txt
python -m streamlit run app.py
```

Open `http://localhost:8501`.

## Deploy on Streamlit Community Cloud

1. Push this repository to GitHub (keep the `models/` folder containing `*.npz` and `metadata.json`).
2. Go to [share.streamlit.io](https://share.streamlit.io) → **New app**.
3. Select this repo and set **Main file path** to `app.py`.
4. Click **Deploy**.

## Disclaimer
Predictions are USD estimates from historical US medical insurance data (`n=1,338`). They are for educational purposes only and are not actual insurance quotations or medical advice.
