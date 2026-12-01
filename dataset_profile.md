# Dataset Profile

## 1. Dataset Overview

The project uses the **Global Coffee Health Dataset**, obtained from Kaggle.

Dataset link: https://www.kaggle.com/datasets/uom190346a/global-coffee-health-dataset

The dataset contains 10,000 records and 16 columns. It includes information about individuals' coffee consumption, demographic characteristics, lifestyle habits and health-related indicators.

## 2. Dataset Structure

The dataset contains the following variables:

| Variable | Description |
|---|---|
| ID | Unique record identifier |
| Age | Age of the individual |
| Gender | Gender category |
| Country | Country of the individual |
| Coffee_Intake | Amount of coffee consumed |
| Caffeine_mg | Caffeine intake in milligrams |
| Sleep_Hours | Number of hours slept |
| Sleep_Quality | Reported sleep quality |
| BMI | Body Mass Index |
| Heart_Rate | Heart rate |
| Stress_Level | Reported stress level |
| Physical_Activity_Hours | Hours of physical activity |
| Health_Issues | Reported health issues |
| Occupation | Occupation category |
| Smoking | Smoking indicator |
| Alcohol_Consumption | Alcohol consumption indicator |

## 3. Relevance to the Business Problem

The dataset is relevant because it contains information about coffee consumption and lifestyle factors that may be associated with sleep duration.

For this project, **Sleep_Hours** will be the dependent variable. Coffee intake, caffeine intake, age, BMI, physical activity and selected categorical variables will be considered as potential independent variables.

The analysis will examine whether the relationship between coffee consumption and sleep duration differs across stress levels.

## 4. Initial Data Quality Observations

The initial inspection identified:

- Total records: 10,000
- Total columns: 16
- Duplicate records: 0
- Missing values: 5,941 in the `Health_Issues` column
- Other columns: No missing values identified in the initial inspection

The missing values in `Health_Issues` will be investigated before deciding how to handle them. They will not automatically be treated as meaning that an individual has no health issues.

## 5. Dataset Limitation

The dataset is synthetic. Therefore, the findings will describe patterns within the available dataset and should not be treated as proof of actual health effects or as representative of all coffee consumers worldwide.
