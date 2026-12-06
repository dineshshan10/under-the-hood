# Set up TPC-H in DuckDB for Under the Hood

## What you will work with

TPC-H is a synthetic benchmark that models customers placing orders for parts supplied by vendors. DuckDB generates the data locally from the benchmark specification.

| Table | What one row represents |
|---|---|
| `customer` | A customer |
| `orders` | An order placed by a customer |
| `lineitem` | A line within an order |
| `part` | A part |
| `supplier` | A supplier |
| `partsupp` | A part and supplier pair |
| `nation` | A country |
| `region` | A geographic region |

## How the tables join

Arrows show join direction and matching keys.

![TPC-H join diagram showing eight tables and the keys used to join them](tpch-joins.png)

Join `lineitem` to `partsupp` using both part and supplier keys. [TPC-H specification, section 1.4](https://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v3.0.1.pdf#page=14)

## Choose a scale factor

| Scale factor | What to use it for |
|---|---|
| `0` | Empty tables for schema inspection. |
| `0.01` | Recommended starting point. Roughly 10 MB. |
| `0.1` | Roughly 100 MB. |
| `1` | Nominal 1 GB benchmark scale. |

The sizes describe benchmark scale. The actual DuckDB file size varies with storage and compression.

## Install and generate the data

1. Install the [DuckDB command-line client](https://duckdb.org/install/).
2. In your terminal, open a new database file.

```bash
duckdb under_the_hood.duckdb
```

3. In DuckDB, run the following once. Downloading the extension on first use may require internet access.

```sql
INSTALL tpch;
LOAD tpch;
CALL dbgen(sf = 0.01);
```

## Check your setup

Run `SELECT version()` to record your DuckDB version. Tested version not yet recorded.

Run these in the same DuckDB session.

```sql
SHOW TABLES;
SELECT COUNT(*) AS order_count FROM orders;
DESCRIBE lineitem;
```

Expected results at scale factor `0.01` (not runtime verified)

| Query | Expected result |
|---|---|
| `SHOW TABLES` | `customer`, `lineitem`, `nation`, `orders`, `part`, `partsupp`, `region`, `supplier` |
| Order count | `15000` |
| `DESCRIBE lineitem` | Includes `l_orderkey` and `l_linenumber`. |

## Shared experiment conventions

- Keep original TPC-H tables unchanged. Use derived tables or views.
- Preserve business dates. Add synthetic UTC `arrival_ts` when needed.
- Replays retain `event_id`, `source_version` and payload. Arrival time may differ.
- Corrections use a new `event_id` and higher `source_version` for the same business key.

## Reuse the database

- Reopen the same database file to reuse the data.
- Use a new filename for a different scale factor.

[DuckDB TPC-H extension](https://duckdb.org/docs/stable/core_extensions/tpch) · [TPC-H benchmark](https://www.tpc.org/tpch/)
