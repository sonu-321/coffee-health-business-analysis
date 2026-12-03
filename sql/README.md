1. Introduction
SQL analysis was performed using DB Browser for SQLite on the Global Coffee Health Dataset. The purpose of this stage was to practise database querying and extract relevant information related to coffee consumption, sleep duration, stress levels and consumer characteristics.
The imported dataset was stored in a SQLite database named coffee_health.db. The main table used for analysis was coffee_health. Two additional tables, consumer_profile and coffee_lifestyle, were created using existing columns from the original dataset to demonstrate SQL JOIN operations.
2. SQL Queries and Concepts Used
The following SQL concepts were applied during the analysis:
Data Retrieval and Filtering
The SELECT statement was used to retrieve selected columns and records from the dataset. The LIMIT clause was used to display a limited number of records.
Filtering conditions were applied using WHERE, AND, OR, IN, BETWEEN and LIKE. These conditions helped extract records based on coffee intake, stress levels, age groups, gender and occupation.
The ORDER BY clause was used to arrange records in ascending or descending order.
Aggregate Analysis
Aggregate functions such as COUNT(), AVG(), MIN(), MAX() and SUM() were used to summarise the dataset.
The GROUP BY clause was applied to group records according to stress levels. Average coffee intake and sleep duration were compared across stress categories.
The HAVING clause was used to filter grouped results based on average sleep duration.
Missing Value Handling
Missing values in the Health_Issues column were examined using IS NULL.
The COALESCE() function was used to replace missing health information with the label “Not Reported” for summary purposes. This ensured that missing values were not incorrectly interpreted as individuals having no health issues.
JOIN Operations
Two related tables were created:
•	consumer_profile: Contains ID, age, gender, country and occupation.
•	coffee_lifestyle: Contains ID, coffee intake, sleep hours, stress level, BMI and health issues.
The common ID field was used to combine the tables.
An INNER JOIN was used to retrieve records having matching IDs in both tables. A LEFT JOIN was used to retain all records from the consumer profile table while including matching lifestyle information where available.
3. Business Questions Addressed
The SQL analysis focused on the following business questions:
1.	How do average coffee consumption and sleep duration differ across stress levels?
2.	What is the average sleep duration among individuals with medium and high stress levels?
3.	What are the coffee consumption patterns of individuals reporting high stress?
4.	How can demographic and lifestyle information be combined for consumer-level analysis?
5.	How much health information is missing in the dataset?
These questions support the main business problem of understanding the association between coffee consumption, lifestyle characteristics, stress and sleep duration.
4. Key Observations
The SQL queries provided a structured way to retrieve and summarise information from the dataset.
•	Stress-level groups were compared using aggregate functions.
•	Individuals with high or medium stress levels were selected for focused analysis.
•	Missing health information was identified and handled separately.
•	Demographic and lifestyle records were combined using JOIN operations.
•	SQL filtering and grouping provided an alternative way to examine patterns already explored through Python analysis.
The SQL analysis was complementary to the Python analysis and was not intended to repeat the complete exploratory data analysis or regression modelling.
5. Conclusion
SQLite was used to practise data retrieval, filtering, aggregation, missing-value handling and JOIN operations on the coffee health dataset. The analysis helped answer selected business questions related to coffee consumption, stress levels and sleep duration.
The SQL stage strengthened the database querying component of the project and demonstrated how structured data can be extracted for business analysis.
The dataset is synthetic; therefore, the findings should be interpreted as patterns within the dataset rather than actual consumer health statistics.

