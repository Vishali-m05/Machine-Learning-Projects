# 💓 Heart Failure Prediction  
*A Machine Learning Project*

---

## 🎯 Aim

This project aims to **predict the risk of heart failure** using clinical records and machine learning algorithms. It involves **data preprocessing, exploratory data analysis (EDA), model training, and evaluation**.

---

## 📝 Dataset Description

The dataset (`heart.csv`) contains important clinical features such as:

- Age  
- Sex  
- Blood Pressure  
- Cholesterol  
- Diabetes status  
- Ejection Fraction  
- Other medical indicators  

These features are used to determine the likelihood of heart failure.

---

## 📌 Objective

To build a machine learning model that accurately predicts whether a patient is at risk of heart failure based on clinical data.

---

## ⚙️ Technologies Used

- **Programming Language**: Python  

- **Libraries**:
  - `pandas`, `numpy` – Data manipulation  
  - `matplotlib`, `seaborn` – Data visualization  
  - `scikit-learn` – Machine learning models & preprocessing  
  - `imblearn` (SMOTE) – Handling class imbalance  
  - `pickle` – Model saving  
  - `warnings` – Suppressing warnings  

---

## 🧠 Machine Learning Models

The following models were implemented and compared:

- Logistic Regression  
- Random Forest Classifier  

---

## 🔍 Project Workflow

### 1. 🧹 Data Preprocessing
- Handling missing values  
- Feature scaling using `StandardScaler`  
- Handling class imbalance using SMOTE  

### 2. 📊 Exploratory Data Analysis (EDA)
- Data distribution analysis  
- Correlation analysis  
- Visualization using graphs  

### 3. 🔀 Train-Test Split
- Splitting dataset using `train_test_split`  

### 4. 🤖 Model Training & Evaluation
- Training models on dataset  
- Evaluating using performance metrics  

### 5. 💾 Model Persistence
- Saving the best model using `pickle`  

---

## 📈 Evaluation Metrics

- Accuracy  
- Precision  
- Recall  
- F1-Score  
- Confusion Matrix (visualized using `seaborn`)  

---

## 🚀 How to Run

### 1. Clone the Repository

```bash
git clone https://github.com/Vishali-m05/Heart_Failure_Prediction.git
cd Heart_Failure_Prediction

