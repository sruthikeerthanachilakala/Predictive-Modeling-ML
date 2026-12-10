# Predictive Modeling Using Machine Learning

## Project Overview
This project uses supervised Machine Learning algorithms to predict student final grades based on academic and personal information.

## Objective
To build and evaluate regression models that predict student performance using historical student data.

## Dataset
- Dataset: Student Performance Dataset
- Source: UCI Machine Learning Repository
- Records: 395
- Features: 33
- Target Variable: G3 (Final Grade)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## Project Workflow
1. Dataset Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Data Preprocessing
5. Train-Test Splitting
6. Model Training
7. Model Evaluation
8. Data Visualization

## Machine Learning Algorithms
- Linear Regression
- Decision Tree Regression
- Random Forest Regression

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

## Visualizations
- Student Grade Distribution
- Study Time vs Final Grades
- Correlation Heatmap
- Model Performance Comparison
- Actual vs Predicted Grades
- Residual Error Distribution
- Feature Importance

## Expected Outcome
A comparative analysis of three supervised Machine Learning regression models to identify the model with the best predictive performance.

## Author
Sruthi Keerthana Chilakala


## results
Random Forest Model Performance

The Random Forest Regression model achieved the following results:

MAE: 1.1919

MSE: 3.9853

RMSE: 1.9963

R² Score: 0.8056

Result Interpretation

The Random Forest model achieved an R² score of approximately 80.56%, indicating that it explains a substantial proportion of the variation in student final grades on the test dataset.

The model produced an average absolute prediction error of approximately 1.19 grade points.

## Final Model Comparison

Three supervised Machine Learning regression algorithms were implemented and evaluated:

1. Linear Regression
2. Decision Tree Regression
3. Random Forest Regression

### Performance Results

| Model | MAE | RMSE | R² Score |
|---|---:|---:|---:|
| Linear Regression | 1.6467 | 2.3784 | 0.7241 |
| Decision Tree | 1.2785 | 2.3412 | 0.7327 |
| Random Forest | 1.1919 | 1.9963 | 0.8056 |

### Conclusion

Among the three evaluated models, Random Forest Regression achieved the best performance, with an MAE of 1.1919, RMSE of 1.9963, and R² score of 0.8056.

The results indicate that Random Forest performed better than Linear Regression and Decision Tree on the selected test dataset.

This project provided practical experience in data preprocessing, exploratory data analysis, supervised learning, regression algorithms, model evaluation, and data visualization.