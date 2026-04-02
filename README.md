# Experiment 13: Data Preprocessing and Handling Missing Values

**Author:** Ronit Mehta  
**PRN:** 25070123094  

---

## AIM
To Perform preprocessing on a dataset and dealing with missing values

---

## Theory & Command Reference

Real-world datasets are rarely perfect. They often contain missing values (`NaN`), inconsistent formatting, and incorrect data types. Data preprocessing is the crucial step of cleaning this data before feeding it into any analytical or machine learning model.

### 1. Identifying Missing Data
Pandas represents missing data as `NaN` (Not a Number).
* `df.isna()` or `df.isnull()`: Returns a boolean DataFrame of the same size, where `True` indicates a missing value.
* `df.isna().sum()`: Counts the total number of missing values in each column.
* `df.isna().sum(axis=1)`: Counts the total number of missing values in each row.

### 2. Removing Missing Data
Sometimes, the best approach is to drop records with missing information entirely.
* `df.dropna()`: Drops any row that contains at least one missing value.
* `df.dropna(axis=1)`: Drops any column that contains at least one missing value.

### 3. Imputing (Filling) Missing Data
Instead of losing data by dropping rows, we can fill missing values using various strategies.
* `df.fillna(value="DEFAULT")`: Replaces all `NaN` values with a specific constant (e.g., a string or `0`).
* `df.fillna(df.mean())`: Replaces missing numerical values with the mean (average) of their respective columns.
* `df['Column'].fillna(df['Column'].median(), inplace=True)`: Replaces missing values in a specific column with its median, applying the change directly to the original DataFrame.

### 4. Data Type Conversion & Replacement
Data might be imported as the wrong type (e.g., numbers stored as strings) or use non-standard missing value placeholders (like a hyphen `-`).
* `df.replace("-", np.nan, inplace=True)`: Scans the DataFrame and replaces specific placeholder characters with actual NumPy `NaN` values so Pandas can recognize them as missing.
* `pd.to_numeric(df['Column'], errors='coerce')`: Forces a column to convert to a numeric data type. The `errors='coerce'` argument ensures that any non-convertible text is turned into `NaN`.

### 5. Text & Date Standardization
Inconsistent capitalization and varied date formats cause major issues in data analysis.
* `df['Column'].str.upper()`: Converts all string entries in a column to uppercase (e.g., standardizing "cse" and "CSE").
* `pd.to_datetime(df['Column'], format="mixed", dayfirst=True)`: Intelligently parses mixed date formats (e.g., "01-06-2023" and "10/06/23") and standardizes them into a uniform Pandas datetime object (`YYYY-MM-DD`).

---


## Conclusion
In this experiment, essential data preprocessing techniques were executed using the Pandas library. We learned how to systematically deal with dirty data. First, we identified missing values and explored ways to drop them. Then, we applied more advanced imputation techniques, replacing `NaN`s with statistical measures like the mean and median. Finally, we cleaned a messy synthetic dataset by replacing invalid string placeholders, forcing numeric conversions, standardizing categorical text to uppercase, and parsing mixed date formats. These steps are foundational for ensuring data integrity prior to advanced analysis.
