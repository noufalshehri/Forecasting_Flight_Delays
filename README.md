# ✈️ Flight Delay Prediction using Time Series Forecasting & Machine Learning

## 📌 Overview

Flight delays significantly impact airlines, airports, and passengers. Accurate forecasting can improve scheduling, optimize operations, and enhance travel planning.

This project develops a **time series forecasting system** to predict flight delays using historical U.S. airline data (2009–2018). It combines **classical statistical models** and **machine learning techniques** to analyze delay patterns, seasonality, and contributing factors such as weather and operational conditions.

---

## 🎯 Objectives

* Develop accurate models to predict flight delays
* Analyze seasonal and temporal patterns in delays
* Identify key contributing factors (weather, security, air traffic)
* Handle missing data using polynomial interpolation
* Evaluate models using RMSE, MAE, and MAPE
* Provide actionable insights for airlines and passengers

---

## 📊 Dataset

### 🔹 Scope

* U.S. domestic flights (2009–2018)
* ~68 million records across 10 datasets

### 🔹 Feature Types

| Type             | Features                                                |
| ---------------- | ------------------------------------------------------- |
| **Binary**       | CANCELLED, DIVERTED                                     |
| **Categorical**  | Airline (OP_CARRIER), ORIGIN, DEST, CANCELLATION_REASON |
| **Time-based**   | DAY, MONTH, YEAR, DAY_OF_WEEK                           |
| **Continuous**   | ARR_DELAY, DEP_DELAY, AIR_TIME, DISTANCE                |
| **Delay Causes** | WEATHER_DELAY, CARRIER_DELAY, NAS_DELAY, SECURITY_DELAY |

---

## ⚙️ Data Preprocessing

### ✔️ Missing Values

* Handled using **Polynomial Interpolation (order=5)**
* Preserved trends and temporal relationships

### ✔️ Outlier Handling

* Detected using **IQR method**
* Visualized using boxplots
* Removed extreme values while preserving data meaning

### ✔️ Feature Engineering

* Date features (month, week, quarter, weekend)
* Lag features (previous delays)
* Rolling averages (7-day window)
* Seasonal encoding (sin/cos transformations)
* Holiday indicators
* Weather data integration (temperature features)

### ✔️ Feature Selection

* Correlation-based filtering (threshold = 0.1)
* Selected most relevant features for ARR_DELAY prediction

---

## 📉 Time Series Analysis

* **Trend & Seasonality** detected using decomposition
* **ACF plot** revealed periodic patterns
* **Stationarity confirmed** using ADF test
* **Differencing applied** to handle trends and seasonality

---

## 🧠 Models Used

### 🔹 Classical Models

* ARIMA
* SARIMA
* Exponential Smoothing (ETS)
* Holt-Winters
* Seasonal Naive
* Moving Average

### 🔹 Machine Learning Models

* Linear Regression
* Ridge Regression
* Lasso Regression
* Decision Tree
* Gradient Boosting
* Support Vector Regression (SVR)

---

## ⚙️ Hyperparameter Tuning

* Grid Search optimization applied
* Example:

  * ARIMA: (p,d,q) = (4,1,5)
  * SARIMA: seasonal (2,0,2,12)
  * Gradient Boosting: optimized parameters
  * Ridge/Lasso: tuned alpha values

---

## 📈 Model Evaluation

### Metrics Used:

* RMSE (Root Mean Squared Error)
* MAE (Mean Absolute Error)
* MAPE (Mean Absolute Percentage Error)

---

## 🏆 Best Models

### ✔️ Classical Model

* **ARIMA (Non-differenced)**

  * RMSE: **7.85**
  * MAE: **5.75**

### ✔️ Machine Learning Model

* **Gradient Boosting (Tuned)**

  * RMSE: **6.79**
  * MAE: **5.33**

---

## 📊 Key Insights

* Strong **seasonality and temporal patterns** in flight delays
* **Outlier handling significantly improved performance**
* **Non-stationary data improved classical models**
* **Gradient Boosting achieved best overall performance**
* Weather and time-based features were highly influential

---

## ⚠️ Challenges

* Large dataset (~68M rows) required high computational resources
* Missing data handling without losing patterns
* Complex feature engineering without overfitting
* Integrating external weather datasets
* Balancing between statistical and ML models

---

## 💡 Impact

This system can help:

* Airlines optimize scheduling and resource allocation
* Airports reduce congestion and delays
* Passengers plan travel more effectively
* Improve overall operational efficiency

---

## 🚀 Future Work

* Deploy as a real-time prediction system
* Use deep learning models (LSTM, Transformer)
* Incorporate real-time weather and air traffic data
* Build an interactive dashboard

---

## 🛠️ Technologies Used

* Python
* Pandas & NumPy
* Scikit-learn
* Statsmodels
* Matplotlib / Seaborn

---

## 👩‍💻 Author

Nouf Alshehri
Master’s in Artificial Intelligence

---
