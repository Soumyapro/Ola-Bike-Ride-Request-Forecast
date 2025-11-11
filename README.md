# Ola Bike Ride Request Forecast

This repository contains an end-to-end exploratory and predictive analysis of hourly Ola bike ride requests. The work focuses on feature engineering, exploratory data analysis (EDA), data cleaning, and training several regression models to estimate demand.

## Project Structure

- `pla.ipynb` – Main notebook with the full workflow: loading data, feature engineering, EDA, modeling, and evaluation.
- `ola.csv` – Source dataset.

## Dataset

The original dataset contains 10,886 hourly records with the following key fields:

- `datetime`: Timestamp of the observation.
- `season`, `weather`: Encoded categorical indicators of season and weather conditions.
- `temp`, `humidity`, `windspeed`: Continuous weather measurements.
- `casual`, `registered`, `count`: Counts of ride requests split by user type and combined total.

## Methodology Overview

### Feature Engineering
- Parsed `datetime` into `year`, `month`, `day`, and `time` (hour of day).
- Added binary indicators: `weekday` (weekend vs workday), `am_or_pm`, and `is_holiday` using the `holidays` package.
- Removed leakage-prone columns (`registered`, `datetime`, `date`, and optionally `time`).

### Handling Missing Data and Outliers
- Identified simultaneous gaps in `temp`, `humidity`, and `windspeed`.
- Filled missing values using grouped medians (`season × weather × time`, with fallbacks) to preserve temporal/seasonal structure.
- Applied IQR-based clipping to `temp`, `humidity`, and `windspeed` to limit extreme outliers without discarding rows.

### Exploratory Data Analysis
- Generated distribution, box, and bar plots to understand feature-target relationships.
- Created a styled correlation heatmap to reveal multicollinearity.

### Modeling
- Split data into training and test sets (80/20) and scaled numeric features for linear models.
- Trained baseline models: `LinearRegression`, `Lasso`, `Ridge`.
- Evaluated models using Mean Absolute Error (MAE) on both train and validation splits.

### Key Results
- Baseline linear models achieve MAE ≈ 56 ride requests on both train and validation sets, indicating stable generalization but leaving room for improvement.
- Regularized models (tuned Lasso/Ridge) provide marginal gains; further improvements will likely come from richer features or nonlinear models (e.g., Gradient Boosting, XGBoost).
