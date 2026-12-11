# GridSearchCV_ML

# Iris Classification & Hyperparameter Tuning

A machine learning notebook focused on classifying the Iris dataset, evaluating baseline models, and optimizing hyperparameters using cross-validation and search strategies.

## Overview

This project covers an end-to-end experimentation workflow on the Iris dataset, including:
- Loading and inspecting the dataset and target classes
- Preparing features and train/test splits
- Training and evaluating baseline classification models (`DecisionTreeClassifier` and `SVC`)
- Applying cross-validation to measure generalization performance
- Tuning hyperparameters using systematic search methods (such as grid/randomized search)

## Models & Techniques

- **Decision Tree (`DecisionTreeClassifier`)**: Useful for interpretable, non-linear decision boundaries across feature thresholds.
- **Support Vector Classifier (`SVC`)**: Effective for margin-based classification across feature spaces with kernel/regularization tuning.
- **Cross-Validation & Hyperparameter Search**: Helps prevent overfitting to a single split and identifies stronger parameter combinations.

## Workflow Summary

1. **Data Setup**: Import libraries, load the Iris dataset, and inspect feature shapes and labels.
2. **Train/Test Split**: Separate data for model fitting and held-out evaluation.
3. **Baseline Modeling**: Fit initial `DecisionTreeClassifier` and `SVC` models and check baseline accuracy/metrics.
4. **Cross-Validation & Tuning**: Use cross-validation and hyperparameter search (`GridSearchCV` / `RandomizedSearchCV`) to compare configurations and evaluate the best estimator.

## Prerequisites

- Python 3.x
- `numpy`
- `pandas`
- `scikit-learn`
- `jupyter` / notebook environment
