# House Price Prediction using Machine Learning

## Project Overview
This project aims to predict house prices in Bengaluru using machine learning techniques.
The model learns patterns from historical housing data and estimates prices based on features such as area, location, number of rooms, and amenities.

## Dataset
- **Source:** Bengaluru House Price Dataset  
- **Rows:** ~13,000  
- **Target Variable:** `price` (in lakhs)

## Data Preprocessing
- Handled missing values by removing low-quality features and rows with minimal missing data  
- Converted categorical features using one-hot encoding  
- Performed feature engineering:
  - Extracted `bhk` from `size`
  - Converted `total_sqft` into numeric values
  - Created `price_per_sqft` for better normalization
- Removed outliers using statistical bounds

## Models Used
- **Linear Regression** (baseline model)
- **Random Forest Regressor**
  - Regularised using `max_depth` and `min_samples_leaf`
  - Improved generalisation and reduced overfitting

## Model Performance

| Model | RMSE | R² Score |
|------|------|----------|
| Linear Regression | ~73 | ~0.66 |
| Random Forest (Regularised) | ~18.7 | ~0.97 |

## Cross-Validation
- Performed 5-fold cross-validation
- Consistently high R² scores confirmed model stability and robustness

## Features
- End-to-end machine learning pipeline
- Real-world prediction function for new house inputs
- Clean and interpretable workflow

## Tools & Technologies
- Python  
- Pandas, NumPy  
- Scikit-learn  
- Matplotlib  
- Jupyter Notebook  

## Future Improvements
- Hyperparameter tuning using GridSearchCV  
- Location-wise outlier handling  
- Deploy as a web app using Flask or FastAPI  

## How to Run
1. Clone the repository  
2. Install dependencies  
3. Run the Jupyter notebook  
