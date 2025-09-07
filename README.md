# 🫀 Heart Disease Prediction

## 📌 Project Overview
This project predicts whether a patient has **heart disease** using machine learning classification models.  
The dataset used is the **UCI Heart Disease Dataset** (commonly known from Kaggle).  
The target variable is binary:  
- **0 → No Heart Disease**  
- **1 → Heart Disease**  

---

## 🛠️ Steps Performed
1. **Data Cleaning**
   - Handled missing values (dropped `ca`, `thal`, imputed others).
   - Converted target column (`num`) into binary (`target`).

2. **Feature Engineering**
   - Numerical features scaled using `StandardScaler`.  
   - Categorical features (`cp`, `slope`, `restecg`, `dataset`) encoded using `OneHotEncoder`.  
   - Binary features (`sex`, `fbs`, `exang`) kept as-is.

3. **Model Training**
   - Trained and evaluated the following models:
     - Logistic Regression  
     - Decision Tree Classifier  
     - Random Forest Classifier  
     - Gradient Boosting Classifier  
     - Support Vector Machine (SVM)  

4. **Evaluation Metrics**
   - Accuracy Score  
   - Confusion Matrix  
   - Classification Report (Precision, Recall, F1-score)  

---

## 📊 Results

| Model                | Accuracy |
|-----------------------|----------|
| Logistic Regression   | **0.837** |
| Random Forest         | **0.837** |
| SVM                   | **0.837** |
| Gradient Boosting     | 0.832    |
| Decision Tree         | 0.772    |

📌 Best Models → **Logistic Regression, Random Forest, SVM**  

---

## 🔎 Inference
- Models achieved accuracy in the range **77%–84%**.  
- Logistic Regression, Random Forest, and SVM performed the best.  
- The dataset is relatively small (920 rows), so further tuning and cross-validation could improve results.  

## 📂 Dataset
- UCI ML Repository: [Heart Disease Dataset](https://archive.ics.uci.edu/dataset/45/heart+disease)  
- Kaggle Version: [Heart Disease UCI](https://www.kaggle.com/datasets/ronitf/heart-disease-uci)
