# Building Reliable Data Pipelines

*Under the Hood · Edition 01*

## What to expect

- Two technical posts a week for four weeks, focused on batch ETL and ELT.
- Practical examples where they help explain how a mechanism works, what it guarantees, where it falls short, and what trade-offs it introduces.

## Eight production questions

| Week | Concept | Production question |
| --- | --- | --- |
| 1 | Data grain and identity | What does one row represent, and which fields uniquely identify it at that grain? |
| 1 | Partitioning | Should an order land in the partition for the day it was placed or the day it arrived? |
| 2 | Incremental processing | How does each run pick up new and changed records without skipping any? |
| 2 | Idempotency | If a run fails halfway through, how can a retry leave the same result as one successful run? |
| 3 | Late-arriving data | How should a late order change a daily total that readers already use? |
| 3 | Schema evolution and compatibility | Which schema changes can existing readers handle, and which can break them? |
| 4 | Backfills and reprocessing | How can we rebuild a month of history while daily runs continue? |
| 4 | Data quality and reconciliation | The job succeeded. How do we check that the output agrees with the source? |

[Back to Under the Hood](../README.md)
