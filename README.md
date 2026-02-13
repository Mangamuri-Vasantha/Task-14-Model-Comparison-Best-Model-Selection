# Task-14-Model-Comparison-Best-Model-Selection
# AI & ML Internship - Task 14  
## Model Comparison & Best Model Selection (Breast Cancer Dataset)

### 📌 Task Objective
The goal of this task is to compare multiple machine learning classification models on the same dataset and select the best-performing model based on evaluation metrics.

---

### 📂 Dataset Used
- **Breast Cancer Dataset (breast-cancer.csv)**  
- Target column is automatically detected (example: `diagnosis`)  
- If target is categorical (M/B), it is encoded into numeric form.

---

### 🛠 Tools & Libraries Used
- Python  
- Pandas  
- NumPy  
- Matplotlib  
- Scikit-learn  
- Joblib  

---

### ✅ Models Compared
The following ML models were trained and tested using the **same train-test split**:

1. Logistic Regression  
2. Decision Tree Classifier  
3. Random Forest Classifier  
4. Support Vector Machine (SVM)

---

### ⚙️ Workflow Steps
1. Load dataset  
2. Perform basic preprocessing (drop nulls, remove unnamed columns)  
3. Split dataset into train/test sets (80/20 split)  
4. Train multiple models  
5. Predict results on test data  
6. Evaluate using:
   - Accuracy
   - Precision
   - Recall
   - F1 Score
7. Create a model comparison table  
8. Plot a bar chart comparing model performances  
9. Detect overfitting using Train vs Test accuracy gap  
10. Select best model and save it using Joblib  

---

### 📊 Evaluation Metrics Used
- **Accuracy**
- **Precision**
- **Recall**
- **F1 Score**
- **Train Accuracy**
- **Overfitting Gap (Train Accuracy - Test Accuracy)**

---

### 🏆 Best Model Selection
The best model is selected based on the **highest F1 Score** (and also checked for generalization using train-test gap).

---
