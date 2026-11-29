# 🎓 Student Marks Prediction using Simple Linear Regression

A beginner-level Machine Learning project that predicts student marks based on the number of hours they study.

## 📌 About the Project

This project explores the relationship between study hours and student marks using Machine Learning. The main objective is to train a model that can predict marks based on study hours.

## 🤖 Algorithm Used: Simple Linear Regression

Linear Regression is a Supervised Machine Learning algorithm used to predict continuous numerical values.

This project uses **Simple Linear Regression** because it contains only one independent variable and one dependent variable.

- **Independent Variable (X):** Hours
- **Dependent Variable (Y):** Marks

### Mathematical Formula

\[
y = mx + c
\]

Where:
- y = Predicted Marks
- x = Study Hours
- m = Coefficient (Slope)
- c = Intercept

## 📊 Dataset

- Total Records: 51
- Features: 2
- Input Feature: Hours
- Target Feature: Marks
- Dataset Source: Google Sheets

## ⚙️ Project Workflow

1. Imported libraries: Pandas, NumPy, Matplotlib, Seaborn and Scikit-learn.
2. Loaded the dataset from Google Sheets.
3. Explored data using `head()`, `tail()`, `info()` and `describe()`.
4. Selected `Hours` as X and `Marks` as y.
5. Split the dataset into 80% training and 20% testing.
6. Visualized the relationship using Scatter Plot and Regression Plot.
7. Trained the Linear Regression model using `fit()`.
8. Predicted marks using `predict()`.
9. Compared actual and predicted values.
10. Calculated prediction errors.
11. Evaluated the model using R² Score.
12. Extracted the model's coefficient and intercept.

## 📈 Model Results

| Metric | Result |
|---|---:|
| R² Score | 0.98277 |
| R² Percentage | 98.28% |
| Training Data | 80% |
| Testing Data | 20% |

**Model Coefficient:** 7.3069

**Model Intercept:** 25.4367

## 📉 Visualizations

- Study Hours vs Marks (Scatter Plot)
- Regression Line (Best Fit Line)
- Training vs Testing Data
- Actual vs Predicted Marks
- Actual vs Predicted Regression Plot

## 🔧 Technologies & Libraries

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## 🚀 How to Run

**1. Clone the repository**

```bash
https://github.com/talesh06/Marks_Hours/blob/main/MarksHours.ipynb
```

**2. Install dependencies**

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl
```

**3. Run Jupyter Notebook**

```bash
jupyter notebook MarksHours.ipynb
```
**4. DataSet**

```bash
https://docs.google.com/spreadsheets/d/10ElOaIhUfQdUF_STCBI-GpVRqKReduPbmrbFWgS9BLo/edit?usp=sharing
```

## 🎯 Learning Outcomes

- Understanding Simple Linear Regression.
- Data loading and exploration.
- Feature selection and Train-Test Split.
- Data visualization.
- Model training and prediction.
- Model evaluation using R² Score.
- Understanding Coefficient and Intercept.
