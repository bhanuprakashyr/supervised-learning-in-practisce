# Sigmoid Function
## Description
The **sigmoid function** is a mathematical function known for its characteristic S-shaped curve, mapping any real-valued input to an output between 0 and 1[web:1][web:6][web:7]. This property makes it especially useful as an activation function in neural networks and for converting outputs to probabilities in machine learning[web:2][web:7].

## Mathematical Definition
The most commonly used sigmoid function is the logistic function, defined as:
\[
\sigma(x) = \frac{1}{1 + e^{-x}}
\]
where \(x\) is the input and \(e\) is Euler’s number (\(\approx 2.718\))[web:1][web:2][web:6].

## Properties
- **Domain**: All real numbers (\(-\infty, \infty\))[web:1][web:2].
- **Range**: Outputs fall within (0, 1) for the logistic variant[web:6][web:7].
- **Monotonicity**: The function is always increasing as \(x\) increases[web:2].
- **Differentiability**: The sigmoid function is differentiable everywhere, allowing for gradient calculations[web:2].
- **Asymptotes**: As \(x \to \infty\), \(\sigma(x) \to 1\); as \(x \to -\infty\), \(\sigma(x) \to 0\)[web:2][web:1].
- **Inflection Point**: Occurs at \(x = 0\), where the curve changes from convex to concave[web:1].
