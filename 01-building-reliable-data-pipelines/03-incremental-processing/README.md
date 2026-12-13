# Episode 03 · Incremental processing

Identify what changed and apply those changes correctly.

![Incremental reads, writes and reconciliation](incremental-processing.png)

Start with the [shared TPC-H setup](../00-setup/README.md). Run the blocks in order in one DuckDB session. All timestamps and modifications below are synthetic. The original orders table is unchanged.

## Understand

- Full refresh builds the target from the complete source.
- Incremental processing identifies new and modified records and applies them to the existing target.
- Read side · Choose a reliable change column and processing window.
- Write side · Match target identity, insert or update, and reconcile before advancing progress.
- The correctness baseline is a full refresh of the same source snapshot.

## Explore

### 1. Establish the baseline

Use four TPC-H orders. Start with three in the source and target.

```sql
CREATE OR REPLACE TEMP TABLE sample_orders AS
SELECT o_orderkey, o_orderdate, o_totalprice AS amount,
       row_number() OVER (ORDER BY o_orderkey) AS n
FROM orders ORDER BY o_orderkey LIMIT 4;

CREATE OR REPLACE TEMP TABLE source_orders AS
SELECT o_orderkey, o_orderdate, amount,
       TIMESTAMP '2026-12-01 09:00:00' AS updated_at
FROM sample_orders WHERE n <= 3;

CREATE OR REPLACE TEMP TABLE order_state AS
SELECT * FROM source_orders;

CREATE OR REPLACE TEMP TABLE checkpoint AS
SELECT TIMESTAMP '2026-12-02 00:00:00' AS next_start;
```

Expect three records in each table. The initial snapshot covers changes strictly before the checkpoint.

### 2. Simulate source changes

```sql
UPDATE source_orders
SET amount = amount + 10,
    updated_at = TIMESTAMP '2026-12-02 10:00:00'
WHERE o_orderkey = (SELECT o_orderkey FROM sample_orders WHERE n = 1);

INSERT INTO source_orders
SELECT o_orderkey, o_orderdate, amount,
       TIMESTAMP '2026-12-02 10:00:00'
FROM sample_orders WHERE n = 4;
```

Predict which records should be read. One is new and one is modified. Both have the same change timestamp.

### 3. Read the changes

```sql
CREATE OR REPLACE TEMP TABLE change_batch AS
SELECT * FROM source_orders
WHERE updated_at >= (SELECT next_start FROM checkpoint)
  AND updated_at < TIMESTAMP '2026-12-03 00:00:00';

SELECT COUNT(*) AS changed_records FROM change_batch;

SELECT COUNT(*) FILTER (WHERE t.o_orderkey IS NULL) AS inserts,
       COUNT(*) FILTER (WHERE t.o_orderkey IS NOT NULL) AS updates
FROM change_batch s LEFT JOIN order_state t USING (o_orderkey);
```

Expect two changes, one insert and one update. The half-open window includes the lower boundary and excludes the upper boundary. All records sharing a timestamp inside the window are selected.

### 4. Break the read criteria

```sql
SELECT COUNT(*) AS missed_updates
FROM change_batch s JOIN order_state t USING (o_orderkey)
WHERE s.o_orderdate = t.o_orderdate AND s.amount <> t.amount;
```

Expect one. The order date did not change when the amount changed. A business date is not a modification timestamp.

### 5. Write the changes

```sql
MERGE INTO order_state t USING change_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED THEN UPDATE SET
    o_orderdate = s.o_orderdate,
    amount = s.amount,
    updated_at = s.updated_at
WHEN NOT MATCHED THEN INSERT
    (o_orderkey, o_orderdate, amount, updated_at)
    VALUES (s.o_orderkey, s.o_orderdate, s.amount, s.updated_at);

SELECT COUNT(*) AS target_records FROM order_state;
```

Expect four target records. The key identifies the target row. This snapshot example assumes one row per key and a single writer.

### 6. Reconcile and record progress

```sql
CREATE OR REPLACE TEMP TABLE reconciliation AS
SELECT COUNT(*) AS differences FROM (
    (SELECT * FROM source_orders EXCEPT ALL SELECT * FROM order_state)
    UNION ALL
    (SELECT * FROM order_state EXCEPT ALL SELECT * FROM source_orders)
);

SELECT * FROM reconciliation;

UPDATE checkpoint
SET next_start = TIMESTAMP '2026-12-03 00:00:00'
WHERE (SELECT differences FROM reconciliation) = 0;

SELECT * FROM checkpoint;
```

Expect zero differences and the next checkpoint at December 3 midnight. The full comparison is a small-data correctness oracle, not a recommendation to scan the full production source every run. At scale reconcile affected keys and values, counts and appropriate periodic full checks.

### 7. Explore an overlapping window

A change can become visible after the checkpoint even though its source timestamp is earlier. Simulate that condition on an existing order after the previous run.

```sql
UPDATE source_orders
SET amount = amount + 5,
    updated_at = TIMESTAMP '2026-12-02 23:59:00'
WHERE o_orderkey = (SELECT o_orderkey FROM sample_orders WHERE n = 2);

SELECT COUNT(*) AS strict_count FROM source_orders
WHERE updated_at >= (SELECT next_start FROM checkpoint)
  AND updated_at < TIMESTAMP '2026-12-04 00:00:00';

CREATE OR REPLACE TEMP TABLE overlap_batch AS
SELECT * FROM source_orders
WHERE updated_at >= (SELECT next_start FROM checkpoint) - INTERVAL '7 days'
  AND updated_at < TIMESTAMP '2026-12-04 00:00:00';

MERGE INTO order_state t USING overlap_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED THEN UPDATE SET amount = s.amount,
    o_orderdate = s.o_orderdate, updated_at = s.updated_at
WHEN NOT MATCHED THEN INSERT (o_orderkey, o_orderdate, amount, updated_at)
VALUES (s.o_orderkey, s.o_orderdate, s.amount, s.updated_at);

SELECT COUNT(*) AS differences_after_overlap FROM (
    (SELECT * FROM source_orders EXCEPT ALL SELECT * FROM order_state)
    UNION ALL
    (SELECT * FROM order_state EXCEPT ALL SELECT * FROM source_orders)
);
```

Expect zero strict changes, four overlapping records and zero differences after the merge. A seven-day lookback is an example policy, not a universal guarantee. It requires repeatable writes and does not recover changes outside the lookback. The checkpoint remains unchanged in this optional experiment.

## Think

### Level 1 · Choose the change column

- Predict which rows would be missed if the filter used order date instead of updated_at.
- Run the broken read example and explain the result.
- Decide which source metadata must be maintained.

### Level 2 · Define the window

- Add a fifth TPC-H order with updated_at exactly at the upper boundary.
- Predict whether the current window includes it and whether the next window includes it.
- Decide how to handle multiple records sharing a timestamp.
- Compare the strict and overlapping windows. Explain why the overlap reads unchanged records too, and how to choose its duration.

### Level 3 · Reconcile the write

- Reset the exercise and deliberately omit the modified row from the merge.
- Run reconciliation and confirm that the checkpoint does not advance.
- Decide which checks would detect missing keys, incorrect values and duplicates in a large target.

## Engineering decision

A timestamp is useful only when the source maintains it reliably and the read boundary is consistent with source visibility. A half-open window alone cannot prevent missed changes that become visible behind the checkpoint. Use source guarantees, a consistent snapshot or a reliable CDC cursor as appropriate. This exercise excludes deletes, durable checkpoints and concurrent writers. Retry safety is the next episode.

[DuckDB MERGE documentation](https://duckdb.org/docs/stable/sql/statements/merge_into.html)
