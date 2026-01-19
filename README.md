# House Price Prediction using XGBoost

This project implements a Machine Learning regression model to predict housing prices. Originally designed around the Boston Housing dataset, it has been updated to use the **California Housing Dataset** to ensure data ethics and modern standards.



## 📋 Project Overview
The goal of this project is to predict the median house value for California districts based on 8 diagnostic features. By using **Extreme Gradient Boosting (XGBoost)**, the model achieves high accuracy by combining multiple decision trees to minimize prediction error.

- **Dataset:** California Housing (Fetch via Scikit-Learn)
- **Target:** Median House Value ($100,000s)
- **Algorithm:** XGBoost Regressor

## 📊 Dataset Features
The model analyzes the following features to determine price:
1. **MedInc:** Median income in block group.
2. **HouseAge:** Median house age in block group.
3. **AveRooms:** Average number of rooms per household.
4. **AveBedrms:** Average number of bedrooms per household.
5. **Population:** Block group population.
6. **AveOccup:** Average number of household members.
7. **Latitude & Longitude:** Geographical location.



## 🛠️ Technologies Used
- **Python**
- **XGBoost** (Advanced Gradient Boosting)
- **Scikit-Learn** (Model evaluation & preprocessing)
- **Pandas & NumPy** (Data manipulation)
- **Matplotlib & Seaborn** (Data visualization)

## 📁 Repository Structure
```text
├── House Price Prediction using Machine Learning with Python.ipynb  # Main Notebook
├── requirements.txt                                                # Library dependencies
├── .gitignore                                                      # Hidden files filter
└── README.md                                                       # Project Documentation

📈 Performance Results
The model's performance is evaluated using R-Squared ($R^2$) Error and Mean Absolute Error (MAE)
   .Training $R^2$ Score: ~0.94 (High fit)
   .Test $R^2$ Score: ~0.83 (Strong generalization)
   .MAE: ~0.31 (Average deviation from actual price)

