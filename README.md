
COMPANY EMPLOYEE DATASET - CLEANING SUMMARY

Original dataset:
- Rows: 157
- Columns: 12
- Missing values: 32
- Duplicate records: 7

Cleaning steps performed:
1. Loaded the messy CSV dataset using Pandas.
2. Inspected the dataset using head(), tail(), info(),
   describe(), isnull(), and duplicated().
3. Standardized column names by removing spaces and
   converting them to lowercase.
4. Removed duplicate records using drop_duplicates().
5. Removed unnecessary leading/trailing spaces from text fields.
6. Converted blank text entries into NaN values.
7. Standardized categorical text entries.
8. Converted date-related columns using pd.to_datetime().
9. Converted suitable numeric columns using pd.to_numeric().
10. Filled missing numeric values using median imputation.
11. Filled missing categorical values using mode imputation.
12. Applied forward filling to any remaining missing values.
13. Used dropna() only if missing values remained after
    the other cleaning techniques.
14. Performed a second duplicate check after cleaning.
15. Verified data types, missing values, duplicates, and
    final dataset structure.
16. Compared the dataset before and after cleaning.
17. Exported the cleaned dataset as a CSV file.

Final dataset:
- Rows: 150
- Columns: 12
- Missing values: 0
- Duplicate records: 0


