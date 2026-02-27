# Telecom Subscriber Classification Analysis

This study presents a data-driven analysis of telecom subscriber trends in Nigeria using classification models. The study focuses on predicting subscriber status — **Gain**, **Loss**, or **No Change** — based on the number of subscribers and the telecom operator.

The dataset used in this project was collected from the official website of the : The Nigerian Communications Commission (NCC) official website; ncc.gov.ng 

---

## 📌 Project Objectives

The main objectives of this project are to:

- Explore and visualize telecom subscriber data using statistical graphics.
- Build classification models to predict subscriber change status.
- Compare the performance of Logistic Regression, Multinomial Logistic Regression, and Random Forest models.

---

## 🧰 Tools and Technologies

- **R Programming Language**
- **R Markdown** (PDF report generation)
- **ggplot2** (Data visualization)
- **caret** (Model evaluation)
- **nnet** (Multinomial Logistic Regression)
- **randomForest** (Machine Learning model)
- **openxlsx** (Excel data import)

---

## 📊 Models Implemented

1. **Logistic Regression**
   - Used for binary classification of subscriber outcomes.
   - Showed weak performance due to strong class imbalance.

2. **Multinomial Logistic Regression**
   - Extended classification to three categories: Gain, Loss, and No Change.
   - Performance remained limited due to sparse minority classes.

3. **Random Forest**
   - Provided better predictive performance.
   - Captured nonlinear relationships and interactions between predictors.
   - Demonstrated that both *Operator* and *Subscribers* are important variables.

---

## 📈 Key Visualizations

- Distribution of subscribers
- Subscribers by operator (boxplots)
- Target class distribution (bar chart)
- Monthly subscriber trends by operator
- Confusion matrix heatmap
- ROC curve
- Variable importance plot
- Model accuracy comparison chart

These visualizations were used to support interpretation and highlight patterns in the data.

---

## 🧪 Model Evaluation

Models were evaluated using:
- Confusion Matrix
- Accuracy
- Sensitivity and Specificity
- ROC Curve (for Logistic Regression)
- Out-of-Bag (OOB) Error Rate (for Random Forest)

Results showed that Random Forest outperformed Logistic Regression, although prediction of minority classes ("Loss" and "No Change") remained challenging due to class imbalance.

---

## 📂 Project Structure

---

## 📑 Output

- **Telecom.pdf** – A complete analytical report including:
  - Data preprocessing
  - Visualizations
  - Model results
  - Interpretations
  - Discussion and conclusion

---

## 🔍 Key Findings

- The dataset is highly imbalanced, with most observations belonging to the **Gain** category.
- Telecom operator type significantly influences subscriber change status.
- Subscriber count alone is not a strong predictor.
- Random Forest performs better than Logistic Regression for this classification task.
- Additional predictors and class balancing techniques are required for improved accuracy.

---

## 🚀 Future Work

Future improvements may include:

- Applying class balancing techniques such as SMOTE.
- Including additional predictors (e.g., revenue, churn rate, service usage).
- Using advanced machine learning algorithms such as Gradient Boosting or Neural Networks.
- Incorporating time-series features for better temporal prediction.

---

## 👤 Author

**Elu Odibe Olawale**  
Statistician | Data Analyst | Researcher  

---

## 📜 License

This project is for educational and portfolio purposes. Data is sourced from publicly available NCC records.

---
