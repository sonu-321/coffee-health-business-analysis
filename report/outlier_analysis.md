## Outlier Detection Using the IQR Method

The Interquartile Range (IQR) method was used to identify potential outliers in six numerical variables: Coffee_Intake, Caffeine_mg, Sleep_Hours, Age, BMI and Physical_Activity_Hours.

The IQR was calculated as the difference between the third quartile (Q3) and first quartile (Q1). The lower and upper limits were calculated using:

- Lower limit = Q1 − 1.5 × IQR
- Upper limit = Q3 + 1.5 × IQR

### Results

| Variable | Potential outliers |
|---|---:|
| Coffee_Intake | 39 |
| Caffeine_mg | 39 |
| Sleep_Hours | 26 |
| Age | 25 |
| BMI | 40 |
| Physical_Activity_Hours | 0 |

Further inspection showed that the flagged values were within plausible ranges in the dataset. For example, coffee intake ranged from 6.6 to 8.2, sleep duration ranged from 3.0 to 3.2 hours among the flagged observations, and age ranged from 69 to 80 years.

### Treatment Decision

The identified observations were retained and not deleted or modified. The IQR method identifies statistically unusual observations, but it does not automatically indicate incorrect data.

Removing these observations without evidence could result in loss of useful information and affect the analysis.

Therefore, the original values have been retained for further analysis. The potential outliers will be considered while interpreting the results of exploratory data analysis and regression.

No IQR outliers were identified in Physical_Activity_Hours.

**Note:** Negative lower boundaries produced by the IQR calculation are mathematical limits and do not indicate that negative coffee intake, caffeine or physical activity values exist in the dataset.
