# Workspace Rental Price Tier Prediction

Four-class classification of workspace rental price tiers (MLP course, IIT Madras). Metric: Macro F1.

## Approach
- EDA, missing values, outliers, encoding
- Features from dates, facility text, location clusters and group statistics
- Validation on unseen operators (grouped split) to match the test data
- CatBoost, LightGBM and XGBoost, tuned with RandomizedSearchCV in scikit-learn Pipelines
- Blend with log-loss weights and class multipliers

## Result
Macro F1 about 0.70 on the Kaggle leaderboard.

## Files
- `notebook.ipynb`: full analysis and model code
Data is not included (course competition).
