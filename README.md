# Decision Trees and Random Forests — Breast Cancer Classification

This repository implements decision tree and random forest classifiers on the Breast Cancer dataset.

## Contents
- `decision_tree_random_forest.py`
- `metrics.json`
- `REPORT.txt`
- `images/`

## Steps
1. Train Decision Tree and visualize it.
2. Limit depth to reduce overfitting.
3. Train Random Forest and compare accuracy.
4. Show feature importances.
5. Evaluate with cross-validation.

## Interview Prep
- Decision trees split data by maximizing information gain.
- Entropy/information gain measure impurity reduction.
- Random forest uses bagging to combine trees, reducing overfitting.
- Overfitting: model fits noise, prevented by pruning or ensembles.
- Bagging: bootstrap sampling + aggregation.
- Feature importance: contribution of features to model.
- Random forest: robust, accurate, less interpretable, computationally heavy.
