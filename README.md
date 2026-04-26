# 🌸 Iris Flower Classification

## 📌 Project Overview

This project uses Machine Learning to classify iris flowers into three species:

* Setosa
* Versicolor
* Virginica

The model is trained using Logistic Regression and achieves high accuracy.

---

## 📊 Dataset

* File: Iris.csv
* Features:

  * Sepal Length
  * Sepal Width
  * Petal Length
  * Petal Width
* Target:

  * Species

---

## ⚙️ Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

---

## 🚀 Project Workflow

1. Data Loading
2. Data Cleaning
3. Label Encoding
4. Feature Scaling
5. Model Training (Logistic Regression)
6. Hyperparameter Tuning (GridSearchCV)
7. Model Evaluation

---

## 📈 Results

* Accuracy: ~95% to 100%
* Includes:

  * Classification Report
  * Confusion Matrix
  * Feature Importance Analysis

---

## 🔍 Sample Prediction

The model can predict species for new flower measurements.

Example:
Input → [5.1, 3.5, 1.4, 0.2]
Output → Setosa

---

## ▶️ How to Run

1. Install dependencies:

```
pip install pandas numpy matplotlib seaborn scikit-learn
```

2. Open the project folder in VS Code or terminal

3. Run the Jupyter Notebook:

```
jupyter notebook iris.ipynb
```

4. Execute all cells in the notebook

---

## 📁 Project Structure

```
CodeAlpha_IrisFlowerClassification/
│
├── Iris.csv
├── iris.ipynb
├── README.md
└── requirements.txt
```

---

## 🎯 Conclusion

This project demonstrates a simple and efficient classification model with high accuracy using machine learning techniques. It highlights the use of preprocessing, model tuning, and evaluation for building a reliable predictive system.