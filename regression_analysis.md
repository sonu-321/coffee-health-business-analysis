# Regression Analysis

## 1. Objective

Multiple Linear Regression was used to examine how coffee consumption and lifestyle factors are associated with individuals' sleep duration.

The dependent variable was `Sleep_Hours`. The independent variables included Coffee_Intake, Age, BMI, Physical_Activity_Hours, Stress_Level, Gender and Occupation.

Two regression models were developed to understand the relationship, with and without interaction terms.

## 2. Model 1: Multiple Linear Regression Without Interaction

The first model examined the individual associations between the selected predictors and sleep duration without including interaction terms.

### Model Results

- R-squared: 0.6413
- Adjusted R-squared: 0.6409
- F-statistic: 1487.99
- Model significance p-value: Below 0.001

The model explains approximately 64.13% of the variation in sleep hours.

### Important Findings

**Coffee Intake:** The coefficient was -0.0602, with a p-value below 0.001. This indicates a statistically significant negative association with sleep duration.

**Stress Level:** Compared with the High-stress reference category, the Low-stress group had approximately 2.76 additional sleep hours, while the Medium-stress group had approximately 1.11 additional sleep hours. Both differences were statistically significant.

**Gender:** The gender coefficients were not statistically significant.

**Occupation:** Differences across occupation categories were not statistically significant at the 5% level.

**Age, BMI and Physical Activity:** These variables did not show statistically significant associations with sleep hours in this model.

## 3. Model 2: Multiple Linear Regression With Interaction

The second model included an interaction between Coffee_Intake and Stress_Level.

The purpose was to investigate whether the association between coffee intake and sleep duration changes across different stress categories.

### Model Results

- R-squared: 0.6434
- Adjusted R-squared: 0.6429
- F-statistic: 1286.92
- Model significance p-value: Below 0.001

The model explains approximately 64.34% of the variation in sleep hours.

### Important Findings

**Coffee Intake:** The main coefficient was 0.0074, with a p-value of 0.637. It represents the estimated coffee-intake slope for the High-stress reference group.

**Coffee Intake × Low Stress:** The interaction coefficient was -0.0941, with a p-value below 0.001. This interaction was statistically significant.

**Coffee Intake × Medium Stress:** The interaction coefficient was -0.0155, with a p-value of 0.421. This interaction was not statistically significant.

The estimated coffee-intake slopes were:

- High stress: 0.0074
- Low stress: -0.0867
- Medium stress: -0.0081

These results suggest that the association between coffee intake and sleep duration differs significantly between the Low- and High-stress groups.

## 4. Comparison of Both Regression Models

| Measure | Model 1 | Model 2 |
|---|---:|---:|
| R-squared | 0.6413 | 0.6434 |
| Adjusted R-squared | 0.6409 | 0.6429 |
| AIC | 22161.52 | 22106.57 |
| BIC | 22255.25 | 22214.72 |
| RMSE | 0.7319 | 0.7297 |
| MAE | 0.5644 | 0.5620 |

Model 2 performs slightly better than Model 1. It has higher R-squared and adjusted R-squared values, while its AIC, BIC, RMSE and MAE values are lower.

### Nested Model Comparison

An ANOVA comparison of the two nested models produced:

- F-statistic: 29.5177
- p-value: 1.653387 × 10⁻¹³

The very small p-value indicates that adding the interaction terms significantly improves the model compared with Model 1.

Therefore, Model 2 was selected as the preferred model for further interpretation.

## 5. Regression Diagnostics

Residual diagnostic plots were examined for Model 2.

### Residuals vs Fitted Values

The residuals are distributed on both sides of the zero reference line. However, the spread is noticeably larger in the higher fitted-value range. This suggests possible heteroscedasticity, meaning that the variance of errors may not remain constant.

### Normal Q-Q Plot

The points approximately follow the diagonal reference line in the middle section but deviate noticeably at both tails. This indicates that the residuals are not perfectly normally distributed.

### Overall Diagnostic Conclusion

The diagnostic plots suggest that the model does not fully satisfy the assumptions of constant error variance and normally distributed residuals. These limitations should be considered while interpreting the model's statistical results and predictions.

## 6. Overall Regression Conclusion

The regression analysis indicates that stress level and coffee intake are important variables associated with sleep duration in the synthetic dataset.

Model 2 provides a slightly better fit than Model 1, and the interaction analysis suggests that the coffee-intake and sleep-duration association varies across stress categories.

However, the dataset is synthetic, and the findings do not establish real-world health effects or causal relationships. The model should be treated as an analytical exercise for understanding consumer patterns rather than as evidence of actual population behaviour.
