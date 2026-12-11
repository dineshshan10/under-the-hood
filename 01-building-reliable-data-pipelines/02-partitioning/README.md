# Episode 02 · Partitioning

In Episode 01, we defined what a row represents. Now decide how those rows should be organized for reads and repairs.

Start with the [shared TPC-H setup](../00-setup/README.md). Use scale factor `0.01` and reopen the same DuckDB database.

![Partitioning diagram: choose the partition key, then the granularity](partitioning.png)

## Understand

**Partitioning**

- Organizes rows into groups based on a partition key.
- In a Hive-style Parquet layout, each key value maps to a directory containing one or more files.
- Partition pruning lets the engine skip directories that cannot match a filter.

**Choose the key**

| Key | Useful for |
|---|---|
| Order date | Sales reporting and business-period corrections |
| Arrival date | Inspecting incoming batches |
| Order ID | Point lookups in some systems, but often too many directories for Parquet |

An order placed on Monday may arrive on Wednesday. Both dates are valid, but they answer different questions.

**Choose the granularity**

- Daily partitions allow finer targeting.
- Monthly partitions group more data together.
- Too many small partitions increase file and metadata overhead.
- Partitioning does not change the grain or guarantee faster queries.

## Explore

### 1. Build two layouts

Run in DuckDB from a working directory with no existing files named `uth_orders_flat.parquet` or directories named `uth_orders_monthly` and `uth_orders_daily`.

For a repeat run, use a fresh working directory and reopen the existing database using its absolute path. The original TPC-H tables remain unchanged.

```sql
CREATE OR REPLACE TEMP VIEW partition_orders AS
SELECT
    o_orderkey,
    o_orderdate,
    o_totalprice,
    year(o_orderdate) * 100 + month(o_orderdate) AS order_month
FROM orders;

COPY partition_orders TO 'uth_orders_flat.parquet'
(FORMAT PARQUET);

COPY partition_orders TO 'uth_orders_monthly'
(FORMAT PARQUET, PARTITION_BY (order_month));
```

The monthly layout looks like this.

```text
uth_orders_monthly/
  order_month=199201/
    data_0.parquet
  order_month=199202/
    data_0.parquet
  ...
```

File names and counts can vary with the DuckDB version and writer settings.

### 2. Observe partition pruning

**Predict before running**

- Will both layouts return the same January 1992 total?
- Does the monthly layout need to scan files for other months?

```sql
SELECT COUNT(*) AS order_count, SUM(o_totalprice) AS order_value
FROM read_parquet('uth_orders_flat.parquet')
WHERE order_month = 199201;

SELECT COUNT(*) AS order_count, SUM(o_totalprice) AS order_value
FROM read_parquet(
    'uth_orders_monthly/*/*.parquet',
    hive_partitioning = true
)
WHERE order_month = 199201;
```

Expect identical counts and totals. Compare with the source.

```sql
SELECT COUNT(*) AS order_count, SUM(o_totalprice) AS order_value
FROM orders
WHERE o_orderdate >= DATE '1992-01-01'
  AND o_orderdate < DATE '1992-02-01';
```

Inspect actual execution for both layouts.

```sql
EXPLAIN ANALYZE
SELECT SUM(o_totalprice)
FROM read_parquet('uth_orders_flat.parquet')
WHERE order_month = 199201;

EXPLAIN ANALYZE
SELECT SUM(o_totalprice)
FROM read_parquet(
    'uth_orders_monthly/*/*.parquet',
    hive_partitioning = true
)
WHERE order_month = 199201;
```

**What to look for**

- File filters on `order_month` and the scanned file count, where exposed by the version.
- Only files for the selected month should need data scans. Compare the scanned files against the monthly layout inventory in the next experiment.
- The flat file can also benefit from Parquet row-group filtering. Do not infer speed from file counts alone.

### 3. Break the layout assumption

Write the same data with daily granularity.

```sql
COPY partition_orders TO 'uth_orders_daily'
(FORMAT PARQUET, PARTITION_BY (o_orderdate));

SELECT
    COUNT(DISTINCT order_month) AS monthly_partitions,
    COUNT(DISTINCT o_orderdate) AS daily_partitions,
    COUNT(DISTINCT o_orderkey) AS order_id_partitions
FROM partition_orders;

SELECT 'monthly' AS layout, COUNT(*) AS files
FROM glob('uth_orders_monthly/*/*.parquet')
UNION ALL
SELECT 'daily', COUNT(*)
FROM glob('uth_orders_daily/*/*.parquet');
```

**Expected observations**

- The daily layout has more distinct partitions than the monthly layout.
- Partitioning by unique order ID would create 15,000 logical partitions at this scale. We count the keys rather than create thousands of tiny files.
- Actual file counts can exceed partition counts.

Repeat the January query against the daily layout. The result should match the previous January sum.

```sql
EXPLAIN ANALYZE
SELECT SUM(o_totalprice)
FROM read_parquet(
    'uth_orders_daily/*/*.parquet',
    hive_partitioning = true
)
WHERE o_orderdate >= DATE '1992-01-01'
  AND o_orderdate < DATE '1992-02-01';
```

Compare the file scans with the monthly layout. Finer granularity is not automatically better.

### 4. Compare business and arrival dates

Simulate arrival two days after the order date for keys divisible by ten. All other orders arrive on the order date.

```sql
CREATE OR REPLACE TEMP VIEW arriving_orders AS
SELECT *,
    CAST(o_orderdate AS TIMESTAMP)
    + CASE WHEN o_orderkey % 10 = 0
           THEN INTERVAL '2 days'
           ELSE INTERVAL '0 days'
      END AS arrival_ts
FROM partition_orders;

SELECT
    o_orderkey,
    o_orderdate,
    CAST(arrival_ts AS DATE) AS arrival_date
FROM arriving_orders
WHERE CAST(arrival_ts AS DATE) <> o_orderdate
ORDER BY o_orderkey
LIMIT 5;
```

Treat these synthetic timestamps as UTC. The original business date stays unchanged.

```sql
SELECT CAST(arrival_ts AS DATE) AS arrival_date,
       o_orderdate AS affected_order_date,
       COUNT(*) AS delayed_orders
FROM arriving_orders
WHERE CAST(arrival_ts AS DATE) > o_orderdate
GROUP BY 1, 2
ORDER BY 1, 2
LIMIT 5;
```

The result identifies business dates affected by each delayed batch.

- A business-date layout places each row in the order-date partition.
- An arrival-date layout places it in the arrival-date partition.
- A late row still requires explicit downstream reconciliation.

## Think

### Level 1 · Choose a partition key

- **Scenario** · Analysts query monthly order totals. Operators inspect daily incoming batches.
- **Task** · Choose a key for each workload.
- **Questions**
  - Which date defines each result?
  - Can both workloads use the same layout efficiently?

### Level 2 · Choose partition granularity

- **Scenario** · Daily files are small, but analysts frequently query a month.
- **Task** · Compare daily and monthly layouts using the file counts from Explore.
- **Questions**
  - Which layout reduces file management overhead?
  - When would daily partitions be preferable?
  - How would higher data volumes change the decision?

### Level 3 · Repair historical data

- **Scenario** · A late order arrives after the daily report is published.
- **Task** · Use the synthetic arrival data to identify affected business dates.
- **Questions**
  - Which arrival and business-date partitions are involved?
  - Which downstream totals need refreshing?
  - How would we verify the correction without counting an order twice?

[DuckDB Hive partitioning](https://duckdb.org/docs/stable/data/partitioning/hive_partitioning) · [Partitioned writes](https://duckdb.org/docs/stable/data/partitioning/partitioned_writes) · [Query profiling](https://duckdb.org/docs/stable/guides/meta/explain_analyze)
