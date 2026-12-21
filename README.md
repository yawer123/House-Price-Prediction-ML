
# House Price Prediction Using Machine Learning

## Project Description

This project develops a machine learning-based
house price prediction system using the California
Housing dataset.

Two regression algorithms are implemented:
1. Linear Regression
2. Random Forest Regression

## Objectives

- Understand housing data.
- Perform exploratory data analysis.
- Preprocess numerical features.
- Train machine learning models.
- Compare regression algorithms.
- Evaluate prediction performance.

## Dataset

California Housing Dataset from Scikit-learn.

Target variable: MedHouseVal.

The target is measured in units of $100,000.

## Technologies

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

## Project Structure

```text
House-Price-Prediction-ML/
│
├── house_price_prediction.py
├── requirements.txt
├── README.md
├── house_price_distribution.png
├── correlation_heatmap.png
├── actual_vs_predicted.png
├── feature_importance.png
└── house_price_model.joblib
```

## Methodology

1. Dataset collection
2. Data exploration
3. Data preprocessing
4. Train-test splitting
5. Model development
6. Model evaluation
7. Prediction

## Evaluation Metrics

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R-squared (R2)

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project:

```bash
python house_price_prediction.py
```

The dataset is downloaded automatically
when first executed.

## Author

Dr. Mujtaba Ashraf Qureshi

Ph.D. Information Technology (Data Science)

Assistant Professor, Computer Science

## Future Enhancements

- Advanced ensemble algorithms
- Hyperparameter optimization
- Explainable AI using SHAP
- Web-based prediction interface

## Results and Visualizations

### 1. House Price Distribution

![House Price Distribution](images/house_price_distribution.png)

### 2. Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)

### 3. Actual vs Predicted Prices

![Actual vs Predicted](images/actual_vs_predicted.png)

### 4. Feature Importance

![Feature Importance](images/feature_importance.png)
