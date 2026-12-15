# Customer Transaction Prediction Using Machine Learning

## Project Overview
This project focuses on predicting whether a customer will make a future transaction using Machine Learning techniques.

The objective is to identify customers who are likely to make a transaction based on their historical data and 200 numerical features.

## Project Objectives
- Analyze customer transaction data.
- Understand patterns and relationships in customer data.
- Perform data preprocessing and exploratory data analysis.
- Build a Machine Learning classification model.
- Predict whether a customer is likely to make a future transaction.

## Dataset Information
- Total Records: 200,000
- Total Columns: 202
- Target Variable: target
- Customer Identifier: ID_code
- Features: var_0 to var_199

### Target Distribution
- Target 0: 179,902 records (89.95%)
- Target 1: 20,098 records (10.05%)

The dataset contains an imbalanced target distribution.

## Technologies Used
- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Machine Learning

## Project Workflow
1. Import required libraries.
2. Load the dataset.
3. Perform data exploration.
4. Check missing values.
5. Analyze target distribution.
6. Perform exploratory data analysis.
7. Split the dataset into training and testing sets.
8. Train the Machine Learning model.
9. Evaluate the model.
10. Make customer transaction predictions.

## Model Training
- Training Records: 160,000
- Testing Records: 40,000
- Total Features: 200

## Prediction
The trained model predicts whether a customer is likely or unlikely to make a future transaction.
- 1: Customer is likely to make a transaction.
- 0: Customer is unlikely to make a transaction.

## Saved Model
The trained model was saved as:
customer_transaction_model.pkl`

## Conclusion
This project demonstrates the application of Machine Learning classification techniques to customer transaction prediction. It helps identify customers who are likely to make future transactions based on their data.



## License
MIT License
