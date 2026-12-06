# Start here · Building Reliable Data Pipelines

Tuesday’s order report finished on time. An hour later, an order placed on Monday arrived. Do you correct Monday’s total? If you rerun the job, how do you make sure the order is counted once?

This series works through decisions like these in batch data pipelines, from defining a row to checking that a published report agrees with its source.

## Who this is for

Data engineers, analytics engineers, and technical leads who build or review batch pipelines and the tables they produce. Basic SQL is enough to follow the examples. You can run them locally with DuckDB.

## What we’ll work through

1. **Define the data.** Start with what one row represents and which fields identify it. Then decide how to partition the data and which date drives that decision.
2. **Process changes.** Pick up new and updated records incrementally. Make retries safe, decide how to handle late arrivals, and understand what happens when the input schema changes.
3. **Repair and verify.** Backfill a period of history and reconcile the output against the source before people rely on the corrected numbers.

The late order in the opening example ties these decisions together. A report by order date and a report by arrival date can place the same order on different days. The people using each report need to know which date it represents.

## How to follow along

Run the [one-time DuckDB setup](../00-setup/README.md) to generate TPC-H, a synthetic dataset with customers, orders, and order lines. Reuse the same database across episodes.

- **Understand** the production question and what the relevant rows represent.
- **Explore** it with guided SQL. Run the queries and compare what comes back.
- **Think** through a few open questions. For the late order, what would you rerun, and how would you check that the correction worked?

[Start Episode 01 · Data grain and identity](../02-grain-and-identity/README.md) · [Full edition roadmap](../README.md)
