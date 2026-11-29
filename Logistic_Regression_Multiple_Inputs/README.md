# Logistic Regression with Multiple Inputs

## 📌 Project Overview
This project implements a Machine Learning classification model using **Logistic Regression** to predict whether a student will get placed based on their CGPA and score.

The model takes two input features:
- CGPA
- Score

It predicts the placement status of a student (`Placed` or `Not Placed`).

## 🎯 Objective
To understand and implement Logistic Regression with multiple independent variables and visualize the model's decision boundary.

## 🛠️ Technologies Used
- Python
- Pandas
- Seaborn
- Matplotlib
- Scikit-learn
- Mlxtend

## 📂 Dataset
The dataset contains student information used to train the classification model.

| Feature | Description |
|---|---|
| CGPA | Student's CGPA |
| Score | Student's score |
| Placed | Placement status (Target variable) |

## ⚙️ Project Workflow

1. Import the required libraries.
2. Load the dataset using Pandas.
3. Perform data exploration.
4. Visualize CGPA and score using a scatter plot.
5. Separate independent variables (`X`) and dependent variable (`y`).
6. Split the dataset into training and testing sets.
7. Train the Logistic Regression model.
8. Evaluate model performance.
9. Predict placement status for new inputs.
10. Visualize the decision boundary.

## 🤖 Model
**Algorithm:** Logistic Regression

Logistic Regression is a supervised Machine Learning algorithm used for classification problems. It estimates the probability of an observation belonging to a particular class.

The model uses two features:

- CGPA
- Score

### Prediction Example

```python
lr.predict([[8.14, 6.52]])
```

The model predicts the placement status for a student with a CGPA of 8.14 and score of 6.52.

## 📊 Visualization

The project uses:

- Scatter plot to visualize the relationship between CGPA, score, and placement status.
- Decision boundary visualization using `plot_decision_regions()` from Mlxtend.

## 📈 Model Evaluation

The model is evaluated using the test dataset through the `.score()` method, which calculates the accuracy of the model on the test data.

```python
lr.score(x_test, y_test)
```

## 📁 Project Structure

```text
Logistic-Regression-Multiple-Inputs/
│
├── logisticRegression_multiple_inputes.ipynb
├── cgpa_score_placed.csv
└── README.md
```

## 📚 Learning Outcomes

- Understanding Logistic Regression classification.
- Working with multiple independent variables.
- Training and testing a Machine Learning model.
- Making predictions using a trained classifier.
- Visualizing classification decision boundaries.
- Using Scikit-learn for Machine Learning implementation.

---

**Author:** Aman Virkhare  
**Domain:** Machine Learning | Classification
