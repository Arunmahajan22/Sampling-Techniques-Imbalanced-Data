# 📊 Sampling Techniques on Imbalanced Credit Card Dataset

## 📌 Overview
In real-world machine learning problems, datasets are often highly imbalanced, which can lead to biased model predictions.  
This project focuses on handling an imbalanced **credit card transaction dataset** using various sampling techniques and evaluating their impact on the accuracy of different machine learning models.

This work is completed as part of an academic assignment to understand and analyze the role of sampling strategies in improving model performance.

---

## 🎯 Objective
The main objectives of this project are:
- To analyze a highly imbalanced credit card dataset
- To convert the dataset into a balanced form
- To create multiple samples from the balanced dataset
- To apply different sampling techniques
- To evaluate how these techniques affect the accuracy of multiple machine learning models

---

## 📂 Dataset
The dataset used in this project is obtained from the following GitHub repository:

🔗 **Dataset Link:**  
https://github.com/AnjulaMehto/Sampling_Assignment/blob/main/Creditcard_data.csv

The dataset contains credit card transaction records with a target variable indicating fraudulent and non-fraudulent transactions.

---

## 🛠️ Technologies Used
- Python  
- Google Colab / Jupyter Notebook  
- Pandas  
- NumPy  
- Scikit-learn  
- Imbalanced-learn  

---

## 🔁 Sampling Techniques Applied
Five different sampling techniques were used in this study:

1. **Random Oversampling**
2. **Random Undersampling**
3. **SMOTE (Synthetic Minority Oversampling Technique)**
4. **NearMiss Undersampling**
5. **SMOTE + Tomek Links**

---

## 🤖 Machine Learning Models Used
The following five machine learning models were trained and evaluated:

- Logistic Regression (M1)
- Decision Tree Classifier (M2)
- Random Forest Classifier (M3)
- K-Nearest Neighbors (M4)
- Support Vector Machine (M5)

---

## 🧪 Experimental Procedure
1. Load and inspect the dataset  
2. Analyze class imbalance  
3. Balance the dataset using SMOTE  
4. Create five different samples from the balanced data  
5. Apply each sampling technique to each sample  
6. Train all five ML models on the resampled data  
7. Evaluate model performance using accuracy  
8. Compare results in a tabular format  

---

## 📈 Results
A comparative accuracy table is generated showing the performance of each machine learning model under different sampling techniques.

This allows clear identification of:
- The best sampling technique for each model
- The most effective model for imbalanced data handling

---

## 🧾 Conclusion
The results demonstrate that sampling techniques significantly influence model performance on imbalanced datasets.  
SMOTE-based approaches generally provide better balance and improved accuracy.  
Ensemble models such as Random Forest showed strong and consistent performance across multiple sampling strategies.

---
