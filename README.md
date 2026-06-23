# 🏦 Loan Approval Prediction using Artificial Neural Networks

A machine learning project that predicts whether a loan application will be **Approved** or **Rejected** using an Artificial Neural Network (ANN) built with TensorFlow and Keras.

## 📌 Project Overview

Financial institutions process thousands of loan applications every day. This project uses historical applicant information to build a binary classification model that predicts loan approval status.

The model performs data preprocessing, feature encoding, scaling, model training, evaluation, and visualization to gain meaningful insights from the dataset.

---

## 🚀 Features

- Data preprocessing and cleaning
- Conversion of categorical variables into binary values
- Feature scaling using StandardScaler
- Artificial Neural Network implementation using TensorFlow/Keras
- Binary classification (Approved / Rejected)
- Model evaluation using:
  - Accuracy Score
  - Confusion Matrix
  - Classification Report
  - ROC Curve
- Feature Importance Analysis using Random Forest
- SHAP Explainability
- Exploratory Data Analysis and Visualization

---

## 🛠 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- TensorFlow / Keras
- SHAP

---

## 📂 Dataset Features

The model uses applicant information such as:

- Number of Dependents
- Education
- Self Employment Status
- Annual Income
- Loan Amount
- Loan Term
- Credit Score
- Residential Assets Value
- Commercial Assets Value
- Luxury Assets Value
- Bank Asset Value

Target Variable:

- **Loan Status**
  - Approved → 1
  - Rejected → 0

---

## 🧠 Model Architecture

```python
Input Layer (10 Features)
↓
Dense Layer (5 Neurons, Sigmoid Activation)
↓
Output Layer (1 Neuron, Sigmoid Activation)
```

Loss Function:

- Binary Crossentropy

Optimizer:

- Adam

---

## 📊 Visualizations Included

- Loan Approval Distribution
- Correlation Heatmap
- Income Distribution
- Income vs Loan Amount Scatter Plot
- Income Outlier Detection (Box Plot)
- Confusion Matrix
- Training vs Validation Accuracy Curve
- Feature Importance Plot
- ROC Curve
- SHAP Summary Plot

---

## 📈 Model Performance

| Metric | Value |
|----------|--------|
| Accuracy | **93%** |
| Problem Type | Binary Classification |
| Framework | TensorFlow/Keras |

---

## 🔄 Workflow

1. Load dataset
2. Remove unnecessary columns
3. Encode categorical features
4. Split training and testing data
5. Scale numerical features
6. Train ANN model
7. Generate predictions
8. Evaluate performance
9. Visualize insights

---

## 📷 Sample Outputs

- Confusion Matrix
- ROC Curve
- Feature Importance Graph
- SHAP Explainability Plot

---

## Future Improvements

- Hyperparameter tuning
- Deep Neural Network architecture
- Comparison with Random Forest and XGBoost
- Streamlit deployment
- Real-time prediction interface

---

## 👨‍💻 Author

**Akshith**

Computer Science & Engineering (Data Science)


---

⭐ If you found this project useful, consider giving the repository a star.
