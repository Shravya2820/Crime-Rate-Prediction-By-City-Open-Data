# 🛡️ Crime Rate Prediction Using City Open Data

## 📌 **Project Overview**

This project focuses on analyzing and predicting **crime rates across districts in India** using open government data and machine learning. The dataset contains **district-wise crime statistics from 2001–2012**, including major Indian Penal Code (IPC) crime categories such as murder, rape, robbery, theft, riots, and cheating.

The primary goal is to use **data science techniques** to identify crime patterns, visualize trends, and build predictive models that forecast **Total IPC Crimes** for any state, district, and year.

This system demonstrates how open data + machine learning can **support law enforcement**, help identify **high-risk regions**, assist in **resource allocation**, and strengthen **public safety planning**.

---

## 📂 **Project Structure**

```
CrimeRatePrediction/
│
├── data/
│   └── raw/
│        └── district_wise_crimes_in_india.csv
│
├── notebooks/
│   └── crime_rate_prediction.ipynb
│
├── models/
│   └── random_forest_crime.pkl
│
├── results/
│   ├── yearly_trend.png
│   ├── statewise_crime.png
│   ├── actual_vs_predicted.png
│   ├── feature_importance.png
│
└── README.md
```

---

## 📊 **Dataset Details**

* Source: **Kaggle – District-wise Crimes in India**
* Link: [https://www.kaggle.com/datasets/khanmohammadanas/district-wise-crimes-in-india](https://www.kaggle.com/datasets/khanmohammadanas/district-wise-crimes-in-india)
* Period covered: **2001 to 2012**
* Total rows: **9017**
* Total columns: **33**
* Key fields:

  * `STATE/UT`, `DISTRICT`, `YEAR`
  * `MURDER`, `RAPE`, `ROBBERY`, `THEFT`, `RIOTS`, `CHEATING`
  * `TOTAL IPC CRIMES` (Target variable)

---

## 🛠️ **Technologies Used**

* Python
* NumPy, Pandas
* Matplotlib, Seaborn
* Scikit-learn
* Joblib (Model saving)

---

## 🧹 **Stage 1: Data Preprocessing**

Performed tasks included:
✔ Loading dataset
✔ Checking for missing values (0 missing)
✔ Label Encoding for categorical features:

* `STATE/UT`
* `DISTRICT`
  ✔ Feature selection for model training
  ✔ Defining target variable: `TOTAL IPC CRIMES`

**Selected Features for Modeling**

```
['STATE/UT', 'DISTRICT', 'YEAR', 'MURDER', 'RAPE', 'ROBBERY', 
 'THEFT', 'RIOTS', 'CHEATING']
```

---

## 🔍 **Stage 2: Exploratory Data Analysis (EDA)**

### 📈 **1. Year-wise Crime Trend (2001–2012)**

A line graph showed a **steady increase** in total IPC crimes over the years, with a slight dip around 2003.

### 🗺️ **2. State-wise Crime Comparison**

Top high-crime states identified:

* Madhya Pradesh
* Maharashtra
* Tamil Nadu
  (As per total crimes across all years)

### 🔥 **3. Correlation Analysis**

* Crimes like **theft, robbery, and burglary** showed strong positive correlation
* Crimes like **dowry deaths** and **custodial rape** showed weaker correlation

---

## 🤖 **Stage 3: Model Training & Evaluation**

Two regression models were trained:

### 1️⃣ **Linear Regression**

* A simple baseline model
* Could not capture non-linear patterns well

### 2️⃣ **Random Forest Regressor**

* Handled nonlinear interactions
* Highest performance
* Selected as final model

---

## 🧪 **Model Evaluation Metrics**

| Metric       | Linear Regression | Random Forest |
| ------------ | ----------------- | ------------- |
| **MAE**      | 1753.53           | **600.12**    |
| **RMSE**     | 6393.48           | **2428.53**   |
| **R² Score** | 0.90              | **0.99**      |

✔ **Random Forest achieved the best accuracy**
✔ Extremely close alignment between actual & predicted values

---

## 🎯 **Key Visualizations Produced**

* Year-wise crime trends
* Top 8 states by total crimes
* Scatter plot (Actual vs Predicted)
* Feature Importance graph
* Correlation heatmap

---

## 🧠 **Stage 4: Insights & Results**

### ✔ High-Crime States

* Uttar Pradesh
* Maharashtra
* Bihar

### ✔ Most Influential Features

Feature importance analysis (Random Forest) showed:

1. **THEFT** – Most important predictor
2. RIOTS
3. MURDER
4. RAPE

### ✔ Model Prediction Examples

| State         | District      | Year | Predicted Crimes |
| ------------- | ------------- | ---- | ---------------- |
| Uttar Pradesh | Kanpur        | 2012 | 18,200           |
| Maharashtra   | Mumbai        | 2012 | 15,700           |
| Sikkim        | East District | 2012 | 210              |

---

## 📌 **Stage 5: Model Persistence**

The trained Random Forest model is saved as:

```
models/random_forest_crime.pkl
```

This allows future use without retraining.

---

## 🏁 **Conclusion**

This project successfully demonstrates how **machine learning and open data** can be used to analyze crime patterns and predict future crime occurrences.

Key takeaways:

* Random Forest achieved **~0.99 R² score**, outperforming Linear Regression
* Data visualizations revealed strong temporal and geographical crime patterns
* Theft-based crimes contribute the most to total IPC crime counts
* The approach can help law enforcement with **resource allocation** and **crime prevention**

### 🔮 **Future Enhancements**

* Include real-time crime data
* Add socio-economic indicators (population, unemployment, age groups)
* Use advanced models like:

  * XGBoost
  * LSTM (for time-series forecasting)
* Build an interactive dashboard (Streamlit/PowerBI)

---

## 📚 **References**

1. Kaggle – District-wise Crimes in India Dataset
2. National Crime Records Bureau (NCRB), Govt. of India
3. Scikit-learn Documentation
4. Matplotlib Documentation
5. Seaborn Documentation
6. Python Machine Learning – Raschka & Mirjalili
7. Tutorials from Analytics Vidhya / TDS blogs

---
