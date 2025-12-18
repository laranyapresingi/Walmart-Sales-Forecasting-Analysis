# 🛒 Walmart Sales Forecasting & Analysis

![Python](https://img.shields.io/badge/python-3670A0?style=for-the-badge&logo=python&logoColor=ffdd54)
![Pandas](https://img.shields.io/badge/pandas-%23150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/scikit--learn-%23F7931E.svg?style=for-the-badge&logo=scikit-learn&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-%23ffffff.svg?style=for-the-badge&logo=Matplotlib&logoColor=black)

## 📌 Executive Summary
This project analyzes sales data from 45 Walmart stores to identify the primary drivers of weekly revenue and build a predictive model for inventory planning. By leveraging machine learning, the project reveals how store-specific factors and seasonality outweigh broader economic indicators like inflation or fuel prices.

### **Key Insights**
* **Location Dominance:** Store identity is the strongest predictor of sales, accounting for over **60% of model importance**, suggesting that local store size and demographics are critical.
* **Macro-Resilience:** External factors like **CPI** and **Unemployment** showed weak linear correlations with sales, indicating a resilient business model during economic fluctuations.
* **Holiday Impact:** Statistical testing (T-Test) confirmed that holiday spikes are mathematically significant and not just random noise.

---

## 📊 Model Evaluation
I implemented a **Random Forest Regressor** to handle the non-linear relationships between variables.

### **1. Feature Importance**
The model prioritizes store-specific IDs and the specific week of the year over broader economic "flags."

<img width="785" height="536" alt="image" src="https://github.com/user-attachments/assets/c883c9b7-2b39-4d3b-84ef-dec641c0569f" />


### **2. Actual vs. Predicted Performance**
The model demonstrates high reliability ($R^2$ > 0.90) across most stores, though it tends to slightly under-predict extreme "Black Friday" outliers.

<img width="1059" height="684" alt="image" src="https://github.com/user-attachments/assets/7175ce5e-609b-4395-a251-26918d4dc4dd" />


### **3. Error Analysis (Residuals)**
The prediction errors follow a normal distribution centered at zero, proving that the model is unbiased.

<img width="712" height="563" alt="image" src="https://github.com/user-attachments/assets/cfdf257d-4415-45fd-a7cd-1ea74f97148a" />


---

## 🚀 Business Recommendations
* **Cluster-Based Staffing:** Shift from a national staffing model to one based on store performance clusters (High-Revenue vs. High-Volatility).
* **Safety Stock Optimization:** Increase safety stock specifically in stores with high standard deviation during the lead-up to Q4 holidays.
* **Promotion Timing:** Focus promotions on the weeks identified by the model as having the highest seasonal sensitivity (`WeekOfYear`).

---

## 🛠️ Tech Stack
* **Language:** Python
* **Libraries:** Pandas, Scikit-learn, Seaborn, Matplotlib, SciPy
* **Techniques:** K-Means Clustering, Random Forest Regression, Hypothesis Testing (T-Test/ANOVA)

---

### **How to Use**
1. Clone this repo.
2. Install requirements: `pip install -r requirements.txt`.
3. Run the Jupyter Notebook: `Walmart_Analysis.ipynb`.
