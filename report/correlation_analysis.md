## Correlation Analysis

Correlation analysis was performed to examine the relationships between the numerical variables and identify possible multicollinearity before regression modelling.

Pearson correlation coefficients were calculated using the Pandas `.corr()` function.

### 1. Relationship between Coffee Intake and Caffeine

The correlation coefficient between Coffee_Intake and Caffeine_mg was found to be **0.9998**, indicating an almost perfect positive linear relationship.

This suggests that both variables contain nearly identical linear information in this dataset.

Therefore, Coffee_Intake has been selected as the primary coffee-consumption predictor for the planned regression model, while Caffeine_mg will be excluded from the same initial model to avoid potential multicollinearity. Caffeine_mg can still be examined separately during exploratory analysis.

### 2. Correlation with Sleep Duration

| Variable | Correlation with Sleep_Hours |
|---|---:|
| Coffee_Intake | -0.1903 |
| Caffeine_mg | -0.1905 |
| Age | 0.0050 |
| BMI | 0.0085 |
| Heart_Rate | -0.0362 |
| Physical_Activity_Hours | -0.0112 |

### 3. Interpretation

Coffee_Intake has a weak negative correlation with Sleep_Hours (-0.1903). This indicates that higher coffee intake tends to be associated with slightly lower sleep duration in the dataset.

Caffeine_mg shows a similar negative correlation (-0.1905), which is consistent with its extremely strong relationship with Coffee_Intake.

The other numerical variables have correlations close to zero, indicating very weak linear relationships with sleep duration when considered individually.

### 4. Decision for Regression

Coffee_Intake will be retained as the primary coffee-consumption variable. Caffeine_mg will not be included alongside it in the initial regression model because their correlation is approximately 1.

The relationship between coffee intake and stress level will also be investigated through an interaction term in the second regression model.

Correlation analysis only identifies statistical associations. It does not establish cause-and-effect relationships.
