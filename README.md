⚡ PowerPulse: Household Energy Usage Forecast

📌 Project Overview
In today’s world, energy management is crucial for both households and energy providers.
This project builds a machine learning model that predicts household energy consumption based on historical data.
The goal is to improve resource optimization, cost reduction, and planning efficiency.

🛠 Skills Learned
Data Preprocessing
Feature Engineering
Regression Modeling (Linear Regression, Random Forest, Gradient Boosting, Neural Networks)
Model Evaluation (RMSE, MAE, R²)
Feature Importance Analysis
Data Visualization (Matplotlib, Seaborn)

📂 Dataset

The dataset contains:
Date & Time information
Energy usage metrics such as Global_active_power, Global_reactive_power, Voltage, Sub_metering_1/2/3, etc.
Data was cleaned, converted into proper datetime formats, and missing values handled.

📊 Models Implemented
Linear Regression
Random Forest Regressor
Gradient Boosting Regressor
Neural Network (MLP Regressor)

Each model was evaluated using:
Root Mean Squared Error (RMSE)
Mean Absolute Error (MAE)
R² Score

🔎 Feature Importance
Random Forest & Gradient Boosting were used to extract feature importance.
Linear Regression coefficients analyzed for interpretability.

📈 Visualizations
Actual vs Predicted plots
Feature importance bar charts
Error distribution graphs

🚀 Results & Insights
Random Forest & Gradient Boosting performed better compared to Linear Regression.
Neural Network achieved good performance but required careful tuning.
Key features influencing energy usage included Global_active_power and sub-metering variables.
