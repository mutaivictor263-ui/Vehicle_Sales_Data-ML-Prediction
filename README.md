#  Car Price Prediction Project

##  Overview
This project focuses on predicting used car prices using machine learning techniques. The workflow includes data cleaning, feature engineering, exploratory data analysis (EDA), model training, and evaluation using multiple regression algorithms.

---

##  Dataset
- Source: `car_prices.csv`
- Contains features such as:
  - Make, model, trim
  - Odometer reading
  - Selling price (target variable)
  - Vehicle condition attributes
  - Sale date

---

## ⚙️ Project Workflow

### 1. Data Preprocessing
- Removed irrelevant columns (e.g., VIN)
- Converted date column into:
  - Year
  - Month
  - Day
- Handled missing values by dropping null rows
- Created new feature:
  - **Car Age = 2026 - Year**
- Dropped original date and year columns

---

### 2. Exploratory Data Analysis (EDA)
- Distribution of selling prices
- Relationship between odometer and price
- Correlation heatmap for numerical features

---

### 3. Feature Engineering
- Label encoding for categorical variables
- Standard scaling for numerical features

---

### 4. Model Training
The following models were trained:
- Linear Regression
- Ridge Regression
- Lasso Regression
- Decision Tree Regressor
- Random Forest Regressor
- XGBoost Regressor
- Gradient Boosting Regressor
- K-Nearest Neighbors (KNN)

---

### 5. Model Evaluation
Metrics used:
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

Cross-validation was also applied to improve reliability.

---

### 6. Pipeline Implementation
- Built preprocessing pipelines using:
  - `ColumnTransformer`
  - `Pipeline`
- Separate pipelines for:
  - Numerical features
  - Categorical features
- Combined with models for end-to-end training

---

##  Results
- Multiple models were compared
- XGBoost and Random Forest showed strong performance
- Final predictions visualized using Actual vs Predicted plots

---

##  Feature Importance
- Random Forest used to identify key features influencing car prices

---

## Future Improvements
- Hyperparameter tuning
- Use larger dataset
- Deploy model using Flask/FastAPI
- Integrate real-time prediction API

---

##  Tech Stack
- Python
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn

---

## Project Structure


---

##  How to Run

```bash
pip install -r requirements.txt
jupyter notebook car_p.ipynb
