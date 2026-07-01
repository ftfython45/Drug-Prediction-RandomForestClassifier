Drug Prediction using Random Forest

Project Overview

This project predicts the correct drug for a patient based on medical attributes using Machine Learning.

It uses the Drug200 dataset and a Random Forest Classifier.

The goal is to classify which drug should be prescribed.

---

Dataset

Dataset: Drug200

Features:

- Age
- Sex
- Blood Pressure (BP)
- Cholesterol
- Na_to_K ratio

Target:

- Drug

Possible classes:

- DrugY
- DrugA
- DrugB
- DrugC
- DrugX

---

Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

Machine Learning Pipeline

1. Data Loading

Loaded dataset using pandas.

2. Data Preprocessing

Used ColumnTransformer:

- OneHotEncoder for categorical columns
- Numerical columns passed directly

3. Model Building

Used Random Forest Classifier

4. Pipeline

Combined preprocessing and model into one pipeline.

5. Model Training

Split dataset into train and test sets.

6. Evaluation

Evaluated using:

- Accuracy Score
- Precision
- Recall
- F1-score
- Confusion Matrix

---

Model Performance

Final Results:

- Accuracy: 1.00
- Precision: 1.00
- Recall: 1.00
- F1-score: 1.00

Train Score:

- 1.00

Test Score:

- 1.00

---

Visualization

Confusion Matrix was used for classification analysis.

---

Conclusion

The Random Forest model achieved perfect classification on the Drug200 dataset.

This dataset is small and rule-based, making it highly suitable for tree-based models.

This project demonstrates:

- Classification
- Pipeline usage
- Encoding categorical data
- Random Forest modeling
- Evaluation metrics

---