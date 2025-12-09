# 🍷 **Wine Quality Classification — EDA + Machine Learning**

This project analyzes the **Wine Quality Dataset** and builds a **Random Forest Classifier** to predict wine quality based on physicochemical properties.
The work includes **exploratory data analysis (EDA), preprocessing, feature engineering, model training, evaluation, and insights**.

---

## 📌 **Project Overview**

The goal of this project is to:

* Explore relationships between wine chemical properties and quality
* Clean and preprocess the dataset
* Detect outliers & correlations
* Train a classification model (Random Forest)
* Evaluate performance using classification metrics
* Identify the most important features that influence wine quality

---

## 🗂️ **Repository Structure**

```
wine-quality-classification/
│── Wine_Quality_Analysis_and_Modeling.ipynb
│── dataset/
│── visuals/
│── README.md
```

---

## 🛠️ **Technologies Used**

<p align="center">
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
<img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white"/>
<img src="https://img.shields.io/badge/Numpy-013243?style=for-the-badge&logo=numpy&logoColor=white"/>
<img src="https://img.shields.io/badge/Matplotlib-005C97?style=for-the-badge&logo=matplotlib&logoColor=white"/>
<img src="https://img.shields.io/badge/Seaborn-4C72B0?style=for-the-badge&logo=seaborn&logoColor=white"/>
<img src="https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white"/>
<img src="https://img.shields.io/badge/Random Forest-228B22?style=for-the-badge&logo=pytorch&logoColor=white"/>
</p>

---

# 🔍 **Exploratory Data Analysis (EDA)**

The following analyses were performed:

### ✔ Distribution Analysis

* Histograms
* Boxplots
* Violin plots

### ✔ Correlation Insights

A heatmap was used to identify key relationships, such as:

* Alcohol ↑ → Quality tends to increase
* Volatile acidity ↑ → Quality decreases
* Sulphates ↑ → Quality increases

### ✔ Outlier Detection

Outliers were handled using:

* Boxplot visualization
* IQR method

### ✔ Data Preprocessing

* Handling missing values
* Normalization/Scaling (if applied)
* Converting quality into binary/multiclass labels (based on dataset)

---

# 🤖 **Modeling — Random Forest Classifier**

### ✔ Data Split

* Train–Test split (typically 80/20)

### ✔ Model Training

A **Random Forest Classifier** was selected because:

* It handles nonlinear relationships
* It is robust to noise
* It performs well with tabular datasets
* It provides feature importance

### ✔ Evaluation Metrics

* Accuracy
* Precision
* Recall
* F1-Score
* Confusion Matrix

Add your actual results here (example):

```
Accuracy: 0.87
Precision: 0.84
Recall: 0.82
F1 Score: 0.83
```

---

# ⭐ **Feature Importance (Random Forest)**

Most important features may include:

| Feature              | Impact   |
| -------------------- | -------- |
| Alcohol              | High ↑   |
| Volatile acidity     | High ↓   |
| Sulphates            | Medium ↑ |
| Total sulfur dioxide | Medium   |
| Density              | Medium   |

*(You can fill in your own ranking.)*

---

# 📈 **Visualizations**

Stored in the **visuals/** folder:

* Correlation heatmap
* Feature importance bar chart
* Confusion matrix heatmap
* Distribution plots

---

# 📝 **Conclusion**

* Alcohol, volatile acidity, and sulphates are significant predictors of wine quality.
* Random Forest performed well and provided interpretable feature importance.
* Classification metrics indicate good model performance, making it suitable for quality grading tasks.
* EDA reveals meaningful patterns that align with real-world wine chemistry.

---

# 🚀 **Future Improvements**

* Try different models (XGBoost, SVM, Logistic Regression)
* Implement hyperparameter tuning (GridSearchCV / RandomizedSearchCV)
* Convert quality into **binary** (good/bad) or **multiclass** categories
* Build a Streamlit dashboard for real-time prediction

---

# 🙌 **Acknowledgements**

Dataset sourced from the **UCI Machine Learning Repository** (Wine Quality Dataset).

