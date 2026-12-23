# Week 2 – House Price Prediction Using Linear Regression

## Objective

To develop a Machine Learning model that predicts house prices based on different property features using Linear Regression.

## Dataset

- **Dataset Name:** Housing.csv
- **Total Records:** 545
- **Total Features (including target):** 13
- **Target Variable:** Price
- **Missing Values:** 0

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Pickle

## Steps Performed

1. Imported required libraries.
2. Loaded and explored the housing dataset.
3. Generated statistical summaries.
4. Checked for missing values.
5. Separated input features and target variable.
6. Encoded categorical features using One-Hot Encoding.
7. Converted features into numeric format.
8. Split the dataset into training and testing sets.
9. Trained the Linear Regression model.
10. Predicted house prices.
11. Evaluated the model using R² Score.
12. Visualized actual vs. predicted prices.
13. Saved the trained model using Pickle.
14. Exported the processed dataset.

## Model Performance

| Metric | Result |
|---|---:|
| Training Records | 436 |
| Testing Records | 109 |
| Train-Test Split | 80:20 |
| R² Score | 0.6529 |

## Key Findings

- The dataset contained no missing values.
- Categorical features were successfully converted into numerical values.
- The Linear Regression model explained approximately 65.29% of the variation in house prices on the test dataset.
- The model can be improved further using advanced regression algorithms.

## Files Generated

- `house_price_model.pkl` – Trained Machine Learning model.
- `Housing_Processed.csv` – Encoded and processed dataset.

## Skills Gained

- Data preprocessing
- Feature encoding
- Linear Regression
- Model training and evaluation
- Data visualization
- Model serialization

## Conclusion

Successfully implemented a House Price Prediction model using Linear Regression and evaluated its performance using the R² Score.
