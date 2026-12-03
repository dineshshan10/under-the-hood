# Edition 01 · Building Reliable Data Pipelines

A daily orders pipeline runs again after a failure. Will it count any orders twice? What happens when an order arrives after the daily total is published?

This edition explores eight decisions behind reliable batch data pipelines, from defining a row to checking whether the numbers are right.

## Eight production questions

| # | Concept | Production question |
| --- | --- | --- |
| 1 | Data grain and identity | What does one row represent, and which fields uniquely identify it? |
| 2 | Partitioning | Should an order be stored with the day it was placed or the day it arrived? |
| 3 | Incremental processing | How can each run pick up new and changed records without skipping any? |
| 4 | Idempotency | If a run fails halfway through, how can a retry produce the same result as one successful run? |
| 5 | Late-arriving data | How should a late order change a daily total that readers already use? |
| 6 | Schema evolution and compatibility | What happens to existing readers when a column is added, renamed, or changes type? |
| 7 | Backfills and reprocessing | How can we rebuild a month of history while daily runs continue? |
| 8 | Data quality and reconciliation | The job succeeded. How can we check that the output agrees with the source? |

## Learning approach

- Start with a concrete batch pipeline scenario and the decision it forces.
- Trace what the pipeline reads and writes during a normal run, a failure, or a retry.
- Explain what the design guarantees, where that guarantee ends, and what trade-offs it introduces.

Each concept stands on its own. An optional reference implementation, when ready, can bring the decisions together in one batch order analytics pipeline.

[Back to Under the Hood](../README.md)
