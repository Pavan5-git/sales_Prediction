# 📊 Sales Prediction using Linear Regression

## 🔹 Overview

This project uses **Linear Regression** to predict product sales based on advertising budgets in different media channels:

* TV 📺
* Radio 📻
* Newspaper 📰

The goal is to understand how advertising impacts sales and build a model to make accurate predictions.

---

## 🔹 Dataset

The dataset contains the following features:

* **TV**: Advertising budget spent on TV
* **Radio**: Advertising budget spent on Radio
* **Newspaper**: Advertising budget spent on Newspaper
* **Sales**: Sales of the product

---

## 🔹 Technologies Used

* Python 🐍
* NumPy
* Pandas
* Scikit-learn
* Matplotlib (optional for visualization)

---

## 🔹 Model Used

* **Linear Regression**

---

## 🔹 Steps Performed

1. Data Loading and Cleaning
2. Splitting data into training and testing sets
3. Training the Linear Regression model
4. Making predictions
5. Evaluating the model using:

   * Mean Squared Error (MSE)
   * R² Score

---

## 🔹 Model Performance

* **MSE:** 3.79
* **R² Score:** 0.86

### 📌 Interpretation

* The model explains **86% of the variance** in sales.
* The prediction error is low (~2 units), indicating good performance.

---

## 🔹 Feature Importance (Coefficients)

| Feature   | Coefficient | Impact on Sales   |
| --------- | ----------- | ----------------- |
| TV        | 0.044       | Moderate increase |
| Radio     | 0.199       | Strong increase   |
| Newspaper | 0.0069      | Very low impact   |

### 📌 Insights

* 📻 **Radio advertising has the highest impact on sales**
* 📺 TV has a moderate effect
* 📰 Newspaper has minimal effect

---

## 🔹 How to Run the Project

```bash
# Install dependencies
pip install pandas numpy scikit-learn

# Run the script
python main.py
```

---

## 🔹 Example Code

```python
from sklearn.linear_model import LinearRegression
from sklearn.model_selection import train_test_split
from sklearn.metrics import mean_squared_error, r2_score

X = sales_data.drop('Sales', axis=1)
y = sales_data['Sales']

X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.3, random_state=42
)

model = LinearRegression()
model.fit(X_train, y_train)

y_pred = model.predict(X_test)

print("MSE:", mean_squared_error(y_test, y_pred))
print("R2 Score:", r2_score(y_test, y_pred))
```

---

## 🔹 Future Improvements 🚀

* Apply Ridge and Lasso Regression
* Feature engineering
* Hyperparameter tuning
* Visualization dashboards

---

## 🔹 Conclusion

This project demonstrates how Linear Regression can be used to model the relationship between advertising spend and sales. The results show that **Radio advertising is the most effective channel**, while Newspaper has minimal influence.

---

## 🔹 Author

**Pavan Cherukupalli**
