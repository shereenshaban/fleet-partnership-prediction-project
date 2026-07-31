# 🚚 Fleet Partnership Prediction

A Machine Learning project focused on predicting fleet partnership outcomes using structured tabular data. The project explores multiple ML and Deep Learning approaches, compares their performance, and identifies the most effective model.

---

## 📌 Project Objectives

- Build an end-to-end Machine Learning pipeline.
- Handle real-world tabular data challenges.
- Compare traditional ML models with Deep Learning models.
- Evaluate performance using cross-validation and ROC-AUC.
- Select the best-performing model for prediction.

---

## 🔍 Workflow

### 1. Data Preprocessing
- Data Loading
- Missing Value Handling
- Outlier Treatment 
- Correlation Analysis
- Feature Scaling

### 2. Feature Engineering
- PCA (Principal Component Analysis)
- L1 Regularization Feature Selection

### 3. Model Development

Implemented models:

- Logistic Regression
- PCA + Logistic Regression
- L1-Regularized Logistic Regression
- Random Forest
- XGBoost
- CatBoost
- Deep Neural Network (PyTorch)

### 4. Model Evaluation

Evaluation methods:

- K-Fold Cross Validation
- ROC-AUC Score
- Classification Metrics
- Model Comparison

---

## 🧠 Deep Learning Architecture

Input Layer
     ↓
Dense (512) + ReLU + Dropout
     ↓
Dense (256) + ReLU + Dropout
     ↓
Dense (128) + ReLU + Dropout
     ↓
Dense (64) + ReLU + Dropout
     ↓
Dense (32) + ReLU + Dropout
     ↓
Output Layer (Sigmoid)

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- PyTorch
- XGBoost

---

## 📂 Project Structure

Fleet-Partnership-Prediction
│
├── first_project_ML.ipynb
├── fleet-partnership-prediction
│   ├── train.csv
│   ├── test.csv
│   └── sample_submission.csv
│
└── README.md

---

## 🚀 Installation

pip install pandas numpy matplotlib seaborn scikit-learn torch xgboost

---

## ▶️ Running the Project

jupyter notebook

Open:

first_project_ML.ipynb

and run all cells sequentially.

---

## 📊 Key Learning Outcomes

Through this project I gained practical experience in:

- Data preprocessing techniques
- Feature selection methods
- Dimensionality reduction
- Machine Learning model development
- Deep Learning with PyTorch
- Model evaluation and comparison
- Building reproducible ML pipelines

---
## Results

| Model | CV AUC |
|---------|---------:|
| Logistic Regression | 0.5107 |
| PCA + Logistic Regression | 0.5036 |
| L1 Logistic Regression | 0.5113 |
| Deep Neural Network | 0.7546 |
| XGBoost | 0.8205 |
| Random Forest | 0.8205 |
| CatBoost | 0.8851 |

### Best Model

CatBoost achieved the highest performance with:

- CV AUC: 0.8851
- Standard Deviation: 0.0045

This model was selected as the final solution.

---

## 🔮 Future Improvements

- Hyperparameter Optimization
- Stacking Ensemble Models
- Explainable AI (SHAP)
- Advanced Feature Engineering
- Model Deployment
