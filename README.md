🧩 Project Overview

This project focuses on predicting medical insurance charges using a Multiple Linear Regression model with Lasso feature selection for improved accuracy and simplicity.
The dataset contains personal and lifestyle attributes such as age, BMI, smoking habits, gender, and region.

⚙️ Workflow

Data Preprocessing: Handling categorical features using One-Hot Encoding.

Multicollinearity Check: Applied Variance Inflation Factor (VIF) to detect correlated variables.

Feature Selection: Implemented LassoCV to automatically select the most relevant features.

Model Training: Built a Multiple Linear Regression model using the selected features.

Evaluation Metrics:

R² (Train) = 0.74

R² (Test) = 0.80

RMSE and MSE were also computed to measure model error.

📊 Key Insights

Age, BMI, and Smoking Status were the most influential predictors of insurance charges.

Features like Gender and Region_Northwest showed negligible effect (coefficients ≈ 0).

The model generalized well with no signs of overfitting.

🧠 Tech Stack

Python · Pandas · NumPy · Scikit-learn · Statsmodels · Plotly

🏁 Result

The final model achieved an R² of 0.80 on the test set, demonstrating strong predictive capability for real-world insurance cost estimation.
