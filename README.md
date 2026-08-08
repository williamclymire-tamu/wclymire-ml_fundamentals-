# ML Fundamentals Practice

This repository is a personal practice space for re-implementing core machine learning ideas from first principles.

The goal is to work through core machine learning topics one by one: derive the method, implement it in NumPy and PyTorch, verify it against a reference library, and write up the key intuition and failure modes.

## Practice Philosophy

Each topic is considered complete when all of the following are true:

1. The derivation is correct and can be explained from memory.
2. The NumPy version is vectorized and numerically matches the reference.
3. The PyTorch version trains and matches the reference behavior.
4. The training loop can be written cold from memory.
5. Failure modes, assumptions, and time/space complexity can be stated clearly.
6. A short write-up exists in the repo.

## Current Focus

The current workspace is centered on foundational fluency, especially around NumPy and basic linear algebra habits.

- Broadcasting and shape reasoning
- Views vs copies
- Strides and memory layout
- Vectorized operations and reduction semantics
- Basic numerical stability practices

## Study Topics

### NumPy Fluency
- Broadcasting rules and shape reasoning
- Views, copies, strides, and memory layout
- Fancy indexing, masking, and conditional selection
- Reductions, keepdims, and axis semantics
- Random numbers and reproducibility
- Numerical stability primitives

### pandas Fluency
- Indexing semantics and alignment
- GroupBy split-apply-combine
- Merge/join behavior
- Reshaping and missing data handling

### Linear Regression
- Derive MSE and gradient
- Implement closed-form and gradient descent solutions
- Compare against scikit-learn and PyTorch

### Logistic Regression
- Derive sigmoid, cross-entropy, and gradient
- Implement stable NumPy and PyTorch versions
- Understand calibration and regularization

### k-Nearest Neighbors
- Derive distance-based classification
- Implement vectorized distance computation
- Understand the curse of dimensionality and scaling

### Support Vector Machines
- Derive hinge loss and margin-based objective
- Implement primal subgradient descent
- Understand the role of regularization and kernels

### Decision Trees
- Derive impurity measures and greedy splits
- Implement a recursive tree learner
- Compare against scikit-learn

### Random Forest and Gradient Boosting
- Understand bagging, boosting, and subsampling
- Implement tree ensembles and boosting updates

### k-Means and PCA
- Derive Lloyd’s algorithm and PCA from first principles
- Implement both with NumPy

### MLP with Hand-Written Backprop
- Build a small multilayer perceptron from scratch
- Implement forward and backward passes manually
- Gradient-check the implementation

### Deep Learning Foundations
- Convolutional networks
- Recurrent networks
- LSTMs
- Attention and transformers
- Fine-tuning pretrained models

## Suggested Workflow

For each topic, follow this loop:

1. Derive the method by hand.
2. Implement it in NumPy.
3. Verify it against a reference implementation.
4. Re-implement it in PyTorch.
5. Write down the intuition, assumptions, and failure modes.

## Files

- num.py — current NumPy experimentation file

## Notes

This repository is intentionally simple. The main value comes from repeated practice, clear explanations, and checking implementations against known references rather than rushing through many topics.
