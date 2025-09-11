# Random Forest — Quick Guide

Random Forest is an **ensemble learning method** that builds many decision trees and combines them to improve accuracy and robustness. It reduces overfitting compared to a single decision tree.

---

## 1. Core Idea
- A Random Forest = **collection of decision trees**.
- Each tree is trained on:
  - A **bootstrap sample** (random sampling with replacement of training data).
  - A **random subset of features** at each split.
- Final prediction = **majority vote** (classification) or **average** (regression).

---

## 2. Why Random?
- **Bootstrap sampling** → different subsets of data per tree.  
- **Feature randomness** → each split considers only a subset of features.  
Together, this decorrelates the trees, making the ensemble more stable.

---

## 3. Advantages
- Handles high-dimensional data well.  
- Less prone to overfitting than a single decision tree.  
- Robust to noise and missing values.  
- Provides **feature importance** (based on impurity reduction or permutation tests).  

---

## 4. Limitations
- Slower to train and predict compared to one tree.  
- Less interpretable than a single decision tree.  
- Requires hyperparameter tuning for best performance.  

---

## 5. Key Hyperparameters
- `n_estimators`: Number of trees (more → better but slower).  
- `max_depth`: Maximum depth of each tree.  
- `min_samples_split` / `min_samples_leaf`: Control minimum data to split nodes.  
- `max_features`: Number of features considered at each split.  
  - For classification → default = √(features).  
  - For regression → default = all features.  