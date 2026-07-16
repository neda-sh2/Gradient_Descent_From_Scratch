# Linear Regression from Scratch: Loss, Gradients, and Gradient Descent

## Overview
This project implements linear regression entirely from first principles — no scikit-learn, no machine learning library — to build a genuine understanding of how models are actually trained. It covers the linear model equation, a loss function (residual sum of squares), gradient calculation via calculus, and a full gradient descent optimization loop, with results validated against scikit-learn's analytical solution.

## Motivation
Calling `model.fit(X, y)` is one line of code, but understanding what happens inside that call is what separates someone who can use machine learning tools from someone who understands them. This project builds that understanding directly, then confirms the from-scratch implementation converges to the same answer as an established library.

## Dataset
- **Global wheat yield**, 23 years of production data (hg/ha), hardcoded directly in the notebook
- Source: [Kaggle Crop Yield Prediction Dataset](https://www.kaggle.com/datasets/patelris/crop-yield-prediction-dataset)

No external downloads required — the dataset is small enough to embed directly.

## Methods

**Language:** Python 3.10+ (NumPy and matplotlib only for the core implementation; scikit-learn used solely for validation)

**Implementation steps:**
1. Define the linear model `y = mx + b` as a plain Python function
2. Implement residual sum of squares (RSS) as the loss function
3. Visualize the loss surface via brute-force parameter sweep
4. Derive and implement the gradient of RSS with respect to both slope and intercept
5. Implement a gradient descent update step and run it iteratively to convergence
6. Compare convergence behavior across different learning rates
7. Validate the final result against `sklearn.linear_model.LinearRegression`

## Key Results
- The from-scratch gradient descent implementation converges to slope and intercept values matching scikit-learn's analytical solution within a small margin of error
- Learning rate experiments show the classic speed-vs-stability tradeoff: higher learning rates converge faster but risk instability, while lower rates are stable but slow
- Visualizing the loss surface confirms gradient descent is moving toward the true minimum, not converging to a local artifact

## How to Run

**Option 1 — Google Colab (recommended)**
1. Upload `Gradient_Descent_From_Scratch.ipynb` to Google Colab
2. Run all cells top to bottom — no external data downloads needed

**Option 2 — Local environment**
```bash
git clone https://github.com/yourusername/gradient-descent-from-scratch
cd gradient-descent-from-scratch
pip install -r requirements.txt
jupyter notebook Gradient_Descent_From_Scratch.ipynb
```

## Project Structure
```
gradient-descent-from-scratch/
├── README.md
├── Gradient_Descent_From_Scratch.ipynb
└── requirements.txt
```
