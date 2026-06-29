# 📩 Spam SMS Detection using Machine Learning

## 📌 Project Overview

Spam SMS Detection is a Machine Learning project that classifies SMS messages as **Spam** or **Legitimate (Ham)**. The model is trained using the SMS Spam Collection dataset and utilizes **TF-IDF (Term Frequency–Inverse Document Frequency)** for text vectorization along with a **Logistic Regression** classifier for prediction.

This project demonstrates the application of Natural Language Processing (NLP) techniques to automatically filter unwanted SMS messages.

---

## ✨ Features

* Detects whether an SMS is **Spam** or **Ham**
* Uses **TF-IDF** for converting text into numerical features
* Implements **Logistic Regression** for classification
* Displays model accuracy and performance metrics
* Allows users to test their own SMS messages through console input

---

## 🛠️ Technologies Used

* Python
* Pandas
* Scikit-learn
* TF-IDF Vectorizer
* Logistic Regression

---

## 📂 Dataset

The project uses the **SMS Spam Collection Dataset**.

Dataset Columns:

* **v1** – Message Label (`spam` or `ham`)
* **v2** – SMS Message

---

## ⚙️ Project Workflow

1. Load the dataset
2. Select required columns
3. Rename dataset columns
4. Convert labels into numerical values
5. Split the dataset into training and testing sets
6. Convert text messages into TF-IDF vectors
7. Train the Logistic Regression model
8. Evaluate model performance
9. Predict whether new SMS messages are Spam or Ham

---

## 📊 Evaluation Metrics

The model is evaluated using:

* Accuracy Score
* Classification Report
* Confusion Matrix

---

## 🚀 How to Run

1. Clone the repository.
2. Install the required libraries:

```bash
pip install pandas scikit-learn
```

3. Place the `spam.csv` dataset in the project folder.

4. Run the Python script:

```bash
python spam_sms_detection.py
```

5. Enter an SMS message when prompted to check whether it is Spam or Ham.

---

## 💡 Example

**Input**

```
Congratulations! You have won a free iPhone. Click here to claim your prize.
```

**Output**

```
Spam Message
```

**Input**

```
Hey, are we meeting tomorrow at college?
```

**Output**

```
Legitimate (Ham) Message
```

---

## 📈 Machine Learning Algorithm

* TF-IDF Vectorizer
* Logistic Regression

---

## 🎯 Learning Outcomes

* Text preprocessing
* Natural Language Processing (NLP)
* TF-IDF Vectorization
* Logistic Regression Classification
* Model Evaluation
* SMS Spam Prediction

---

## 👨‍💻 Author

**Sudipta Chakraborty**

Python | Machine Learning
