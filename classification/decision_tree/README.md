# Entropy, Conditional Entropy, Information Gain, and Gini Index

| Concept                  | Formula                        | Meaning / Intuition                        |
|---------------------------|--------------------------------|--------------------------------------------|
| **Entropy H(X)**          | - Σ p(x) · log₂ p(x)          | Measures disorder/uncertainty in X          |
| **Conditional Entropy H(X given Y)** | Σ P(y) · H(X given Y=y) | Remaining uncertainty in X after knowing Y |
| **Information Gain IG(X,Y)** | H(X) - H(X given Y)         | Reduction in uncertainty after knowing Y    |
| **Gini Index**            | 1 - Σ p(x)²                   | Probability of misclassification if we label randomly |

---

## Quick Intuition
- **Entropy**: "How messy is the dataset?"  
- **Conditional Entropy**: "How messy is X once I know Y?"  
- **Information Gain**: "How much did the mess reduce after knowing Y?"  
- **Gini Index**: "What’s the chance I’d be wrong if I guessed?"  

# Example: Entropy vs Gini

Suppose we have a dataset with **two classes** (positive/negative).

---

### Case 1: Perfectly balanced (50/50)
- p₁ = 0.5, p₂ = 0.5  

**Entropy**  
H(X) = - [0.5·log₂(0.5) + 0.5·log₂(0.5)]  
= - [0.5·(-1) + 0.5·(-1)]  
= 1.0  

**Gini Index**  
Gini = 1 - (0.5² + 0.5²)  
= 1 - (0.25 + 0.25)  
= 0.5  

👉 Maximum impurity for 2-class case.

---

### Case 2: Skewed (90/10)
- p₁ = 0.9, p₂ = 0.1  

**Entropy**  
H(X) = - [0.9·log₂(0.9) + 0.1·log₂(0.1)]  
≈ - [0.9·(-0.152) + 0.1·(-3.322)]  
≈ 0.468  

**Gini Index**  
Gini = 1 - (0.9² + 0.1²)  
= 1 - (0.81 + 0.01)  
= 0.18  

👉 Lower impurity since one class dominates.

---

### Case 3: Pure (100/0)
- p₁ = 1.0, p₂ = 0.0  

**Entropy**  
H(X) = - [1·log₂(1) + 0·log₂(0)]  
= 0  

**Gini Index**  
Gini = 1 - (1² + 0²)  
= 0  

👉 Completely pure node.


## 1. How a binary decision tree is constructed (step-by-step)
1. Compute impurity (Entropy or Gini) of current node (parent).
2. For each feature:
   - If numeric: consider candidate thresholds (midpoints between sorted unique values).
   - If binary/categorical: consider splits like `feature == category` (or groupings of categories).
3. For each candidate split:
   - Partition data into left/right subsets.
   - Compute impurity of each child.
   - Compute weighted avg child impurity.
   - Compute **Information Gain** = parent_impurity − weighted_child_impurity.
4. Select feature & threshold with **maximum information gain** (or minimum weighted impurity).
5. Create left/right child nodes and repeat recursively.
6. Apply stopping criteria (see next).

---

## 2. Splitting by variable type
- **Numeric (continuous)**: split by threshold `x <= t` vs `x > t`. Candidate thresholds typically midpoints between consecutive sorted values.
- **Binary (0/1)**: split `x == 0` vs `x == 1`.
- **Categorical**:
  - If many categories, either: (a) binary split `category == c` vs `!= c`, or (b) evaluate meaningful groupings (costly).
  - Some algorithms handle multi-way splits directly (not binary).

---

## 3. When to stop (stopping criteria)
- Node is **pure** (all samples same class).
- Max tree **depth** reached.
- Minimum number of samples in node (or per split) threshold reached.
- Information gain < small epsilon (no meaningful reduction).
- Minimum leaf samples (avoid tiny leaves).

Stopping prevents overfitting; pruning can further reduce complexity after full growth.

---

## 4. Pruning & overfitting
- **Pre-pruning**: apply stopping criteria during growth (max_depth, min_samples_leaf).
- **Post-pruning**: grow full tree then prune branches that do not improve validation performance (cost complexity pruning).
- Trees fit noise easily — always validate with cross-validation or holdout set.

---

## 5. Common algorithms (short)
- **ID3** — uses Entropy & Information Gain. Handles categorical features. Greedy selection.
- **C4.5** — successor to ID3; handles continuous attributes, missing values; uses gain ratio sometimes.
- **CART (Classification and Regression Trees)** — uses Gini by default; produces binary splits; supports regression and classification.
- **CHAID** — chi-square based splitting; can do multi-way splits; common in categorical-heavy use-cases.

---