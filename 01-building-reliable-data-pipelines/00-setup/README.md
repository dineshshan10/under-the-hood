# Set up TPC-H in DuckDB for Under the Hood

## What you will work with

TPC-H is a synthetic benchmark that models customers placing orders for parts supplied by vendors. DuckDB generates the data locally from the benchmark specification.

Under the Hood uses the same tables across episodes so you can reuse the database as the questions change. Start with three tables for grain and identity.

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

Each arrow points from a table to the table it looks up. The label shows the columns to match.

![TPC-H join diagram showing eight tables and the keys used to join them](tpch-joins.png)

For Episode 01, follow `lineitem → orders → customer`. Each line belongs to one order. Joining from orders to lines can repeat the order total once per line.

For supplier details about a specific part, join `lineitem` to `partsupp` on **both** the part and supplier keys. [TPC-H specification, section 1.4](https://www.tpc.org/tpc_documents_current_versions/pdf/tpc-h_v3.0.1.pdf#page=14)

## Choose a scale factor

| Scale factor | What to use it for |
|---|---|
| `0` | Create the table definitions with zero rows. Useful for inspecting the schema. |
| `0.01` | Start here for the guided exercises. Roughly 10 MB on the benchmark scale. |
| `0.1` | Generate about ten times more data for a larger practice run. Roughly 100 MB on the benchmark scale. |
| `1` | Generate the nominal 1 GB benchmark scale for larger experiments. |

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

Record your DuckDB version with `SELECT version();` so results can be reproduced. A tested version for this guide has not yet been recorded.

Run these in the same DuckDB session.

```sql
SHOW TABLES;
SELECT COUNT(*) AS order_count FROM orders;
DESCRIBE lineitem;
```

Expected results at scale factor `0.01` (from the benchmark schema and scale, not a recorded execution):

| Query | Expected result |
|---|---|
| `SHOW TABLES` | `customer`, `lineitem`, `nation`, `orders`, `part`, `partsupp`, `region`, `supplier` |
| Order count | `15000` |
| `DESCRIBE lineitem` | Includes `l_orderkey` and `l_linenumber`, the two fields used together in the grain exercise. |

## Shared experiment conventions

Keep the generated TPC-H tables unchanged. Use temporary tables or views for experiments; use separately named derived tables when results need to survive a session.

TPC-H is a benchmark snapshot, not a change log. When an episode needs operational behavior, derive deterministic synthetic records from the same orders or lines and document the transformation.

| Field | Meaning |
|---|---|
| `o_orderdate` | Original business date from TPC-H. |
| `arrival_ts` | Simulated UTC timestamp when a record reaches the pipeline; distinct from business date. |
| `event_id` | Stable identity of a simulated change event, retained on replay. |
| `source_version` | Increasing version within the same business identity; a correction advances it. |

A replay repeats the same event ID, business identity, version and payload; a new correction has a new event ID and a higher version. Arrival time may differ between delivery attempts. Each experiment will define its deterministic arrival delays and changed values. These fields are added only to derived data, not the original benchmark tables.

## Reuse the database

Run the same terminal command from the same directory to reopen the populated file. Start with a different filename if you want to try another scale factor.

If the table list is empty, check the directory and filename before generating data again.

[Next · Data grain and identity](../01-grain-and-identity/README.md) · [DuckDB TPC-H extension](https://duckdb.org/docs/stable/core_extensions/tpch) · [TPC-H benchmark](https://www.tpc.org/tpch/)
