# 00 · Set up TPC-H in DuckDB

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

```mermaid
flowchart TD
    orders -->|o_custkey = c_custkey| customer
    lineitem -->|l_orderkey = o_orderkey| orders
    lineitem -->|"l_partkey = ps_partkey AND l_suppkey = ps_suppkey"| partsupp
    partsupp -->|ps_partkey = p_partkey| part
    partsupp -->|ps_suppkey = s_suppkey| supplier
    customer -->|c_nationkey = n_nationkey| nation
    supplier -->|s_nationkey = n_nationkey| nation
    nation -->|n_regionkey = r_regionkey| region
```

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

Run these in the same DuckDB session.

```sql
SHOW TABLES;
SELECT COUNT(*) AS order_count FROM orders;
DESCRIBE lineitem;
```

At scale factor `0.01`, expect eight tables and 15,000 orders. In `lineitem`, find the order key and the line number. You will use both in the grain exercise.

## Reuse the database

Run the same terminal command from the same directory to reopen the populated file. Start with a different filename if you want to try another scale factor.

If the table list is empty, check the directory and filename before generating data again.

[Next · Introduction](../01-introduction/README.md) · [DuckDB TPC-H extension](https://duckdb.org/docs/stable/core_extensions/tpch) · [TPC-H benchmark](https://www.tpc.org/tpch/)
