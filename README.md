# California Housing Price Prediction 🏠

This project focuses on predicting median house values in California using a variety of machine learning techniques. We perform extensive feature engineering, data visualization, and model evaluation to identify the primary drivers of real estate value.

## 📌 Project Overview

The goal of this project is to build a predictive model that estimates house prices based on various census and geographical features. The analysis transitions from basic data exploration to advanced regression techniques.

## 🛠️ Tech Stack

* **Languages:** Python
* **Libraries:** Pandas, NumPy, Scikit-learn, Seaborn, Matplotlib
* **Dataset:** California Housing Dataset (Source: [Kaggle](https://www.kaggle.com/datasets/shibumohapatra/house-price))

## 🚀 Key Features & Methodology

* **Data Cleaning:** Handled missing values (notably in `total_bedrooms`) and addressed data outliers.
* **Feature Engineering:** - Calculated **Haversine Distance** to major economic hubs (San Francisco and Los Angeles).
* Derived **Population Density** and **Non-Bedroom Room** counts.
* Applied **Log Transformations** to skewed features like `median_income` to improve model normality.


* **Preprocessing:** One-Hot Encoding for categorical geographical data (`ocean_proximity`) and Standard Scaling for numerical features.
* **Model Comparison:** Evaluated performance differences between **Linear Regression** and **Random Forest Regressor**.

## 📊 Results & Insights

Our models provided the following performance metrics:

| Model | R-squared () | Root Mean Squared Error (RMSE) |
| --- | --- | --- |
| **Linear Regression** | 0.5707 | ~$83,000 |
| **Random Forest** | **0.7748** | **$55,490** |

### Top Insights:

* **Income is King:** `log_median_income` was the most significant predictor of house value.
* **Proximity Matters:** Distance to major hubs (`hotspot_dist`) and being "Inland" were high-impact negative predictors.
* **Non-Linearity:** The significant jump in  from Linear Regression to Random Forest highlights that housing prices depend on complex, non-linear interactions between geography and demographics.

## 📂 Repository Structure

* `houseprice.ipynb`: The main Jupyter Notebook containing all analysis, code, and visualizations.
* `housing.csv`: The raw dataset used for training and testing.

## 💻 How to Run

1. Clone the repository.
2. Ensure you have the required libraries installed:
```bash
pip install pandas numpy seaborn matplotlib scikit-learn

```


3. Run the `houseprice.ipynb` notebook in Jupyter or Google Colab.
