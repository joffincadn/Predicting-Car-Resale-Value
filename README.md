# Predicting-Car-Resale-Value Using Multiple Linear Regression

## INTRODUCTION

The objective of this project was to analyse and predict the resale value of used cars using Multiple Linear Regression in R.

The project investigated the relationship between vehicle characteristics and resale prices, focusing on three independent variables: vehicle age, mileage, and engine size.

Statistical modelling techniques were applied to understand how these factors influence resale value and to evaluate the explanatory power of the regression model.

The analysis was conducted using R and RStudio as part of the DSCI-6619 Regression Models coursework at Memorial University of Newfoundland.

## DATA OVERVIEW

The analysis used a dataset containing 60 used-car observations obtained from Kaggle.

The dataset included four primary variables:

| Variable | Description | Role |
|---|---|---|
| Age | Age of the vehicle in years | Independent |
| Mileage | Distance travelled in miles | Independent |
| Engine Size | Engine capacity in litres | Independent |
| Resale Value | Resale price of the vehicle | Dependent |

The objective was to examine how vehicle age, mileage, and engine size contribute to variations in used-car resale prices.

## DATA PREPARATION AND EXPLORATORY DATA ANALYSIS

Initial data exploration was performed to understand the structure, distribution, and characteristics of the dataset.

The preparation and exploratory analysis included:

- Examining dataset structure and variable types.
- Checking for missing observations.
- Generating descriptive statistics.
- Using histograms to examine variable distributions.
- Applying boxplots to identify potential outliers.
- Creating scatterplots to investigate relationships between predictors and resale value.
- Computing a correlation matrix to examine relationships among variables.

The exploratory analysis helped identify patterns and provided an initial understanding of how vehicle characteristics relate to resale prices.

## STATISTICAL MODELLING APPROACH

### Multiple Linear Regression

Multiple Linear Regression was used to model the relationship between resale value and the three explanatory variables.

The regression model was formulated as:

**Resale Value = β₀ + β₁(Age) + β₂(Mileage) + β₃(Engine Size) + ε**

Where:

- β₀ represents the intercept.
- β₁, β₂, and β₃ represent the regression coefficients.
- ε represents the error term.

The model was implemented using R's `lm()` function.

### Regression Coefficient Analysis

The regression coefficients were examined to understand the direction and magnitude of the relationship between each predictor and resale value.

The original model reported the following coefficients:

| Predictor | Coefficient | p-value |
|---|---:|---:|
| Age | -524.40 | 0.000958 |
| Mileage | -0.01659 | 0.225684 |
| Engine Size | -2,116 | 0.042695 |

The results indicated that:

- **Age:** A statistically significant negative relationship with resale value. Each additional year of vehicle age was associated with an estimated decrease of approximately $524.40, holding the other predictors constant.
- **Mileage:** A negative estimated relationship, but it was not statistically significant at the 5% level.
- **Engine Size:** A statistically significant negative coefficient in the fitted model.

## MODEL EVALUATION

The regression model was evaluated using statistical measures to assess its overall fit and explanatory power.

The original analysis reported:

| Evaluation Metric | Result |
|---|---:|
| R-squared | 48.57% |
| Adjusted R-squared | 45.82% |
| F-statistic | 17.63 |
| Residual Standard Error | Approximately $1,757 |

The R-squared value indicated that approximately 48.57% of the observed variation in resale value was explained by the three predictors included in the model.

The adjusted R-squared accounted for the number of explanatory variables relative to the sample size.

The overall F-test was used to assess whether the regression model provided explanatory value beyond an intercept-only model.

## REGRESSION DIAGNOSTICS AND ASSUMPTION TESTING

Regression diagnostics were performed to evaluate the assumptions underlying Multiple Linear Regression.

The diagnostic procedures included:

- **Residual Analysis:** Examined residual patterns to assess model fit and linearity.
- **Normal Q-Q Plot:** Evaluated whether the residual distribution was approximately normal.
- **Variance Inflation Factor (VIF):** Assessed multicollinearity among independent variables.
- **Breusch-Pagan Test:** Examined potential heteroscedasticity in the residuals.
- **Durbin-Watson Test:** Investigated potential autocorrelation in the residuals.

The original report's VIF analysis indicated that the predictors had values below 2, suggesting no serious multicollinearity concern.

These diagnostics were used to assess the suitability and limitations of the fitted regression model.

## RESULTS AND FINDINGS

The analysis demonstrated that vehicle characteristics had different relationships with resale value.

The main findings were:

1. Vehicle age was a statistically significant predictor, with older vehicles associated with lower resale values.
2. Engine size had a statistically significant negative coefficient in the fitted model.
3. Mileage showed a negative relationship with resale value, but its coefficient was not statistically significant at the 5% level.
4. The model explained approximately 48.57% of the variation in resale value.
5. Regression diagnostics provided a framework for assessing the assumptions and reliability of the statistical model.

The results suggest that vehicle age was an important factor in explaining resale value within the dataset.

## LIMITATIONS AND FUTURE IMPROVEMENTS

Although the regression model provided useful insights, several limitations were identified.

- The dataset contained only 60 observations.
- Only three explanatory variables were included.
- Other important factors affecting resale prices were not incorporated.
- The model's explanatory power was moderate.

Potential improvements include incorporating additional variables such as:

- Vehicle manufacturer and model.
- Fuel type.
- Transmission type.
- Vehicle condition.
- Accident history.
- Market demand and year of sale.

Including these factors could provide a more comprehensive understanding of used-car pricing and potentially improve predictive performance.

## CONCLUSION

This project demonstrated the application of statistical regression techniques to a real-world vehicle pricing problem.

Using Multiple Linear Regression in R, the analysis examined the relationships between vehicle age, mileage, engine size, and resale value.

The results highlighted vehicle age and engine size as statistically significant predictors in the fitted model, while mileage was not statistically significant at the 5% level.

The project provided practical experience in data preparation, exploratory data analysis, regression modelling, hypothesis testing, coefficient interpretation, and regression diagnostics.

It also demonstrated how statistical analysis can support data-driven decisions in the used-car market.

## TECHNOLOGIES AND TOOLS USED

- **Programming Language:** R
- **Development Environment:** RStudio
- **Statistical Modelling:** Multiple Linear Regression
- **Data Analysis:** Descriptive Statistics, Correlation Analysis
- **Data Visualization:** Histograms, Boxplots, Scatterplots
- **Regression Diagnostics:** VIF, Residual Analysis, Breusch-Pagan Test, Durbin-Watson Test
- **Model Evaluation:** R-squared, Adjusted R-squared, F-test, p-values
