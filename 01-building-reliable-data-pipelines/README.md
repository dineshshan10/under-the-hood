# Building Reliable Data Pipelines

![Under the Hood · Series 1 · Building Reliable Data Pipelines by Dinesh Shankar](./series-1-banner.svg)

The data pipeline finished on time. An hour later, an order placed on Monday arrived. Do you correct Monday’s total? If you rerun the job, how do you make sure the order is counted once?

In the first series of Under the Hood, I’ll work through decisions like these in batch data pipelines, from defining what a row represents to checking that a published report agrees with its source.

## Who this is for

Data engineers, analytics engineers, and technical leads who build or review batch pipelines and the tables they produce. Basic SQL is enough to follow the examples. You can run them locally with DuckDB.

## What we’ll work through

1. **Define the data.** Start with what one row represents and which fields identify it. Then decide how to partition the data and which date drives that decision.
2. **Process changes.** Pick up new and updated records incrementally. Make retries safe, decide how to handle late arrivals, and understand what happens when the input schema changes.
3. **Repair and verify.** Backfill a period of history and reconcile the output against the source before people rely on the corrected numbers.

The late order in the opening example ties these decisions together. A report by order date and a report by arrival date can place the same order on different days. The people using each report need to know which date it represents.

By the end of this series, we will have worked through the decisions needed to build, operate, recover, and validate a reliable batch data pipeline using the same dataset.

## How to follow along

Run the [one-time DuckDB setup](00-setup/README.md) to generate TPC-H, a synthetic dataset with customers, orders, and order lines. Reuse the same database across episodes.

- **Understand** the production question and what the relevant rows represent.
- **Explore** it with guided SQL. Predict the result before running a query. Where useful, deliberately break an assumption and compare what comes back.
- **Think** through a few open questions and make an engineering decision based on the evidence. For the late order, what would you rerun, and how would you check that the correction worked?

[Start Episode 01 · Data grain and identity](01-grain-and-identity/README.md)

## Topics

| # | Topic | Production question |
| --- | --- | --- |
| 01 | [Data grain and identity](01-grain-and-identity/README.md) | What does one row represent, and which fields uniquely identify it at that grain? |
| 02 | Partitioning | Should an order land in the partition for the day it was placed or the day it arrived? |
| 03 | Incremental processing | How does each run pick up new and changed records without skipping any? |
| 04 | Idempotency | If a run fails halfway through, how can a retry leave the same result as one successful run? |
| 05 | Late-arriving data | How should a late order change a daily total that readers already use? |
| 06 | Schema evolution and compatibility | Which schema changes can existing readers handle, and which can break them? |
| 07 | Backfills and reprocessing | How can we rebuild a month of history while daily runs continue? |
| 08 | Data quality and reconciliation | The job succeeded. How do we check that the output agrees with the source? |

Each topic links to its page once it is added.

