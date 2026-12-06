# Building Reliable Data Pipelines

![Under the Hood · Series 1 · Building Reliable Data Pipelines by Dinesh Shankar](./series-1-banner.svg)

A successful run tells you the job finished. This series is about what makes you trust the number it produced. It covers batch ETL and ELT through eight production questions.

## Getting started

Generate the TPC-H benchmark once in DuckDB and reuse the local database as the topics build on one another.

- [00 · Setup](00-setup/README.md)
- [01 · Introduction](01-introduction/README.md)

## Topics

| # | Topic | Production question |
| --- | --- | --- |
| 01 | [Data grain and identity](02-grain-and-identity/README.md) | What does one row represent, and which fields uniquely identify it at that grain? |
| 02 | Partitioning | Should an order land in the partition for the day it was placed or the day it arrived? |
| 03 | Incremental processing | How does each run pick up new and changed records without skipping any? |
| 04 | Idempotency | If a run fails halfway through, how can a retry leave the same result as one successful run? |
| 05 | Late-arriving data | How should a late order change a daily total that readers already use? |
| 06 | Schema evolution and compatibility | Which schema changes can existing readers handle, and which can break them? |
| 07 | Backfills and reprocessing | How can we rebuild a month of history while daily runs continue? |
| 08 | Data quality and reconciliation | The job succeeded. How do we check that the output agrees with the source? |

Each topic links to its page once it is added.

## How each topic is organized

- **Understand** the production question and the data it depends on.
- **Explore** the behavior with guided examples.
- **Think** through practical questions and decide how you would validate your approach.

## Who this is for

Data engineers, analytics engineers and technical leads who build or review batch pipelines.

[Back to Under the Hood](../README.md)
