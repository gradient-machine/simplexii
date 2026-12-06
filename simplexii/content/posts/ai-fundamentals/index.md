+++
title = "Foundations of Machine Learning"
date = 2026-12-06T10:00:00Z
draft = false
description = "Mathematical foundations of machine learning: loss functions, gradient descent, and optimization"
tags = ["machine-learning", "deep-learning", "optimization", "neural-networks", "gradient-descent"]
categories = ["Artificial Intelligence"]
keywords = ["ml", "deep-learning", "neural-networks", "gradient-descent", "loss-function"]
math = true
+++

# Foundations of Machine Learning

Machine learning stands at the intersection of mathematics, statistics, and computer science. Understanding its foundations requires a solid grasp of optimization theory and linear algebra.

## The Learning Problem

At its core, machine learning is an optimization problem. Given a dataset $\mathcal{D} = \{(x_1, y_1), \ldots, (x_n, y_n)\}$ where $x_i \in \mathbb{R}^d$ are input features and $y_i \in \mathbb{R}$ are target values, we seek a function $f: \mathbb{R}^d \to \mathbb{R}$ that minimizes prediction error.

### Loss Function

The loss function measures prediction accuracy:

$$L(f) = \frac{1}{n} \sum_{i=1}^{n} \ell(f(x_i), y_i)$$

where $\ell(\hat{y}, y)$ is the per-sample loss function.

### Empirical Risk Minimization

$$f^* = \arg\min_f \hat{R}(f) = \arg\min_f \frac{1}{n} \sum_{i=1}^{n} \ell(f(x_i), y_i)$$

## Gradient Descent

For differentiable losses, gradient descent provides an effective optimization strategy:

$$\theta_{t+1} = \theta_t - \alpha \nabla_\theta \hat{R}(\theta_t)$$

where:
- $\theta$ are the model parameters
- $\alpha$ is the learning rate
- $t$ denotes the iteration number

### Convergence Analysis

The convergence rate depends on the Lipschitz continuity of the gradient:

$$|\nabla f(x) - \nabla f(y)| \leq L |x - y|$$

## Neural Networks

A neural network with one hidden layer is a composition of functions:

$$\hat{y} = f_W(x) = W^{(2)} \sigma(W^{(1)} x + b^{(1)}) + b^{(2)}$$

where $\sigma$ is an activation function.

### Common Activation Functions

| Activation | Formula | Range | Properties |
|------------|---------|-------|------------|
| Sigmoid | $\sigma(x) = \frac{1}{1 + e^{-x}}$ | $(0, 1)$ | Smooth, saturating |
| Tanh | $\tanh(x) = \frac{e^x - e^{-x}}{e^x + e^{-x}}$ | $(-1, 1)$ | Zero-centered |
| ReLU | $\text{ReLU}(x) = \max(0, x)$ | $[0, \infty)$ | Sparse, non-saturating |
| GELU | $\text{GELU}(x) = x \Phi(x)$ | $\mathbb{R}$ | Smooth, probabilistic |

### Backpropagation

The gradients are computed using the chain rule:

$$\frac{\partial L}{\partial W^{(2)}} = \nabla_a \otimes h$$

$$\frac{\partial L}{\partial W^{(1)}} = (\nabla_z \odot \sigma'(z)) \otimes x^T$$

where $a = W^{(2)} h + b^{(2)}$, $z = W^{(1)} x + b^{(1)}$, and $h = \sigma(z)$.

## Regularization Techniques

### L2 Regularization (Ridge)

$$L_{\text{total}} = L + \frac{\lambda}{2} \|W\|^2$$

### Dropout

During training, neurons are randomly set to zero with probability $p$:

$$\hat{y} = \sum_{i \in \mathcal{S}} w_i x_i$$

where $\mathcal{S}$ is a random subset of neurons.