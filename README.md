//Electricity Demand Forecasting\\\

 Overview

This project aims to predict electricity demand using machine learning by leveraging historical consumption, weather conditions, and time-based features. The model captures trends and seasonality to provide accurate demand forecasts.

- Methodology
-1. Data Preparation
Created a dataset with 2500+ records
Included:
Time features (date, month, year, weekend)
Weather features (temperature, humidity, wind speed)
Historical demand (lag features)


- 2. Data Preprocessing
Converted date column to datetime format
Handled missing values using mean, median, and backfilling
Removed irrelevant columns (e.g., event)
Eliminated duplicate records


- 3. Feature Engineering
Created lag features:
lag_1 (previous day demand)
lag_7 (same day previous week)
Generated rolling feature:
rolling_7day_avg (weekly trend)
Extracted additional time features:
day_of_week, week


- 4. Exploratory Data Analysis (EDA)
Visualized electricity demand trends over time
Analyzed seasonal patterns using monthly aggregation
Studied relationship between temperature and demand
Used correlation heatmap to identify important features


- 5. Model Building
Selected numerical features for training
Applied:
Linear Regression (baseline model)
Random Forest Regressor (improved performance)
Split dataset into training and testing sets


- 6. Model Evaluation
Evaluated model performance using:
Mean Absolute Error (MAE)
Root Mean Squared Error (RMSE)
Compared models to select the best performer


- 7. Prediction System
Developed a prediction function
Accepts input features (weather, lag values, etc.)
Outputs predicted electricity demand


- Result

The model successfully captures demand patterns and provides accurate predictions based on input features.

- Future Enhancements
Implement advanced time-series models (SARIMA, LSTM)
Deploy as a web application (Streamlit)
Integrate real-time data sources


-Summary

This project demonstrates how machine learning and feature engineering techniques can be applied to time-series data for accurate electricity demand forecasting.
