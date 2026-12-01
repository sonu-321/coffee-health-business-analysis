Initial Data Quality Assessment

1. Missing Value Analysis

The dataset contains 10,000 records and 16 columns.

After checking missing values in Python, the following results were observed:

The Health_Issues column contains 5,941 missing values.

The remaining 15 columns have no missing values.

Total missing values across the dataset: 5,941.

2. Duplicate Analysis

Duplicate rows: 0

Duplicate IDs: 0

This indicates that no duplicate records or repeated IDs were found during the initial check.

3. Initial Observations

The main data quality concern is the missing information in the Health_Issues column. Since the reason for these missing values is not yet confirmed, they will not automatically be treated as "No Health Issues".

4. Initial Cleaning Decision

No rows will be deleted at this stage.

Missing values in Health_Issues will be retained until their meaning is investigated.

No duplicate removal is required because no duplicates were found.

Further checks will be performed before finalising the dataset for analysis.

5. Tools Used

Python, Pandas and Google Colab.
