# Descriptive Statistical Analysis

## 1. Numerical Descriptive Statistics

Descriptive statistics were calculated for seven numerical measurement variables using Python Pandas.

| Variable | Mean | Median | Mode | Standard Deviation |
|---|---:|---:|---:|---:|
| Age | 34.95 | 34.00 | 18.0 | 11.16 |
| Coffee_Intake | 2.51 | 2.50 | 0.0 | 1.45 |
| Caffeine_mg | 238.41 | 235.40 | 0.0 | 137.75 |
| Sleep_Hours | 6.64 | 6.60 | 6.7 | 1.22 |
| BMI | 23.99 | 24.00 | 15.0 | 3.91 |
| Heart_Rate | 70.62 | 71.00 | 70.0 | 9.82 |
| Physical_Activity_Hours | 7.49 | 7.50 | 8.4 | 4.32 |

The average sleep duration is approximately 6.64 hours, while average coffee intake is approximately 2.51 units.

The mean and median values are relatively close for most variables. However, further distribution and outlier analysis is required before drawing conclusions.

## 2. Categorical Descriptive Statistics

Frequency counts and percentages were calculated for categorical variables.

### Gender

- Female: 5,001 (50.01%)
- Male: 4,773 (47.73%)
- Other: 226 (2.26%)

The gender distribution is fairly balanced.

### Country

The dataset includes 20 countries. Canada has the highest number of records (543), while the USA has the lowest (448). The country distribution is relatively even.

### Sleep Quality

- Good: 5,637 (56.37%)
- Fair: 2,050 (20.50%)
- Excellent: 1,352 (13.52%)
- Poor: 961 (9.61%)

Good is the most frequently recorded sleep quality category.

### Stress Level

- Low: 6,989 (69.89%)
- Medium: 2,050 (20.50%)
- High: 961 (9.61%)

Most records belong to the low-stress category.

### Health Issues

- Missing: 5,941 (59.41%)
- Mild: 3,579 (35.79%)
- Moderate: 463 (4.63%)
- Severe: 17 (0.17%)

A significant proportion of health issue information is missing. These missing values have not been assumed to represent the absence of health issues.

### Occupation

- Office: 2,073 (20.73%)
- Other: 2,038 (20.38%)
- Student: 1,968 (19.68%)
- Healthcare: 1,964 (19.64%)
- Service: 1,957 (19.57%)

The occupation categories have a relatively balanced distribution.

### Smoking

- Code 0: 7,996 (79.96%)
- Code 1: 2,004 (20.04%)

### Alcohol Consumption

- Code 0: 6,993 (69.93%)
- Code 1: 3,007 (30.07%)

The exact meanings of the binary codes will be confirmed from the dataset documentation before interpretation.

## 3. Initial Business Observations

The descriptive analysis provides an overview of coffee consumption, sleep patterns and lifestyle characteristics in the dataset.

Average sleep duration is approximately 6.64 hours. Most records belong to the low-stress and good-sleep-quality categories.

These are initial observations only. Further exploratory analysis and regression modelling will be required to investigate relationships between coffee consumption, lifestyle factors and sleep duration.

## 4. Tools Used

- Python
- Pandas
- NumPy
- Google Colab

## 5. Limitations

The dataset is synthetic. Its findings cannot automatically be generalised to real-world coffee consumers. Missing information in the Health_Issues column and the meaning of binary codes also require attention.
