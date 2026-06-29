# 📊 Customer Churn Prediction using Gradient Boosting

Customer Churn Prediction is a Machine Learning project that predicts whether a customer is likely to leave (churn) a subscription-based service or continue using it. The model is trained on historical customer data containing demographic and banking-related information.

This project demonstrates a complete machine learning workflow, including data preprocessing, model training, evaluation, and prediction using **Gradient Boosting Classifier**.

---

## ✨ Features

* 📂 Load and preprocess customer data
* 🧹 Remove unnecessary columns
* 🔄 Encode categorical features using One-Hot Encoding
* 🤖 Train a Gradient Boosting Classifier
* 📈 Evaluate model performance using multiple metrics
* 🔍 Predict customer churn from user input
* 🖥️ Interactive command-line interface for customer prediction

---

## 🛠️ Technologies Used

* **Python**
* **Pandas** – Data manipulation and preprocessing
* **Scikit-learn** – Machine Learning model and preprocessing
* **Gradient Boosting Classifier** – Customer churn prediction


---

## ⚙️ Installation

1. Install **Python 3.x** on your system.

2. Install the required libraries:

```bash
pip install pandas scikit-learn
```

3. Download or clone this repository.

4. Place `Churn_Modelling.csv` in the project folder.

5. Run the program:

```bash
python churn_prediction.py
```

---

## 🧑‍💻 Example Input

```
Credit Score: 650
Geography: France
Gender: Male
Age: 35
Tenure: 5
Balance: 60000
Number of Products: 2
Has Credit Card? (1=Yes, 0=No): 1
Is Active Member? (1=Yes, 0=No): 1
Estimated Salary: 50000
```

---

## 📈 Example Output

```
Accuracy: 0.86

Prediction Result
✅ Customer will Stay.
```

or

```
Prediction Result
❌ Customer will Churn.
```

---

## 📊 Model Workflow

1. Load the customer dataset.
2. Remove unnecessary columns.
3. Encode categorical variables.
4. Split the dataset into training and testing sets.
5. Train the Gradient Boosting Classifier.
6. Evaluate model performance.
7. Predict customer churn based on user input.

---

## 📋 Evaluation Metrics

* Accuracy Score
* Confusion Matrix
* Classification Report

---

## 🚀 Future Improvements

* Hyperparameter tuning for improved accuracy
* Compare multiple machine learning algorithms
* Deploy as a Flask or Streamlit web application
* Add graphical data visualizations
* Save and load trained models using Joblib
* Develop a user-friendly GUI for predictions

---

## 👨‍💻 Author

**Sudipta Chakraborty**
B.Tech CSE (AI & ML)
Machine Learning Project
