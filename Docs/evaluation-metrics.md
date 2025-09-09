# Evaluation Metrics for Classification

When we build a classifier (Logistic Regression, Naïve Bayes, Decision Trees, etc.), we need to measure **how well it performs**.  
These metrics are based on the **Confusion Matrix**:

|                | Predicted Positive | Predicted Negative |
|----------------|-------------------|-------------------|
| **Actual Positive** | True Positive (TP)   | False Negative (FN) |
| **Actual Negative** | False Positive (FP)  | True Negative (TN)  |

# Classification Evaluation Metrics

| Metric        | Formula                                                                 | Intuition (What it means)                             | Good Values / Indicators |
|---------------|-------------------------------------------------------------------------|-------------------------------------------------------|--------------------------|
| **Accuracy**  | (TP + TN) / (TP + TN + FP + FN)                                         | Overall correctness                                   | High (close to 1), but misleading if data is imbalanced |
| **Precision** | TP / (TP + FP)                                                          | Of predicted positives, how many are correct?         | High → fewer false alarms (FP) |
| **Recall (TPR / Sensitivity)** | TP / (TP + FN)                                         | Of actual positives, how many were found?             | High → fewer misses (FN) |
| **F1-Score**  | 2 × (Precision × Recall) / (Precision + Recall)                         | Balance between precision & recall                    | High (close to 1), useful in imbalanced datasets |
| **Specificity (TNR)** | TN / (TN + FP)                                                  | Of actual negatives, how many were correctly predicted? | High → model avoids false alarms |
| **ROC-AUC**   | Area under ROC curve (TPR vs FPR)                                       | Ability to rank positives above negatives             | >0.8 good, >0.9 excellent, 0.5 = random |
| **Log Loss (Cross-Entropy)** | -(1/N) Σ [ y log(p) + (1-y) log(1-p) ]                  | Penalizes confident wrong predictions                 | Lower = better (0 is perfect) |

---

## Quick Summary
- For **balanced data**: Accuracy, F1, AUC all matter.  
- For **imbalanced data**: Focus more on Precision, Recall, F1, and AUC.  
- Log Loss is best when comparing **probabilistic classifiers**.
