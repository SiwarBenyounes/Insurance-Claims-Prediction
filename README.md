# 🚗 Insurance Claims Prediction

## 📌 Project Overview
This project focuses on the analysis and prediction of insurance claims using machine learning techniques.

The objective is to analyze customer, vehicle, and policy characteristics, identify the variables associated with claim occurrence, and build classification models that estimate the likelihood of a claim.

The project follows a complete data science workflow, from data exploration and statistical analysis to model training and evaluation.

---

## 🎯 Objectives
The main objectives of this project are:

- Explore and understand the insurance dataset.
- Clean and prepare the data for modeling.
- Perform exploratory data analysis (EDA).
- Analyze relationships between variables and claim occurrence.
- Apply statistical methods to identify informative features.
- Build and compare several classification models.
- Evaluate model performance using appropriate classification metrics.
- Analyze the importance of the different variables.

---

## 📊 Dataset
The dataset contains 58,592 observations and 41 variables describing insurance policies, customers, vehicles, and safety features.

The target variable is:

- `claim_status` — indicates whether an insurance claim occurred.
  - `0`: No claim
  - `1`: Claim

The dataset includes both numerical and categorical variables such as:

- `subscription_length`
- `vehicle_age`
- `customer_age`
- `region_code`
- `region_density`
- `segment`
- `model`
- `fuel_type`
- `max_torque`
- `max_power`
- `engine_type`
- `airbags`
- `displacement`
- `cylinder`
- `transmission_type`
- `ncap_rating`
- vehicle safety and equipment features

There are no missing values in the dataset.

### Class Distribution
The target variable is highly imbalanced:

- 93.6% → No claim (`0`)
- 6.4% → Claim (`1`)

This class imbalance is taken into account during model training and evaluation.

---

## 🔎 Exploratory Data Analysis
The exploratory analysis includes:

- dataset structure and data types
- descriptive statistics
- missing-value analysis
- target-variable distribution
- numerical-variable distributions
- statistical analysis of variables
- feature importance analysis

The numerical variables include customer, vehicle, geographic, and safety-related characteristics.

---

## 📐 Statistical Analysis
ANOVA is used to investigate the relationship between numerical variables and the target variable.

Among the analyzed variables, `subscription_length` shows the highest F-score:

- `subscription_length`: F-score = 365.51, p-value = 3.15e-81
- `vehicle_age`: F-score = 46.54, p-value = 9.07e-12
- `customer_age`: F-score = 28.98, p-value = 9.34e-08

These results indicate that these variables exhibit statistically significant differences between claim-status groups.

---

## ⚙️ Data Preparation
The preprocessing stage includes:

- selection of relevant variables
- encoding of categorical variables
- feature preparation for machine learning models
- train/test splitting
- handling of class imbalance

The dataset is split into training and testing sets using a 70/30 split with stratification.

---

## 🤖 Machine Learning Models
Several classification approaches are explored in this project.

### 1. Random Forest
A Random Forest classifier is trained using:

- 200 trees
- balanced class weights
- controlled tree depth

The `class_weight="balanced"` option is used to account for the strong class imbalance.

### 2. XGBoost
An XGBoost classifier is also implemented with:

- 200 boosting rounds
- maximum depth of 6
- learning rate of 0.1
- `scale_pos_weight` to handle class imbalance

Feature importance is analyzed using the gain-based importance.

### 3. Logistic Regression
Logistic Regression is used as a statistical and machine learning classification method to estimate the probability of an insurance claim.

---

## 📈 Model Evaluation
The models are evaluated using several metrics:

- Accuracy
- Precision
- Recall
- F1-score
- ROC-AUC
- confusion matrix
- ROC curve
- cross-validation

Because the dataset is highly imbalanced, particular attention is paid to model performance on class 1 (insurance claims), rather than relying only on overall accuracy.

The notebook reports different performance characteristics across the models, including differences in recall, precision, and ROC-AUC.

---

## 🔍 Feature Importance
Feature importance is analyzed with different approaches depending on the model.

For XGBoost, the notebook computes feature importance based on the gain and extracts the top 15 variables.

This analysis helps identify which customer and vehicle characteristics contribute most significantly to the classification task.

---

## 🛠️ Technologies & Libraries

### Programming Language

- Python

### Data Analysis

- Pandas
- NumPy

### Visualization

- Matplotlib
- Seaborn

### Machine Learning

- Scikit-learn
- XGBoost

### Statistical Analysis

- SciPy

The notebook uses these libraries for data processing, visualization, machine learning, and statistical testing.

---

## 📁 Project Structure

```text
Insurance-Claims-Prediction/
├── notebooks/
│   └── insurance_claims_analysis.ipynb
├── dataset/
│   └── Insurance-claims-data.csv
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🚀 How to Run the Project

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd Insurance-Claims-Prediction
```

### 2. Install the required libraries

```bash
pip install -r requirements.txt
```

### 3. Launch the notebook

```bash
jupyter notebook notebooks/insurance_claims_analysis.ipynb
```

Alternatively, open the notebook directly in JupyterLab or Google Colab.

### 4. Run the cells
Ensure that the dataset file is available in the project directory before running the notebook.

---

## 📌 Key Takeaways
This project demonstrates a complete machine learning workflow for insurance claim classification:

Data → EDA → Statistical Analysis → Feature Engineering → Classification → Evaluation → Feature Importance

The analysis highlights the importance of addressing class imbalance in insurance claim prediction. Different models can produce significantly different precision/recall trade-offs for the minority claim class, making careful metric selection essential.

---

## 👩‍💻 Author
Siwar Ben Younes

Engineering Student in Statistics and Data Analysis  
École Supérieure de la Statistique et de l’Analyse de l’Information (ESSAI)  
University of Carthage — Tunisia

---

## 📜 License
This project is intended for educational and academic purposes.
