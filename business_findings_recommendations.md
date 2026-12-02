# Business Findings and Recommendations

## 1. Key Business Findings

The analysis of the Global Coffee Health Dataset provides the following findings:

**1. Stress Level and Sleep Duration**

Stress level shows a considerable association with sleep duration. Individuals in the Low Stress category sleep for an average of approximately 7.25 hours, compared with 5.58 hours for Medium Stress and 4.45 hours for High Stress.

**2. Coffee Consumption and Sleep Duration**

Coffee intake has a weak negative relationship with sleep duration overall. The correlation between Coffee_Intake and Sleep_Hours is approximately -0.19. This suggests that higher coffee consumption is associated with slightly lower sleep duration, but the relationship is not strong.

**3. Other Lifestyle Variables**

Age, BMI and Physical Activity Hours show very weak individual correlations with sleep duration in this dataset. Average sleep duration also varies very little across gender and occupation categories.

**4. Regression Model Findings**

Two multiple linear regression models were developed.

- Model 1 included coffee intake, age, BMI, physical activity hours and categorical variables such as stress level, gender and occupation.
- Model 2 added interaction terms between coffee intake and stress level.

Model 1 achieved an R-squared value of approximately 0.6413, while Model 2 achieved approximately 0.6434.

Model 2 performed slightly better, with a lower AIC, BIC, RMSE and MAE. The comparison also indicated that the interaction terms jointly improved model fit.

**5. Important Predictor**

Stress level was an important predictor in both models. Compared with the High Stress reference category, the Low and Medium Stress categories had higher predicted sleep duration, holding other included variables constant.

## 2. Business Recommendations

Based on the analysis, the following recommendations are proposed for a hypothetical coffee business.

### Recommendation 1: Develop Consumer Awareness Initiatives

The business can introduce educational content about balanced coffee consumption, caffeine awareness and healthy daily routines. This can help customers make more informed consumption choices.

### Recommendation 2: Understand Different Consumer Lifestyle Groups

The business can explore customer segmentation using lifestyle characteristics such as coffee intake and stress levels. This may help in developing more relevant consumer surveys, awareness campaigns and engagement initiatives.

### Recommendation 3: Conduct Further Consumer Research

The business should collect real customer data covering coffee purchasing behaviour, consumption frequency, preferred products and lifestyle characteristics. This would help validate the patterns observed in the current dataset and support more reliable business decisions.

## 3. Business Relevance

The findings can help a coffee business understand how consumption habits and lifestyle characteristics are associated with sleep duration.

Although the current analysis does not contain actual sales or customer transaction data, it provides a starting point for understanding consumer lifestyle patterns. The business can use these findings to identify areas for further customer research and responsible marketing initiatives.

## 4. Limitations of the Analysis

1. **Synthetic Dataset:** The dataset contains simulated observations and does not represent verified real-world consumer behaviour.
2. **No Sales Information:** The dataset does not include revenue, purchases, product preferences or customer retention information.
3. **Association Does Not Mean Causation:** Regression and correlation results identify statistical relationships but cannot establish cause-and-effect relationships.
4. **Limited Variables:** Other factors affecting sleep duration may not be included in the dataset.
5. **Model Limitations:** The regression models explain approximately 64% of the variation in sleep duration. Other unexplained factors may also influence the outcome.

## 5. Overall Conclusion

The analysis indicates that stress level has a considerable association with sleep duration, while coffee intake has a comparatively weak negative relationship with sleep duration.

The interaction regression model provides a slightly better fit than the model without interaction terms. However, the results should be interpreted carefully because the dataset is synthetic.

For a coffee business, the most useful next step would be to collect actual customer and consumption data to validate these findings and develop evidence-based consumer strategies.
