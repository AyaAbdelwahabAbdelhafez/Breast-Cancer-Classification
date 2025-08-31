# 🩺 Breast Cancer Classification  

## 📌 Overview  
This project focuses on classifying breast cancer tumors as **Malignant (cancerous)** or **Benign (non-cancerous)** using Machine Learning / Deep Learning models.  
The dataset used is the **Breast Cancer Wisconsin dataset** available in `sklearn.datasets`.  

---

## ⚙️ Project Workflow  
1. **Data Preprocessing**  
   - Loading dataset  
   - Handling missing values (if any)  
   - Standardizing features using `StandardScaler`  

2. **Model Building**  
   - Neural Network using TensorFlow / Keras  
   - Layers: Dense layers with ReLU & Sigmoid activations  

3. **Training**  
   - Optimizer: Adam  
   - Loss Function: Binary Crossentropy  
   - Metrics: Accuracy  

4. **Evaluation**  
   - Confusion Matrix  
   - Accuracy, Precision, Recall, F1-score  

---

## 📊 Results  

### Confusion Matrix
- **True Negative (TN):** 41  
- **False Positive (FP):** 1  
- **False Negative (FN):** 4  
- **True Positive (TP):** 68  

### Metrics
- **Accuracy:** ~95.6%  
- **Precision:** ~98.5%  
- **Recall (Sensitivity):** ~94.4%  
- **F1-score:** ~96.4%  

---

## 🚀 How to Run  

```bash
# Clone the repository
git clone https://github.com/AyaAbdelwahabAbdelhafez
/breast-cancer-classification.git
cd breast-cancer-classification

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Breast_Cancer_Classification.ipynb
