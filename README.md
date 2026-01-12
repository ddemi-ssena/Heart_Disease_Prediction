# ❤️ Heart Disease Prediction Using Machine Learning

A comprehensive machine learning project that predicts the presence of heart disease using clinical and demographic patient data.  
This study emphasizes **interpretability, medical relevance, and robust evaluation**, making it suitable for healthcare-oriented machine learning applications.

---

## 📌 Project Motivation

Heart disease remains one of the leading causes of mortality worldwide. Early and accurate diagnosis plays a critical role in reducing mortality rates.  
The aim of this project is to develop a **reliable and interpretable binary classification model** that predicts whether a patient has heart disease based on routine medical measurements.

Rather than focusing solely on high accuracy, this project prioritizes:
- Clinical relevance
- Minimization of false negatives
- Model interpretability
- Proper evaluation using medical metrics

---

## 📊 Dataset Information

- **Dataset Name:** Heart Disease Dataset
- **Source:** UCI Machine Learning Repository  
- **Original Link:** https://archive.ics.uci.edu/ml/datasets/heart+disease
- **Collected by:** Cleveland Clinic Foundation

This project uses the **Cleveland subset**, which is the most commonly used and cleaned version of the dataset.

### Dataset Characteristics
- **Number of samples:** 270
- **Number of features:** 13
- **Target variable:** Presence of heart disease
  - `1` → Heart disease detected
  - `0` → No heart disease

The dataset contains **no missing values** and consists entirely of numerical features, making it well-suited for classical machine learning algorithms.

---

## 🧬 Feature Description

The dataset includes the following medical attributes:

- Age
- Sex
- Chest Pain Type
- Resting Blood Pressure
- Serum Cholesterol
- Fasting Blood Sugar
- Resting ECG Results
- Maximum Heart Rate Achieved
- Exercise-Induced Angina
- ST Depression (Oldpeak)
- Slope of Peak Exercise ST Segment
- Number of Major Vessels Colored by Fluoroscopy
- Thallium Stress Test Result

These features are commonly used in clinical risk assessment for cardiovascular disease.

---

## 🔍 Exploratory Data Analysis (EDA)

Exploratory analysis was conducted to understand:
- Feature distributions
- Class balance
- Correlations between variables
- Clinically meaningful patterns

### Key Findings
- The dataset is **reasonably balanced** (~55% no disease, ~45% disease).
- Features such as **Thallium test results, number of major vessels, Oldpeak, and Max Heart Rate** show strong correlation with heart disease.
- Several variables exhibit skewed distributions, which is expected and clinically meaningful in medical data.

Outliers were **intentionally preserved** to avoid removing potentially important pathological cases.

---

## 🛠️ Data Preprocessing

- Column names were standardized for readability.
- The target variable was encoded as binary (0/1).
- No aggressive normalization or outlier removal was applied to preserve medical interpretability.
- The dataset was split into training and test sets using a stratified approach.

---

## 🤖 Machine Learning Models

Two different models were trained and compared:

### 1️⃣ Logistic Regression
- Chosen for its simplicity and interpretability.
- Widely used in medical and clinical research.
- Allows direct understanding of feature contributions.

### 2️⃣ Random Forest Classifier
- Non-linear ensemble model used for comparison.
- Capable of capturing complex relationships.
- Provides feature importance but at the cost of interpretability.

---

## 📈 Model Evaluation

The models were evaluated using multiple metrics to reflect real-world medical decision-making:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC–AUC Curve

### Performance Summary

| Model | Accuracy | Recall (Disease) | ROC–AUC |
|------|---------|------------------|--------|
| Logistic Regression | ~0.87 | **0.92** | **0.91** |
| Random Forest | ~0.81 | 0.83 | ~0.85 |

📌 **Logistic Regression achieved the best overall performance**, especially in recall, which is critical in healthcare applications to minimize missed diagnoses.

---

## 📉 ROC–AUC and Threshold Analysis

- ROC–AUC analysis demonstrated strong class separation.
- Multiple classification thresholds were tested.
- The default threshold (0.5) was selected as it provided the **best balance between sensitivity and specificity**, while minimizing false negatives.

This decision reflects real-world clinical priorities, where missing a disease case is more costly than a false alarm.

---

## 🧠 Key Insights

- Simpler models can outperform complex ones on small and structured datasets.
- Interpretability is crucial for medical machine learning applications.
- Evaluation metrics must align with domain-specific risks.
- Logistic Regression remains a strong baseline for healthcare prediction tasks.

---

## 🧪 Technologies Used

- Python
- Pandas, NumPy
- Matplotlib, Seaborn
- Scikit-learn
- Jupyter Notebook

---

## 📌 Conclusion

This project demonstrates how machine learning can be responsibly applied to healthcare data.  
By combining thoughtful data analysis, appropriate model selection, and medically meaningful evaluation, the study highlights the importance of **context-aware and interpretable machine learning** in clinical decision support systems.

---

## 🚀 Future Work

- Cross-validation and hyperparameter tuning
- Feature importance analysis with SHAP
- Deployment with a simple graphical user interface
- Testing on larger and more diverse medical datasets

---

## 👤 Author

Developed as part of a machine learning study focused on healthcare data analysis and predictive modeling.
