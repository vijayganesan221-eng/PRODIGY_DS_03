# PRODIGY_DS_03

## Task 03: Decision Tree Classifier

**Internship:** Prodigy Infotech, Data Science
**Dataset:** Bank Marketing (bank-full.csv, 45,211 customers)
**Goal:** Predict whether a customer will subscribe to a term deposit

## What I did
- Loaded and checked the data (no missing values)
- Encoded text columns with one-hot encoding
- Split the data: 80% training, 20% testing
- Trained a Decision Tree (max_depth = 4)
- Evaluated with accuracy, confusion matrix and classification report

## Key findings
- About 90% accuracy on the test data
- Most important features: call duration and previous campaign outcome
- The data is imbalanced (about 88% "no"), so accuracy alone is not enough

## Tools used
Python, pandas, scikit-learn, matplotlib, Google Colab

## File
`Task3_Decision_Tree.ipynb`
