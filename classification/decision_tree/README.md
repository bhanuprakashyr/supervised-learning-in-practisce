# Entropy, Conditional Entropy, and Information Gain

| Concept              | Formula                        | Meaning / Intuition                        | Notes |
|-----------------------|--------------------------------|--------------------------------------------|-------|
| **Entropy H(X)**      | - Σ p(x) · log₂ p(x)          | Measures disorder or uncertainty in X       | Max at uniform distribution 0 when pure |
| **Conditional Entropy H(X given Y)** | Σ P(y) · H(X given Y=y)     | Remaining uncertainty in X after knowing Y  | Weighted average entropy across Y |
| **Information Gain IG(X,Y)** | H(X) - H(X given Y)           | Reduction in uncertainty after knowing Y    | Higher IG → feature is more informative |

---

## Quick Intuition
- **Entropy**: "How messy is the dataset?"  
- **Conditional Entropy**: "How messy is X once I know Y?"  
- **Information Gain**: "How much did the mess reduce after knowing Y?"  
