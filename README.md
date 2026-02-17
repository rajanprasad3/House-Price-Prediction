# 🏠 House Price Prediction using Linear & Multiple Regression

Predicting residential property prices using Linear Regression, Multiple Linear Regression, and Gradient Descent.  
This project demonstrates fundamental regression techniques and optimization from scratch.

---

## 📌 Project Overview

Accurate house price estimation is critical for buyers, sellers, and real estate businesses.  
This project builds regression models to predict house prices using structured housing data and compares different modeling approaches.

---

## 🎯 Objectives

- Implement **Simple Linear Regression**
- Build **Multiple Linear Regression**
- Implement **Gradient Descent from scratch**
- Compare model performance
- Extract business insights from model coefficients

---

## 📁 Dataset

- **Source:** Kaggle – King County House Sales Dataset  
- **Records:** 21,000+ properties  
- **Target Variable:** `price`

### Key Features:
- `sqft_living`
- `bedrooms`
- `bathrooms`
- `grade`
- `floors`
- `sqft_above`
- `sqft_basement`
- `yr_built`
- `zipcode`

---

## 🛠️ Tech Stack

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## 🔬 Methodology

### 1️⃣ Data Preprocessing
- Removed unnecessary columns (id, date)
- Checked for missing values
- Selected relevant numerical features

### 2️⃣ Simple Linear Regression
- Used `sqft_living` to predict house price
- Evaluated using R² and RMSE
- Visualized regression line

### 3️⃣ Multiple Linear Regression
- Used multiple features for improved accuracy
- Compared performance with simple regression

### 4️⃣ Gradient Descent (From Scratch)
- Implemented cost function manually
- Optimized parameters iteratively
- Compared results with Scikit-learn model

---

## 📈 Model Performance

| Model | R² Score |
|-------|----------|
| Simple Linear Regression | ~0.52 |
| Multiple Linear Regression | ~0.72 |
| Gradient Descent | Comparable to Simple LR |

---

## 📊 Visualizations

- Regression Line Plot
- Feature Correlation Heatmap
- Residual Analysis
- Actual vs Predicted Scatter Plot

---

## 🔍 Key Insights

- `sqft_living` is the strongest predictor of price.
- Property `grade` significantly increases valuation.
- Bathrooms impact price more than bedrooms.
- Larger living areas lead to higher price appreciation.

---

## 💡 Business Implications

- Real estate agencies can estimate fair property pricing.
- Buyers can evaluate if listings are overpriced.
- Developers can understand features that drive maximum value.

---

## 🚀 Future Improvements

- Add Polynomial Regression
- Apply Regularization (Ridge/Lasso)
- Deploy model using Streamlit
- Add cross-validation pipeline

---

## 📂 Project Structure

```
house-price-prediction/
│
├── data/
│   └── kc_house_data.csv
├── notebooks/
│   └── regression_model.ipynb
├── requirements.txt
└── README.md
```

---

## 📌 Conclusion

This project demonstrates core regression concepts, model comparison, and optimization techniques.  
It showcases both practical implementation using Scikit-learn and mathematical understanding through Gradient Descent implementation.

---

⭐ If you found this project useful, consider giving it a star!
