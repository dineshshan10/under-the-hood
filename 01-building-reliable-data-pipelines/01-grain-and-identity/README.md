# Episode 01 · Data grain and identity

See what changes when a query moves from one row per order to one row per order line.

Start with the [shared TPC-H setup](../00-setup/README.md) and run the queries in the database you created.

## Understand

You are designing a daily customer report with order totals and line-level return indicators. First decide what a row means at each step.

Grain describes what one row represents. Identity is the set of fields intended to uniquely identify a row at that grain. A constraint, such as a primary key, is a database mechanism that can enforce uniqueness and non-nullability. A declared business identity is not proof that the stored data satisfies it.

| Table | One row per | Identity |
|---|---|---|
| `customer` | Customer | `c_custkey` |
| `orders` | Order | `o_orderkey` |
| `lineitem` | Line within an order | `l_orderkey`, `l_linenumber` |

TPC-H generates synthetic data. Its `l_returnflag = 'R'` marks a line as returned in the benchmark. It has no cancellation or return-event history. Grouping by order date tells you about orders placed that day. It cannot tell you when an item came back.

## Explore

### 1. Compare order and line identities

```sql
SELECT
    COUNT(*) AS line_rows,
    COUNT(DISTINCT l_orderkey) AS distinct_orders,
    COUNT(DISTINCT (l_orderkey, l_linenumber)) AS distinct_lines
FROM lineitem;
```

Predict before running: should the number of distinct order keys equal the number of line rows? Expect fewer distinct orders than rows. The composite identity should count each line once.

Check both parts of that identity contract explicitly:

```sql
SELECT COUNT(*) AS null_key_rows
FROM lineitem
WHERE l_orderkey IS NULL OR l_linenumber IS NULL;

SELECT l_orderkey, l_linenumber, COUNT(*) AS row_count
FROM lineitem
GROUP BY l_orderkey, l_linenumber
HAVING COUNT(*) > 1;
```

Expect zero null-key rows and no duplicate groups. Apply the same checks to `o_orderkey` in `orders` and `c_custkey` in `customer` before relying on their uniqueness.

### 2. Sum order values before and after a join

Break it deliberately: inspect a single order with multiple lines before summing the joined table. Predict how many times its order total will appear.

```sql
WITH sample_order AS (
    SELECT l_orderkey
    FROM lineitem
    GROUP BY l_orderkey
    HAVING COUNT(*) > 1
    ORDER BY l_orderkey
    LIMIT 1
)
SELECT o.o_orderkey, l.l_linenumber, o.o_totalprice
FROM orders o
JOIN lineitem l ON o.o_orderkey = l.l_orderkey
JOIN sample_order s ON o.o_orderkey = s.l_orderkey
ORDER BY l.l_linenumber;
```

The same order total appears on every matching line. Now compare the totals across the dataset.

```sql
SELECT SUM(o_totalprice) AS order_total
FROM orders;
```

```sql
SELECT SUM(o_totalprice) AS total_after_join
FROM orders
JOIN lineitem ON o_orderkey = l_orderkey;
```

Assuming one matching order per line, the join produces one row per line. Each order total appears once per matching line, so summing it after the join inflates the result.

### 3. Inspect flags within one order

```sql
SELECT l_orderkey, l_linenumber, l_returnflag
FROM lineitem
WHERE l_orderkey = 3
ORDER BY l_linenumber;
```

At scale factor `0.01`, this order has lines with different flags. To describe the order, check all its lines before deciding whether any or all carry the flag.

## Think

Use the same dataset for three open exercises. For each one, write down the grain, the identity, and how you would check the result. Make the engineering decision: choose the grain and identity that preserve the intended measure, and explain why.

### 1. Beginner · Catch bad deduplication

- **Scenario** · A rerunnable pipeline deduplicates order lines using only `l_orderkey`.
- **Task** · Choose a sample order and design checks that would catch lost lines before the report ships.
- **Questions** · What would the counts tell you before and after deduplication? How would you distinguish a replayed line from two valid lines on the same order? What evidence would you need when two versions share the same line identity?

### 2. Intermediate · Design a daily customer summary

- **Scenario** · A customer places several orders on the same day, and each order can have multiple lines.
- **Task** · Design a summary by customer and order date. Include order count, line count, original order value and the three return-flag measures.
- **Questions** · Which date belongs in the key? At what grain should you calculate each measure? How would you reconcile the daily order value against the source orders?

### 3. Advanced · Define the return metrics

- **Scenario** · A report asks for a count of “returns” from `lineitem`.
- **Task** · Define three measures: lines marked returned, orders with any returned line, and orders with every line marked returned.
- **Questions** · What unit does each measure count? How should an order with mixed flags contribute? What would change if the business asked for returns processed on a particular day?
