# Episode 01 · Data grain and identity

See what changes when a query moves from one row per order to one row per order line.

Start with the [shared TPC-H setup](../00-setup/README.md) and run the queries in the database you created.

## Understand

**Scenario:** Build a daily customer report with order totals and line-level return indicators.

Before writing SQL, decide what a row represents at each step.

- **Grain:** What does one row represent?
- **Identity:** Which fields are intended to uniquely identify that row?
- **Constraint:** How does the database enforce the rule? A primary key enforces uniqueness and non-nullability.

Declaring an identity does not prove the data satisfies it.

| Table | One row per | Identity |
|---|---|---|
| `customer` | Customer | `c_custkey` |
| `orders` | Order | `o_orderkey` |
| `lineitem` | Line within an order | `l_orderkey`, `l_linenumber` |

**Know the dataset:**

- TPC-H is synthetic benchmark data.
- `l_returnflag = 'R'` marks a returned line.
- TPC-H has no cancellation or return-event history.
- Order date tells us when an order was placed, not when an item was returned.

## Explore

### 1. Compare order and line identities

**Predict before running:** Should the number of distinct order keys equal the number of line rows?

```sql
SELECT
    COUNT(*) AS line_rows,
    COUNT(DISTINCT l_orderkey) AS distinct_orders,
    COUNT(DISTINCT (l_orderkey, l_linenumber)) AS distinct_lines
FROM lineitem;
```

**Expected result:**

- Fewer distinct orders than line rows.
- The composite identity should count each line once.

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

**Expected result:**

- Zero rows with null key fields.
- No duplicate key groups.
- Apply the same checks to `orders.o_orderkey` and `customer.c_custkey` before relying on their uniqueness.

### 2. Sum order values before and after a join

**Break it deliberately:**

- Pick an order with multiple lines.
- Predict how many times its total will appear after the join.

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

The order total appears on every matching line.

Now compare the totals across the dataset.

```sql
SELECT SUM(o_totalprice) AS order_total
FROM orders;
```

```sql
SELECT SUM(o_totalprice) AS total_after_join
FROM orders
JOIN lineitem ON o_orderkey = l_orderkey;
```

**What changed?**

- Before the join: one row per order.
- After the join: one row per line, assuming exactly one matching order per line.
- The order total repeats on each matching line.
- Summing the repeated order totals inflates the result in this dataset.

### 3. Inspect flags within one order

```sql
SELECT l_orderkey, l_linenumber, l_returnflag
FROM lineitem
WHERE l_orderkey = 3
ORDER BY l_linenumber;
```

**What to look for:**

- At scale factor `0.01`, this order is expected to have lines with different flags.
- Check all its lines before deciding whether any or all are marked returned.

## Think

Use the same dataset for all three exercises.

**Make the engineering decision:**

- Define the grain and identity.
- Decide how to preserve the intended measure.
- Explain how to verify the result.

### 1. Beginner · Catch bad deduplication

- **Scenario** · A rerunnable pipeline deduplicates order lines using only `l_orderkey`.
- **Task** · Choose a sample order and design checks that would catch lost lines before the report ships.
- **Questions**
  - What do the counts tell us before and after deduplication?
  - How can we distinguish a replayed line from two valid lines on the same order?
  - What evidence is needed when two versions share the same line identity?

### 2. Intermediate · Design a daily customer summary

- **Scenario** · A customer places several orders on the same day, and each order can have multiple lines.
- **Task** · Design a summary by customer and order date.
  - Order count and line count.
  - Original order value.
  - The three return-flag measures from Exercise 3.
- **Questions**
  - Which date belongs in the key?
  - At what grain should each measure be calculated?
  - How can we reconcile the daily order value against the source orders?

### 3. Advanced · Define the return metrics

- **Scenario** · A report asks for a count of “returns” from `lineitem`.
- **Task** · Define three measures:
  - Lines marked returned.
  - Orders with any returned line.
  - Orders with every line marked returned.
- **Questions**
  - What unit does each measure count?
  - How should an order with mixed flags contribute?
  - What changes if the business asks for returns processed on a particular day?
