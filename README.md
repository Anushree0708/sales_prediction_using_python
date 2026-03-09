# Advertising Sales Prediction

## Project Overview
This project aims to build a linear regression model to predict sales based on advertising spending across different media channels: TV, Radio, and Newspaper. The goal is to understand the impact of each advertising medium on sales and to provide a predictive tool for marketing strategies.

## Dataset
The dataset used for this project is `Advertising.csv`, which contains information on advertising budgets for TV, radio, and newspaper, along with corresponding sales figures. The dataset has the following columns:
- `TV`: Advertising budget spent on TV for a given product in a specific market (in thousands of dollars).
- `Radio`: Advertising budget spent on Radio for a given product in a specific market (in thousands of dollars).
- `Newspaper`: Advertising budget spent on Newspaper for a given product in a specific market (in thousands of dollars).
- `Sales`: Sales of a single product in a given market (in thousands of units).

## Methodology
The project follows a standard machine learning workflow:

1.  **Data Loading and Initial Exploration**: The `Advertising.csv` file was loaded into a pandas DataFrame. Initial checks included displaying the head, checking data types (`.info()`), identifying missing values (`.isnull().sum()`), and generating descriptive statistics (`.describe()`).
2.  **Data Cleaning**: The 'Unnamed: 0' column, which appeared to be an index column, was dropped as it provided no analytical value.
3.  **Exploratory Data Analysis (EDA)**:
    *   **Pairplot**: Visualized relationships between all variables using `seaborn.pairplot` to identify initial trends and distributions.
    *   **Correlation Matrix**: A heatmap using `seaborn.heatmap` displayed the correlation coefficients between all features, highlighting strong linear relationships.
    *   **Regression Plots**: Individual `seaborn.regplot` plots were generated to visualize the relationship between each advertising channel (TV, Radio, Newspaper) and Sales, including a linear regression line.
4.  **Model Building**: A Linear Regression model from `scikit-learn` was used for prediction. The data was split into training (80%) and testing (20%) sets.
5.  **Model Evaluation**: The model's performance was evaluated using:
    *   **Mean Squared Error (MSE)**: Measures the average squared difference between the estimated values and the actual value.
    *   **R-squared (R2) Score**: Represents the proportion of variance in the dependent variable that can be predicted from the independent variables.
    *   **Actual vs. Predicted Plot**: A scatter plot comparing actual sales with predicted sales to visually assess model accuracy.
    *   **Residual Distribution**: A histogram of residuals (actual - predicted) was plotted to check for normality and homoscedasticity.
6.  **Scenario Analysis**: The trained model was used to predict sales for two hypothetical advertising scenarios to demonstrate its practical application.

## Key Findings
*   **Strongest Correlation**: TV advertising shows the strongest positive correlation with sales, followed by Radio.
*   **Weakest Correlation**: Newspaper advertising has a weaker positive correlation with sales compared to TV and Radio.
*   **Model Performance**: The Linear Regression model achieved an R2 score of approximately 0.899 on the test set, indicating that about 89.9% of the variance in sales can be explained by the advertising spend on TV, Radio, and Newspaper. The Mean Squared Error (MSE) was approximately 3.17.
*   **Scenario Predictions**: The model can effectively predict sales for new advertising budget allocations.

## Technologies Used
*   Python 3
*   pandas
*   numpy
*   matplotlib
*   seaborn
*   scikit-learn

