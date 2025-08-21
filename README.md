
# 🧠 Stress Level Prediction

This project focuses on **predicting stress levels** (Low, Medium, High → later converted into **Binary: High vs Not High**) using a dataset of lifestyle, demographic, and health factors.
We applied **Exploratory Data Analysis (EDA)**, **Feature Engineering**, and trained multiple **Machine Learning & Deep Learning models** to evaluate performance.

---

## 📂 Project Structure

* `stress.csv` → Dataset
* `stress.ipynb` → Jupyter Notebook with all code
* `README.md` → Project documentation

---

## 🔍 Steps in the Project

### 1. Data Preprocessing

* Cleaned column names
* Handled missing values (median for numeric, `"Unknown"` for categorical)
* Encoded categorical variables using **Label Encoding** / **One-Hot Encoding**
* Scaled numeric variables using **StandardScaler**
* Converted **Stress Level** into:

  * Multi-class: `Low`, `Medium`, `High`
  * Binary: `0 = Not High`, `1 = High`

---

### 2. Exploratory Data Analysis (EDA) 📊

We created visualizations to understand the dataset:

* **Age Distribution**
* **Stress Level Distribution**
* **Sleep Hours, Work Hours, Physical Activity Hours**
* **Stress Level vs Gender**
* **Average Physical Activity by Stress Level / Gender**
* **Correlation Heatmap**

---

### 3. Feature Engineering ⚙️

* Standardized continuous features (e.g., Age, Sleep Hours)
* One-Hot encoded categorical features (e.g., Gender, Occupation, Diet Quality)
* Final feature matrix combined **scaled numeric + encoded categorical**

---

### 4. Models Implemented 🤖

We trained and compared three models:

1. **Neural Network (TensorFlow/Keras)**

   * 2 Hidden layers with ReLU + Dropout
   * Adam optimizer, Early stopping
   * Evaluated on Accuracy, F1, ROC-AUC

2. **CatBoost Classifier**

   * Handles categorical features directly
   * Tuned with depth=8, learning\_rate=0.05
   * Evaluated with Accuracy, ROC-AUC, Confusion Matrix

3. **XGBoost Classifier**

   * Gradient boosting model with feature scaling + label encoding
   * Tuned with n\_estimators=500, max\_depth=6
   * Evaluated with Accuracy, ROC-AUC, Classification Report

---

### 5. Model Comparison 📈

We compared the models on key metrics:

* ✅ Accuracy
* ✅ F1 Score
* ✅ ROC-AUC

A **comparison plot** was generated showing performance across Neural Net, CatBoost, and XGBoost.

---

## 📊 Results

* Neural Net, CatBoost, and XGBoost all performed similarly (\~65–67% accuracy).
* Binary classification (High vs Not High) worked **much better** than multi-class (33% accuracy).
* Feature importance analysis (CatBoost & XGBoost) revealed key drivers of stress like **Work Hours, Sleep Hours, and Social Media Usage**.

---

## 🚀 How to Run

1. Clone the repo:

   ```bash
   git clone https://github.com/yourusername/stress-prediction.git
   cd stress-prediction
   ```
2. Install requirements:

   ```bash
   pip install -r requirements.txt
   ```
3. Run Jupyter Notebook:

   ```bash
   jupyter notebook stress.ipynb
   ```

---

## 📌 Future Improvements

* Hyperparameter tuning for better accuracy
* Try advanced deep learning (LSTMs, Attention)
* Use SHAP for explainable AI insights

---

## 🏷️ Tech Stack

* Python 🐍
* Pandas, NumPy
* Scikit-learn
* CatBoost, XGBoost
* TensorFlow / Keras
* Seaborn, Matplotlib

---

✨ **Conclusion**:
This project demonstrates how machine learning and deep learning can help analyze stress patterns from lifestyle and demographic data. While current accuracy is \~67%, further feature engineering and tuning may push it higher.
