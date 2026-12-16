# ❤️ Heart Disease Prediction Using Machine Learning

## 📌 Project Overview
This project focuses on predicting the likelihood of heart disease using machine learning techniques. It uses patient health-related information to build a classification model that can identify whether a person has heart disease or not.

The project is based on a Kaggle Heart Disease dataset and explores data preprocessing, exploratory data analysis (EDA), feature scaling, and model building.

## 🎯 Objectives
- Analyze health-related data to identify patterns associated with heart disease.
- Perform data cleaning and preprocessing.
- Explore relationships between different medical features.
- Build a machine learning classification model.
- Evaluate model performance using different metrics.

## 📂 Dataset
The dataset contains medical information about patients, including:

- Age
- Sex
- ChestPainType
- RestingBP
- Cholesterol
- FastingBS
- RestingECG
- MaxHR
- ExerciseAngina
- Oldpeak
- ST_Slope
- HeartDisease (Target Variable)

## 🛠️ Technologies & Libraries Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## ⚙️ Project Workflow

### 1. Data Loading
Loaded the Heart Disease dataset using Pandas.

### 2. Data Cleaning
- Checked missing values.
- Identified invalid or zero cholesterol values.
- Handled missing or invalid data.
- Checked duplicate records.

### 3. Exploratory Data Analysis (EDA)
- Analyzed numerical and categorical features.
- Visualized feature distributions.
- Explored relationships between features and the target variable.

### 4. Data Preprocessing
- Encoded categorical variables into numerical values.
- Separated independent and dependent variables.
- Split the dataset into training and testing sets.
- Applied StandardScaler to numerical features.

### 5. Model Building
Implemented **Logistic Regression**, a supervised machine learning algorithm used for binary classification.

### 6. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Confusion Matrix
- Classification Report
- Precision
- Recall
- F1-Score

## 🤖 Machine Learning Model
**Algorithm:** Logistic Regression

**Target Variable:** `HeartDisease`

- `0` – No Heart Disease
- `1` – Heart Disease

## 📊 Results
Model performance is evaluated using classification metrics to understand how effectively the model predicts heart disease.

*Note: Add your actual model accuracy and evaluation results here after running the notebook.*

## 🚀 How to Run This Project

1. Clone this repository:

```bash
git clone https://github.com/Samrazzyaadhikari/Heart-stroke-prediction.git
```

2. Navigate to the project folder:

```bash
cd Heart-Disease-Prediction
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

4. Launch Jupyter Notebook:

```bash
jupyter notebook
```

5. Open the `.ipynb` file and run the cells.

## 📌 Future Improvements
- Experiment with Random Forest and Decision Tree classifiers.
- Perform feature selection.
- Apply hyperparameter tuning.
- Compare different classification algorithms.
- Improve model performance through cross-validation.

## ⚠️ Disclaimer
This project is developed for educational and machine learning practice purposes only. It is not intended for actual medical diagnosis or clinical decision-making.

## 👩‍💻 Author
**Samrazzya Adhikari**

GitHub: [Samrazzyaadhikari](https://github.com/Samrazzyaadhikari)
