# Crop Yield Prediction in Argentina using Machine Learning

## Project Overview

This project predicts crop yield in Argentina using machine learning models trained on structural agricultural data such as sown area, harvested area, production, crop type, province, and year.

The objective is to evaluate how accurately crop yield can be predicted **without using weather or environmental variables**, and to compare the performance of different regression models.

---

## Objectives

- Develop and compare multiple regression models to predict crop yield (kg/ha)
- Evaluate the impact of structural variables on model performance
- Apply cross-validation to ensure model generalization
- Optimize model performance through hyperparameter tuning

---

## Dataset

- **Source:** Argentina National Public Data Portal  
- **Dataset:** Agricultural Estimates  

**Features include:**
- Sown area (hectares)
- Harvested area (hectares)
- Production (tonnes)
- Yield (kg/ha)
- Crop type, province, and year

The dataset contains multiple crops across **23 provinces** and over **50 agricultural cycles**.

---

## Methodology

### Data Preparation
- Removed irrelevant and redundant columns
- Translated and standardized feature names
- Handled missing values and incorrect data types
- Filtered dataset to selected provinces and crops
- Removed zero and duplicate values

### Feature Engineering
- Extracted year from crop cycles
- Applied one-hot encoding to categorical variables

### Modeling
The following regression models were implemented:
- Linear Regression
- Decision Tree
- Random Forest
- Support Vector Regression (SVR)

### Preprocessing
- Applied **RobustScaler** to handle outliers
- Used **k-fold cross-validation** for reliable evaluation

### Hyperparameter Tuning
- Performed **GridSearchCV** to optimize model performance

---

## Evaluation Metrics

- R² (coefficient of determination)
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

---

## Key Results

- Best model: **Random Forest**
- R²: **0.91**
- MAE: **434.86**
- RMSE: **633.73**

Random Forest outperformed all other models, showing strong predictive performance and good generalization capability.

---

## Key Takeaways

- Ensemble models like **Random Forest** perform strongly on structured agricultural data
- Structural variables alone can provide significant predictive power
- Cross-validation is essential to ensure model robustness
- Model performance could be further improved by incorporating weather and environmental data

---

## Limitations

- The model does not include meteorological or environmental variables
- Results reflect patterns within the dataset rather than full real-world complexity

---

## Tools & Technologies

- Python
- Pandas, NumPy
- Scikit-learn
- Matplotlib

---

## How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/estefania-rodriguez-ml/crop-yield-prediction-argentina.git