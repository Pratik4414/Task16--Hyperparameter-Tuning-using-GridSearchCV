# Task 16: Hyperparameter Tuning using GridSearchCV

## Objective
To perform hyperparameter tuning using GridSearchCV on the Breast Cancer dataset.

## Steps Performed
- Loaded Breast Cancer Dataset from sklearn
- Split data into training and testing sets
- Trained default Random Forest model
- Applied GridSearchCV with 5-fold cross-validation
- Extracted best parameters
- Compared default and tuned model performance

## Best Parameters
- Best Parameters: `{'max_depth': 10, 'min_samples_split': 2, 'n_estimators': 200}`
- Default Model Test Accuracy: `0.9649` (96.49%)
- Tuned Model Test Accuracy: `0.9649` (96.49%)

## Conclusion
Both the default and tuned Random Forest models achieved the same test accuracy (`0.9649`) on this split; GridSearchCV identified `{'max_depth': 10, 'min_samples_split': 2, 'n_estimators': 200}` via 5-fold cross-validation.

## Context
- Recorded metrics and parameters above match the executed output stored in `TASK16_Hyperparameter_Tuning_using_GridSearchCV_.ipynb`.
- Completed as part of the Elevate Labs AI & ML Internship (guided learning assignment).
