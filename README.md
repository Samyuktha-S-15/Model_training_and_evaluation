# 📈 Interactive High-Dimensional Regression Pipeline

An end-to-end machine learning regression pipeline built in Python. This project is specifically designed to handle large datasets by automatically isolating high-impact, influential features and utilizing a smart interactive interface that allows users to test custom scenarios instantly.

---

##  Key Features

* **Automated Feature Selection:** Ruthlessly filters out noisy data columns from large datasets by calculating a Pearson correlation matrix and retaining only features with strong linear influence ($|r| > 0.3$).
* **Smart User Interface:** Solves the problem of tedious manual data entry for large datasets. It prompts the user *only* for the top 3 most critical features, while automatically filling the remaining variables with historical dataset averages.
* **Feature Scaling Protection:** Built-in `StandardScaler` pipeline that ensures live custom user inputs are accurately transformed to match the mathematical expectations of the trained model.
* **Instant Evaluation Matrix:** Calculates Mean Absolute Error (MAE), Root Mean Squared Error (RMSE), and the $R^2$ Score to verify the model's predictive accuracy before deployment.

---

##  Installation & Setup

If you want to run this project locally on your machine, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Samyuktha-S-15/Model_training_and_evaluation.git](https://github.com/Samyuktha-S-15/Model_training_and_evaluation.git)
   cd Model_training_and_evaluation