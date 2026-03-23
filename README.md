# Crop Yield Prediction in Argentina using Machine Learning

## Overview

This project explores the use of machine learning techniques to predict agricultural crop yields in Argentina based on structural variables such as sown area, harvested area, crop type, province, and year.

The analysis focuses on key agricultural regions including Buenos Aires, Córdoba, Santa Fe, and Entre Ríos, which are central to Argentina’s cereal production. The goal is to evaluate how well yield can be predicted using historical data and to assess the performance of different regression models.

---

## Objectives

* Develop and compare multiple regression models to predict crop yield (kg/ha)
* Evaluate the impact of structural variables on model performance
* Apply cross-validation to ensure model generalization
* Optimize model performance through hyperparameter tuning

---

## Dataset

* **Source:** Argentina National Public Data Portal
* **Dataset:** Agricultural Estimates
* **Content:**

  * Sown area (hectares)
  * Harvested area (hectares)
  * Production (tonnes)
  * Yield (kg/ha)
  * Crop type, province, and year

The dataset includes multiple crops across 23 provinces and over 50 agricultural cycles.

---

## Methodology

### Data Preparation

* Removed irrelevant and redundant columns
* Translated and standardized feature names
* Handled missing values and incorrect data types
* Filtered dataset to selected provinces and crops
* Removed zero and duplicate values
* Converted categorical variables using one-hot encoding

### Feature Engineering

* Extracted year from crop cycles
* Created a clean and structured dataset for modeling

### Modeling Approach

The following regression models were implemented:

* Linear Regression
* Decision Tree
* Random Forest
* Support Vector Regression (SVR)

### Preprocessing

* Applied **RobustScaler** to handle outliers effectively
* Used **cross-validation (k-fold)** for reliable evaluation

### Hyperparameter Tuning

* Performed **GridSearchCV** to optimize model performance

---

## Evaluation Metrics

* R² (coefficient of determination)
* Mean Absolute Error (MAE)
* Root Mean Squared Error (RMSE)

---

## Results

* **Random Forest** achieved the best performance:

  * R² ≈ 0.91
  * Lowest prediction error across metrics
* Decision Tree showed good performance but risk of overfitting
* Linear Regression captured general trends but failed with non-linear relationships
* SVR consistently underperformed

---

## Key Takeaways

* Ensemble models like Random Forest are highly effective for structured agricultural data
* Structural variables alone can provide strong predictive power
* Cross-validation is essential to ensure model robustness
* Including additional variables (e.g., weather, soil conditions) could significantly improve performance

---

## Limitations

* The model does not include meteorological or environmental variables
* Results reflect patterns within the available dataset rather than full real-world complexity

---

## Tools & Technologies

* Python
* Pandas, NumPy
* Scikit-learn
* Matplotlib

---

## Future Work

* Incorporate weather and soil data
* Explore advanced models (e.g., Gradient Boosting, Neural Networks)
* Deploy model as an API or dashboard

---

## AI Usage Disclosure

This project used ChatGPT (OpenAI) to assist with code review and writing refinement. All analysis, modeling, and interpretation were conducted by the author.
