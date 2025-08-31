# 💳 Credit Card Fraud Detection

## 📌 Introduction
This project focuses on detecting fraudulent transactions using **Machine Learning** techniques.  
The dataset is highly imbalanced, as the number of fraudulent transactions is much smaller compared to normal ones.  
The goal is to build a classification model that can accurately identify fraudulent transactions while minimizing false positives.

---

## 📂 Dataset
- **Source**: [Kaggle - Credit Card Fraud Detection](https://www.kaggle.com/mlg-ulb/creditcardfraud)  
- Contains **284,807 transactions** made by European cardholders in September 2013.  
- Features:
  - 30 features (V1–V28 are PCA transformed, `Time`, `Amount`)  
  - Target:
    - `0`: Legitimate transaction  
    - `1`: Fraudulent transaction  

---

## 🛠️ Technologies Used
- Python 3.12  
- TensorFlow / Keras  
- NumPy, Pandas  
- Scikit-learn  
- Matplotlib & Seaborn  

---

## ⚙️ Model Architecture
The model is a **Neural Network** built with Keras:  
- Dense layers with ReLU activation  
- Dropout for regularization  
- Sigmoid activation in the output layer  

### Training:
- Optimizer: Adam  
- Loss: Binary Crossentropy  
- Epochs: 100  
- Validation Split: 10%  

---

## 📊 Results
### Training & Validation
- **Validation Accuracy:** 100%  
- **Validation Loss:** ~0.022  

### Test Set Evaluation
- **Test Accuracy:** 95.6%  
- **Test Loss:** 0.129  

✅ The model generalizes well with strong performance on unseen data.  

---


## 🚀 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/AyaAbdelwahabAbdelhafez/Credit_Card_Fraud_Detection.git
