# Solving-Data-Validation-issues-of-ETL-Migration-using-ICEDQ
Automating a suite to solve data quality issues in ETL Migration with ICEDQ

**Introduction:**
Data Migration often faces challenges like Data Mismatches, missing records and ** transformations
Manual Validation is time-consuming and error-prone, especially for large scale ETL processes. 

This case study demonstrates how ICEDQ can be used to automate data validation, reduce risk and ensure data quality during ETL migration.


**Problem Statement:**
- Data inconsistencies during ETL migration
- Manual testing is slow and prone to human errors
- High risk of incorrect or incomplete data impacting downstream systems

**Why ICEDQ?**  

Although my company used Informatica PowerCentre to build ETL Pipelines and implement transformation logics, it could only perform basic sanity checks like row counts and data volume. It cannot be used as a testing platform to validate data accuracy, completeness or business rules across large datasets.

To ensure reliable and automated data validation, we chose ICEDQ because it:
- Supports row level and column level validations
- Can run business logic checks
- Integrates with existing ETL workflows
- Generates audit-ready validation reports and email notifcations

**My Approach/What I did:**
1. Configured the data bases to the ICEDQ Tool via its 'Administrator' section, that helps with configurations and credentials setup
2. Created 'rules' on IECDQ under 'Audit' section - this stands as official test runs for the data tables chosen for testing
3. Highlighted key fields that are business -critical and eventually created end-to-end data validation for an entire load for every data table loaded
4. Used reconciliation checks that performs row count checks, column level checks on datatypes, formats, length, transformations, duplicates and junk data insertion, if any. Also added business logic validations for totals, aggregation and references using 'Expressions' and 'SQL Editor'
5. Then created regression packs for sequential end-to-end testing for each module/layer of loads, maintaining modularity in the system.
6. Scheduled Independent Test runs using ICEDQ Scheduler to run at set intervals and logged reports for the Regression pack runs under the 'Logs' section.
7. Configured the scheduler to notify the selected users about the Test run status and details via email notifications that contained links to view the rules, export excel sheet that contained data errors identified for further corrections or defect identification.

**Results:**
- Reduced manual validation effort drastically from 50 minutes to 120 hours per ETL run to 20 seconds to 500 seconds per scheduled regression run
- Detected and fixed 100 to 10,000 data mismatches before production
- Improved confidence in migration quality and auditability

**Tools Used:**
- ICEDQ
- Informatica Powercentre - used as reference to build test runs on ICEDQ

**Technical Implementation:**
- Groovy expressions for column level validations, transfromations and junk/null pointers.
- SQL to help validate the datatypes, formats and filter criteria

## **Example: Source to target Validation Workflow**

This is a simplified example demonstrating how data was validated between the 2 database layers say, pre-stage to Stage where pre-stage layer acts as a source data and stage layer acts as the Target data:

### 1. Fetching Source and Target data
Source (Pre-stage) SQL:
```sql
SELECT * FROM source_table WHERE load_status = 'L'
AND master_key IS NOT NULL
AND delete_flag != '0'
AND updated_timestamp IN (SELECT MAX(updated_timestamp) FROM source_table s2 WHERE s2.master_key= source_table.master_key);
```

Target (Stage) SQL:
```sql
SELECT * FROM target_table t WHERE load_status = 'L'
AND source_system = 'SRC1'
AND code_lookup IN (SELECT code FROM lookup_table);
```

Both queries fetch only the records relevant for the ETL run, applying filters like nulls, deletion flags, latest updated records and master key uniqueness.

### 2. Creating Unique Identifiers:

A join is then applied on the master key column and/or additional columns that can serve as unique identifiers to match rows 1-to-1 between Source and Target.
This ensures that each source record has a corresponding target record for validation

### 3. Handling column Differences and Business Logic:

Columns may differ in name, data types and derived logic.
Example transformation in Informatica may say:

- Source column 1,2,3 needs to be aggregated and be equal to target column A with 5 preceding zeroes, while also making sure of the condition, that target column A is 0 if source column 1 is null or blank. Both source and target as integers
- Source column 4 which is in VARCHAR type, equals to a Numeric type Target column B; but if source column 4 has 4040404 in it, Target column B is defaulted to 9999.

Groovy expressions for the above example transformations:

ICEDQ Expression1: Column_A validation
```groovy
S.column_1 == null ? T.column_A == '0' :
S.column_1 == '' ? T.column_A == '0' :
(S.column_1 + S.column_2 + S.column_3).leftPad(5,'0') == T.column_A
```

ICEDQ Expression2: Column_B validation
```groovy
S.column_4 == null ? T.column_B == null :
S.column_4 == '' ? T.column_B == null :
S.column_4.contains('4040404') ? T.column_B == 9999 :
(S.column_4).toInteger() == T.column_B
```

This is how expressions are written for each column validation that covers business logics, format and data type transformations. Once done, the rules are saved and the execution is done for the given rule.
The tool performs SQL Queries to fetch source and target data and then the expressions perform validation 1-to-1 based on the unique joins provided.
Once completed, the log is then generated for each run highlighting:
- The run details (Date, time of the run, data bases used, time taken to run, status)
- Number of rows passed
- Number of rows that failed
- Error details for quick investigation

This approach made column-level business rules validation possible at large scale, which would have been impossible manually given millions of rows and multiple tables per regression pack. 

Overall, this approach ensured **accurate, timely and scalable ETL data validation** , demonstrating the value of integrating ICEDQ into ETL Workflows
