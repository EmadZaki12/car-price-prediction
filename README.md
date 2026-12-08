
# Car Price Prediction

A regression project that predicts used-car prices from their specifications, built with scikit-learn.

## Dataset
- 19,237 training rows and 8,245 test rows, 18 columns each (manufacturer, model, production year, mileage, engine volume, fuel type, and so on).
- Target: Price. The model trains on log1p(Price) and predictions are converted back with expm1.

## Data cleaning
One prepare() function is applied to both train and test so they go through exactly the same steps:
- Levy: "-" marks a missing value, so it is converted to NaN and then to a number.
- Mileage: stored as text with a " km" suffix; the suffix is stripped and values above 1,000,000 km are treated as invalid.
- Engine volume: some values carry "Turbo", so it becomes a separate 0/1 column plus a numeric volume.
- Doors: exported from Excel as "04-May" / "02-Mar", mapped back to 4 / 2.
- Cylinders: values above 12 are invalid and set to NaN.
- Duplicate rows removed; prices below $500 and above the 99.9th percentile dropped.
- Two new features: Car_Age and Mileage_Per_Year.

## Approach
- Preprocessing lives inside a scikit-learn Pipeline (ColumnTransformer): median imputation and scaling for numeric columns, most-frequent imputation plus OneHotEncoder(min_frequency=10) for categorical ones. Everything is learned on the training split only.
- 80/20 train-test split, random_state=42.

## Results

| Model | Train R2 | Test R2 | MAE | MAPE |
|---|---|---|---|---|
| Linear Regression | 0.407 | 0.382 | $8,364 | 100.8% |
| Random Forest | 0.934 | 0.761 | $4,360 | 38.5% |
| Gradient Boosting | 0.860 | 0.742 | $4,851 | 43.1% |

Random Forest performed best: *R2 = 0.761* and *MAE around $4,360* on the holdout set.

## Files
- Car_Price_Prediction.ipynb: the full notebook. It also generates submission.csv with predictions for test.csv.

## How to run
1. pip install pandas numpy scikit-learn matplotlib seaborn
2. Put train.csv and test.csv next to the notebook.
3. Update the two file paths in section 1 and run all cells.

## Author
Emad Fouad
