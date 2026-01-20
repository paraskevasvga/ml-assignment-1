# Machine Learning Assignments

This repository contains a collection of assignments completed for the Machine Learning course.
The work is organized into four parts, each focusing on different fundamental machine learning
methods, combining theoretical understanding with practical implementation.

---

## Part 1 – Linear Models & Regression

In this part, linear regression models are implemented from scratch using PyTorch tensors.
The focus is on understanding the full training pipeline, including preprocessing,
optimization, and regularization.

Main topics:
- Data normalization and bias augmentation
- Linear regression with manual gradient descent
- Mean Squared Error loss
- Effect of learning rate on convergence
- Polynomial regression and overfitting
- L2 regularization and its impact on model generalization
- Analysis of feature weights and predictions

---

## Part 2 – Logistic Regression & Classification

This part explores classification using logistic regression, both in binary and multiclass
settings, with emphasis on decision boundaries and model limitations.

Main topics:
- Logistic regression implemented from scratch
- Binary classification (Setosa vs Not Setosa)
- Multiclass classification using one-vs-rest strategy
- Softmax outputs and accuracy evaluation
- Decision boundary visualization
- Analysis of misclassifications and class overlap
- Limitations of logistic regression on non-linearly separable data (XOR)

---

## Part 3 – Neural Networks

In this part, neural networks are studied both theoretically and experimentally, highlighting
their ability to model nonlinear relationships.

Main topics:
- Importance of random weight initialization
- Mathematical explanation of why zero initialization fails
- Solving the XOR problem using a neural network
- Multi-Layer Perceptron (MLP) applied to the Iris dataset
- Effect of the number of hidden neurons on performance
- Comparison between neural networks and logistic regression

---

## Part 4 – Density Estimation & Mixture of Gaussians

This part focuses on probabilistic modeling and density estimation using Mixture of Gaussians
trained with the Expectation-Maximization (EM) algorithm.

Main topics:
- Visualization and analysis of feature distributions (F1, F2)
- Gaussian Mixture Models (MoG) with EM
- Sensitivity of EM to parameter initialization
- Maximum Likelihood classification between phoneme classes
- Comparison of classifiers using different numbers of Gaussian components
- Decision boundary visualization for MoG classifiers
- Singular covariance problem in high-dimensional data
- Regularization of covariance matrices to ensure numerical stability

---

## Repository Structure

Each part contains:
- A Jupyter notebook (`.ipynb`) with the full implementation and experiments
- A PDF report explaining the methodology, results, and conclusions
