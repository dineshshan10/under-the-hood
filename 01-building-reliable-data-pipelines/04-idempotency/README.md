# Episode 04 · Idempotency

The orders job crashed after writing three orders. Before hitting Retry, how can we tell whether the sales report will count those orders twice?

![Appending a retry doubles the three orders. A merge keyed by order ID with a version check keeps one current row per order.](idempotency.png)

We will test two failures. First, replay the same batch immediately. Then apply a correction to one order before replaying the older batch. The second failure can pass a duplicate check.

Start with the [shared setup](../00-setup/README.md).

Run the four SQL blocks below in order in the same DuckDB session. Compare the append, the version-guarded merge and the key-only merge. The last block copies the target so the two merge outcomes can be compared.

## Understand

- Idempotency means repeating the same logical operation leaves the same intended result.
- A retry is not necessarily a new business event.
- A stable business key identifies the target row. A stable event ID identifies a source change. The merge below uses the order key and version, while the append example counts event IDs.
- A source version helps prevent an older change from overwriting a newer one.
- Idempotency for a table write does not make a separate notification or API call exactly once.

## Explore

### 1. Build a batch and replay

Use three TPC-H orders with synthetic event IDs and versions. For this exercise, the report sums the order amounts in this batch only. Predict the row count and total after the second insert.

```sql
CREATE OR REPLACE TEMP TABLE retry_batch AS
SELECT o_orderkey, o_totalprice AS amount,
       'order-' || CAST(o_orderkey AS VARCHAR) || '-v1' AS event_id,
       1 AS source_version
FROM orders ORDER BY o_orderkey LIMIT 3;

CREATE OR REPLACE TEMP TABLE append_target AS
SELECT * FROM retry_batch WHERE false;

INSERT INTO append_target SELECT * FROM retry_batch;
INSERT INTO append_target SELECT * FROM retry_batch;

SELECT COUNT(*) AS rows, COUNT(DISTINCT event_id) AS events,
       (SELECT SUM(amount) FROM retry_batch) AS original_total,
       SUM(amount) AS replayed_total
FROM append_target;
```

Expect six rows and three distinct events. At scale factor 0.01 the total doubles from 416,879.88 to 833,759.76.

### 2. Make the write safe to repeat

```sql
CREATE OR REPLACE TEMP TABLE retry_target (
    o_orderkey BIGINT PRIMARY KEY,
    amount DECIMAL(15,2),
    source_version INTEGER
);

MERGE INTO retry_target t USING retry_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED AND s.source_version > t.source_version THEN
    UPDATE SET amount = s.amount, source_version = s.source_version
WHEN NOT MATCHED THEN
    INSERT VALUES (s.o_orderkey, s.amount, s.source_version);

CREATE OR REPLACE TEMP TABLE first_result AS SELECT * FROM retry_target;

MERGE INTO retry_target t USING retry_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED AND s.source_version > t.source_version THEN
    UPDATE SET amount = s.amount, source_version = s.source_version
WHEN NOT MATCHED THEN
    INSERT VALUES (s.o_orderkey, s.amount, s.source_version);

SELECT COUNT(*) AS differences FROM (
    (SELECT * FROM retry_target EXCEPT ALL SELECT * FROM first_result)
    UNION ALL
    (SELECT * FROM first_result EXCEPT ALL SELECT * FROM retry_target)
);

SELECT COUNT(*) AS target_rows,
       COUNT(DISTINCT o_orderkey) AS distinct_orders
FROM retry_target;
```

Expect zero differences, three target rows and three distinct orders. The comparison checks both directions against the first result, so it can detect added or removed rows.

### 3. Correct an order before the retry

Increase the first order amount by 10 and advance its version to 2. Retry the original batch. The update condition should reject the older version.

```sql
CREATE OR REPLACE TEMP TABLE correction AS
SELECT o_orderkey, amount + 10 AS amount, 2 AS source_version
FROM retry_batch ORDER BY o_orderkey LIMIT 1;

MERGE INTO retry_target t USING correction s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED AND s.source_version > t.source_version THEN
    UPDATE SET amount = s.amount, source_version = s.source_version;

MERGE INTO retry_target t USING retry_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED AND s.source_version > t.source_version THEN
    UPDATE SET amount = s.amount, source_version = s.source_version
WHEN NOT MATCHED THEN
    INSERT VALUES (s.o_orderkey, s.amount, s.source_version);

SELECT t.amount = c.amount AS correction_preserved,
       t.source_version
FROM retry_target t JOIN correction c USING (o_orderkey);
```

Expect true and version two. A replay of an older event must not undo the correction. The other two orders remain at version one.

### 4. Compare a key-only update

The previous block leaves the correction at version two. Copy that state and replay the original batch with an unconditional update on each matching key.

```sql
CREATE OR REPLACE TEMP TABLE key_only_target AS
SELECT * FROM retry_target;

MERGE INTO key_only_target t USING retry_batch s
ON t.o_orderkey = s.o_orderkey
WHEN MATCHED THEN
    UPDATE SET amount = s.amount, source_version = s.source_version
WHEN NOT MATCHED THEN
    INSERT VALUES (s.o_orderkey, s.amount, s.source_version);

SELECT k.source_version, k.amount = b.amount AS reverted_to_v1
FROM key_only_target k
JOIN correction c USING (o_orderkey)
JOIN retry_batch b USING (o_orderkey);

SELECT 'Unconditional update' AS strategy, COUNT(*) AS orders, SUM(amount) AS total
FROM key_only_target
UNION ALL
SELECT 'Newer versions only', COUNT(*), SUM(amount)
FROM retry_target;
```

Expect version one and true. Both targets still have three rows, but the key-only update has restored the older amount for the corrected order.

At scale factor 0.01, both tables have three orders. The unconditional update returns 416,879.88, matching the original batch exactly. The version check keeps the corrected total of 416,889.88. Comparing only with the original batch would reward the wrong result.

Repeating the same write twice tests idempotency. Inserting a correction between those writes also tests whether the pipeline respects source ordering.

This example assumes one row per non-null key in each batch, non-null versions that increase per order, and consistent payloads for each version. The version predicate ignores equal versions, so conflicting payloads at the same version require separate detection and a defined rejection policy. Deduplicate or reject conflicting changes before merging. The primary key enforces one row per order in this single-writer example. The merge does not guarantee exactly-once external side effects or concurrent writer safety.

## Think

### Level 1 · Retry an append

- Scenario · A job inserts three orders and loses its success acknowledgment.
- Task · Predict the result after a retry.
- Question · Which identity distinguishes a replay from a new order?

### Level 2 · Protect corrections

- Scenario · Version two arrives before a replay of version one.
- Task · Explain the version predicate.
- Question · What should happen if the same version has conflicting payloads?

### Level 3 · Coordinate effects

- Scenario · A pipeline updates a table and sends a notification.
- Task · Design retry behavior for both effects.
- Question · What happens if the notification succeeds but its acknowledgment is lost?

[DuckDB MERGE](https://duckdb.org/docs/stable/sql/statements/merge_into.html)
