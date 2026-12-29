# Used Car Price Prediction Using Stacking Regressor
**Author:** Sohely Das | The Manhattan Project — Data Science Masterclass | Project 7

## Problem statement
Estimate used-car selling prices using vehicle age, usage, specifications, brand/model and seller characteristics.

## Approach
Data cleaning, EDA, train-only imputation and encoding, randomized search for three base learners (Random Forest, Gradient Boosting and XGBoost), out-of-fold stacking with RidgeCV, held-out evaluation, Random Forest feature importance and a raw-input prediction function.

## Results
| Model | MAE (INR) | RMSE (INR) | R² |
|---|---:|---:|---:|
| xgb | 99,173.74 | 200,352.19 | 0.9340 |
| rf | 98,868.82 | 260,783.00 | 0.8881 |
| gb | 115,460.74 | 292,878.42 | 0.8589 |
| Stacking Regressor | 109,368.98 | 308,212.53 | 0.8438 |
| Training median baseline | 394,827.48 | 811,751.35 | -0.0837 |

## Key findings
- Original records: 15,411; cleaned records: 15,244; training/test: 12,195/3,049.
- Stacking test MAE: INR 109,368.98.
- Stacking test RMSE: INR 308,212.53.
- Stacking test R²: 0.8438.
- Lowest observed test RMSE: xgb (INR 200,352.19); this is descriptive, not a new model-selection step.
- Leading Random Forest predictors: num__max_power, num__engine, num__vehicle_age, num__km_driven, num__mileage.
- Illustrative Swift prediction: INR 436,624.94.


## Recommendations and limitations
Use valuations as model-based benchmarks rather than guaranteed prices. Review large residuals and include condition, maintenance, geography and market date when available. Historical listing prices may differ from realized sales.

## Run in Colab
Open Used_Car_Price_Stacking_Regressor.ipynb, upload the original CSV when prompted, and run all cells. The notebook creates README.md and result files. Dataset filename: cardekho_imputated.csv.

## Author
Sohely Das, B.Tech CSE, Government College of Engineering and Ceramic Technology, Kolkata.
GitHub: https://github.com/SohelyDas
