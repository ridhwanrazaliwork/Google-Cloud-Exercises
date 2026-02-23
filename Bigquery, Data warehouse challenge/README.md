---
type: Notes
title: Bigquery, Data warehouse challenge
tags: []
---

🛠️ Step-by-Step Implementation
Task 1: Create Partitioned Policy Tracker Table
First, create the dataset (if not already present), then run the query to create a partitioned table with an expiration date and filtered results.

Create Dataset: Use the BigQuery console to create a dataset named covid.

Execute SQL:

```sql
CREATE OR REPLACE TABLE `covid.oxford_policy_tracker`
PARTITION BY date
OPTIONS(
partition_expiration_days = 2175,
description = "Partitioned Oxford Policy Tracker table"
) AS
SELECT
*
FROM
`bigquery-public-data.covid19_govt_response.oxford_policy_tracker`
WHERE
alpha_3_code NOT IN ('GBR', 'BRA', 'CAN', 'USA');
```

<div align="center">

![image](../Images/Media/image.png)

</div>


### Task 2: Create Country Area Data Table
This step clones the schema and data from the Census Bureau public dataset into your local covid_data dataset.

Execute SQL:

```sql
CREATE OR REPLACE TABLE `covid_data.country_area_data` AS
SELECT
*
FROM
`bigquery-public-data.census_bureau_international.country_names_area`;
```

### Task 3: Create Mobility Record Data Table
Similar to Task 2, we are pulling specific mobility reports into our project.

Execute SQL:

```sql
CREATE OR REPLACE TABLE `covid_data.mobility_data` AS
SELECT
*
FROM
`bigquery-public-data.covid19_google_mobility.mobility_report`;
```

#### Task 4: Data Cleaning (Removing Nulls)
Finally, we clean the oxford_policy_tracker_by_countries table (ensure this table exists in your dataset) by removing rows where essential geographical or population data is missing.

Execute SQL:

```sql
-- Remove null population records
DELETE FROM `covid_data.oxford_policy_tracker_by_countries`
WHERE population IS NULL;

-- Remove null country area records
DELETE FROM `covid_data.oxford_policy_tracker_by_countries`
WHERE country_area IS NULL;
```

