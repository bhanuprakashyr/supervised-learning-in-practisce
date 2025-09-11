# Naive Bayes – Learning Notes

## 1. Probability Basics
- **Probability** = favorable outcomes / total outcomes.
- **Independent events**: Multiply probabilities.
  - Example: Rolling two 2’s with a fair die → (1/6) × (1/6) = 1/36.
- **Complement rule**:  
  - P(at least one event) = 1 – P(no events).  
  - Example: At least one “2” in two rolls → 1 – (5/6)² = 11/36.

## 2. Bayes’ Theorem
- Formula:  
  \[
  P(A|B) = \frac{P(B|A) \cdot P(A)}{P(B)}
  \]
- Meaning: Updates probability of event **A** given evidence **B**.
- Useful for **dependent events** (knowing B changes the probability of A).
- Example (medical test): Probability of disease given positive test.

## 3. Naive Bayes
- Built on Bayes’ theorem.
- **Naive assumption**: Features are conditionally independent given the class.
- Formula:  
  \[
  P(C|x_1, x_2, …, x_n) \propto P(C) \prod_{i=1}^{n} P(x_i|C)
  \]
- Works well even if independence assumption is not strictly true.

## 4. Single Variable Classification
- With one variable (e.g., blood sugar), calculate probability for each class:
  - P(Diabetic | blood sugar)  
  - P(Pre-diabetic | blood sugar)  
  - P(Non-diabetic | blood sugar)  
- Pick the class with the **highest probability**.

## 5. Multiple Variables
- Extend formula to multiple features:
  - P(C|x₁, x₂, …, xₙ) = P(C) × P(x₁|C) × P(x₂|C) × … × P(xₙ|C)
- Example: Predict diabetes using **blood sugar, age, blood pressure, hereditary** etc.

## 6. Classification Rule
- For binary classes: predict **class = 1** if P(Class=1|X) > 0.5.  
- For multi-class: compute probabilities for all classes, choose the **argmax**.

## 7. Key Use Cases
- Text classification (spam filtering, sentiment analysis).  
- Medical diagnosis.  
- Document categorization.  

## 8. Strengths & Weaknesses
- ✅ Fast, simple, works surprisingly well in practice.  
- ✅ Scales to large datasets and many features.  
- ❌ Independence assumption often unrealistic.  
- ❌ Struggles with correlated features.
