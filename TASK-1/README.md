# 🎬 Movie Genre Classification

A Machine Learning project that predicts the **genre of a movie** based on its **plot summary or description**. The model uses **TF-IDF Vectorization** to convert text into numerical features and **Multinomial Naive Bayes** for classification.

Movie genres can be automatically predicted by analyzing the textual description of a movie. This project trains a machine learning model on thousands of movie plot summaries and their corresponding genres. Once trained, the model allows users to enter their own movie description and predicts the most likely genre.

---

## ✨ Features

* 🎬 Predicts the genre from a movie description.
* 📝 Accepts user input through the console.
* 🔤 Converts text into numerical features using TF-IDF.
* 🤖 Uses the Multinomial Naive Bayes algorithm for classification.
* 📊 Evaluates model performance using Accuracy Score and Classification Report.
* ⚡ Fast and lightweight text classification model.

---

## 🛠️ Technologies Used

* Python
* Pandas
* Scikit-learn

---

## ⚙️ Project Workflow

1. Load the movie dataset.
2. Extract movie descriptions and genres.
3. Convert text into TF-IDF vectors.
4. Split the dataset into training and testing sets.
5. Train the Multinomial Naive Bayes classifier.
6. Evaluate the model.
7. Ask the user to enter a movie description.
8. Predict and display the movie genre.

---

## 🚀 How to Run

### 1. Install the required libraries

```bash
pip install pandas numpy scikit-learn
```

### 2. Place the dataset files in the project folder

* train_data.txt
* test_data.txt

### 3. Run the program

```bash
python movie_genre_classification.py
```

### 4. Enter a movie description

Example:

```text
Enter movie description:
A young detective investigates a mysterious murder in a small town.
```

### 5. View the prediction

Output:

```text
Predicted Genre: Thriller
```

---

## 📊 Machine Learning Model

* **Feature Extraction:** TF-IDF Vectorizer
* **Classifier:** Multinomial Naive Bayes

---

## 📈 Evaluation Metrics

* Accuracy Score
* Precision
* Recall
* F1-Score
* Classification Report

---

## 📁 Project Structure

```text
Movie-Genre-Classification/
│
├── Genre Classification Dataset/
|   |--- test_data_solution.txt
|   |--- description.txt
|   |--- test_data.txt
|   |--- train_data.txt
|
├── movie_genre_classification.ipynb
├── README.md

```

---

## 🔮 Future Improvements

* Improve accuracy using Logistic Regression or Linear SVM.
* Build a web application using Flask or Streamlit.
* Use BERT for advanced text classification.

---

## 👨‍💻 Author

**Sudipta Chakraborty**

B.Tech in Computer Science & Engineering (AI & ML)

Python | Machine Learning |
