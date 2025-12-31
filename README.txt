
Objective
Predict whether a patient has diabetes using given medical features.

 Model
- CatBoostClassifier as the main model.
- Trained on a train-validation split.

 Hyperparameter Optimization
- Optuna used to tune parameters for best ROC-AUC.
- Optimized: depth, learning rate, iterations, regularization, bagging temperature.

Workflow
1. Load and prepare dataset
2. Split into training and validation sets
3. Train CatBoost model
4. Optimize hyperparameters with Optuna
5. Train final model with best parameters
6. Generate Kaggle submission

Tools
Python, Pandas, NumPy, Scikit-learn, CatBoost, Optuna
