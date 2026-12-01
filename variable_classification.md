# Dataset Variable Classification

## 1. Numerical Variables

The following variables represent measurable quantities and can be used for numerical analysis:

- Age
- Coffee_Intake
- Caffeine_mg
- Sleep_Hours
- BMI
- Heart_Rate
- Physical_Activity_Hours

## 2. Categorical Variables

These variables represent groups or categories.

**Nominal variables:**
- Gender
- Country
- Occupation
- Health_Issues

**Ordinal variables:**
- Stress_Level: Low, Medium, High
- Sleep_Quality: Good, Fair, Excellent, Poor

These categories have an order, although the difference between category levels cannot be assumed to be equal.

## 3. Identifier Variable

- ID

ID uniquely identifies records and will not be used as a numerical predictor in the regression analysis.

## 4. Binary Categorical Variables

The following variables are stored in numeric format but contain only two distinct values:

- Smoking: 0 and 1
- Alcohol_Consumption: 0 and 1

These will be treated as binary categorical variables rather than continuous numerical measurements. Their exact meanings will be confirmed from the dataset documentation before interpretation.

## 5. Importance for Analysis

Variable classification helps in selecting appropriate statistical methods.

Numerical variables will be analysed using measures such as mean, median and standard deviation. Categorical variables will be examined using frequency counts and proportions. Ordinal variables will be interpreted according to their category order.

## 6. Tool Used

Python and Pandas in Google Colab.
