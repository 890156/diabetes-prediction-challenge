# Diabetes Prediction – Kaggle

This repository contains a machine learning solution for a Kaggle binary classification problem aimed at predicting diabetes from tabular medical data.

## Objective

The goal of this project is to build an accurate and well-optimized classification model that can predict whether a patient has diabetes based on the provided features.

## Model

* CatBoostClassifier was used as the primary model due to its strong performance on tabular datasets.
* The model was trained and evaluated using a train-validation split.

## Hyperparameter Optimization

* Optuna was used to automatically tune the model hyperparameters.
* The optimization process focused on maximizing the ROC-AUC score.
* Key optimized parameters include depth, learning rate, number of iterations, regularization strength, and bagging temperature.

## Workflow

1. Load and prepare the dataset
2. Split data into training and validation sets
3. Train a CatBoost model
4. Optimize hyperparameters using Optuna
5. Train the final model with best parameters
6. Generate predictions for Kaggle submission

## Tools and Libraries

* Python
* Pandas
* NumPy
* Scikit-learn
* CatBoost
* Optuna
