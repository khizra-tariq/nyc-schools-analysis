## Database Population (Data Cleaning & Upload)

This section focuses on cleaning a real-world SAT dataset and appending it into an existing PostgreSQL database schema.

### Objective
The objective of this task was to evaluate, clean, and integrate NYC SAT score data into a PostgreSQL table using Python.

### Dataset
- Source: NYC SAT Results CSV
- The dataset contained inconsistencies such as:
  - Non-numeric values
  - Percent-formatted strings (e.g. "85%")
  - Invalid SAT scores outside the valid range (200–800)
  - Missing values

### Data Cleaning Steps
- Normalized column headers
- Converted numeric fields using `pd.to_numeric(errors="coerce")`
- Replaced invalid SAT scores (outside 200–800) with `NaN` instead of dropping rows
- Handled duplicates and missing values
- Ensured compatibility with database schema

### Database Integration
- Connected to PostgreSQL using SQLAlchemy
- Created the table if it did not already exist
- Appended cleaned data into the `khizra_sat_scores` table
- Used safe, parameterized inserts

### Tools Used
- Python
- pandas
- NumPy
- PostgreSQL
- SQLAlchemy
- psycopg2
- Jupyter Notebook

### Output
- Cleaned dataset ready for database insertion
- Python-based ETL script/notebook
- Successfully populated PostgreSQL table
