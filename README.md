# dez-homework-3
Module 3 Homework: Data Warehousing &amp; BigQuery

### Create an external table using the Yellow Taxi Trip Records.
```sql
CREATE OR REPLACE EXTERNAL TABLE `zoomcamp.yellow_tripdata_parquet_ext`
OPTIONS (
  format = 'Parquet',
  uris = ['gs://dezoomcamp_hw3_2025_ionut/yellow_tripdata_*.parquet']
);
```

### Create a (regular/materialized) table in BQ using the Yellow Taxi Trip Records (do not partition or cluster this table).
```sql
CREATE OR REPLACE TABLE zoomcamp.yellow_tripdata_parquet
AS
SELECT * FROM zoomcamp.yellow_tripdata_parquet_ext;
```

### Question 1. What is count of records for the 2024 Yellow Taxi Data? 
```sql
SELECT COUNT(*) FROM zoomcamp.yellow_tripdata_parquet;
-- 20332093
```

### Question 2. What is the estimated amount of data that will be read when this query is executed on the External Table and the Table? 
```sql
SELECT DISTINCT PULocationID FROM zoomcamp.yellow_tripdata_parquet_ext; -- This query will process 0 B when run.

SELECT DISTINCT PULocationID FROM zoomcamp.yellow_tripdata_parquet; -- This query will process 155.12 MB when run.
```

### Question 3. Why are the estimated number of Bytes different? 
BigQuery is a columnar database, and it only scans the specific columns requested in the query. Querying two columns (PULocationID, DOLocationID) requires reading more data than querying one column (PULocationID), leading to a higher estimated number of bytes processed.

### Question 4. How many records have a fare_amount of 0? 
```sql
SELECT COUNT(*) FROM zoomcamp.yellow_tripdata_parquet WHERE fare_amount = 0; -- 8333
```

### Question 5. What is the best strategy to make an optimized table in Big Query if your query will always filter based on tpep_dropoff_datetime and order the results by VendorID (Create a new table with this strategy)
```sql
CREATE OR REPLACE TABLE zoomcamp.yellow_tripdata_parquet_optimized
PARTITION BY DATE(tpep_dropoff_datetime)
CLUSTER BY VendorID AS
SELECT * FROM zoomcamp.yellow_tripdata_parquet;
```
Partition by tpep_dropoff_datetime and Cluster on VendorID

### Question 6. Write a query to retrieve the distinct VendorIDs between tpep_dropoff_datetime 2024-03-01 and 2024-03-15 (inclusive). Use the materialized table you created earlier in your from clause and note the estimated bytes. Now change the table in the from clause to the partitioned table you created for question 5 and note the estimated bytes processed. What are these values? 
```sql
SELECT DISTINCT VendorID
FROM zoomcamp.yellow_tripdata_parquet
WHERE tpep_dropoff_datetime BETWEEN '2024-03-01' AND '2024-03-15'; -- This query will process 310.24 MB when run.

SELECT DISTINCT VendorID
FROM zoomcamp.yellow_tripdata_parquet_optimized
WHERE tpep_dropoff_datetime BETWEEN '2024-03-01' AND '2024-03-15'; -- This query will process 26.84 MB when run.
```

### Question 7. Where is the data stored in the External Table you created?
GCP Bucket

### Question 8. It is best practice in Big Query to always cluster your data:
False

### Question 9. Write a `SELECT count(*)` query FROM the materialized table you created. How many bytes does it estimate will be read? Why?
```sql
SELECT COUNT(*)
FROM zoomcamp.yellow_tripdata_parquet;
```