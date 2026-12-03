# Building Reliable Data Pipelines

*Under the Hood · [Dinesh Shankar](https://www.linkedin.com/in/dishanka)*

> A daily orders report finishes on time. Then an order from yesterday arrives this morning. Which day should change, and what needs to run again?

That is the kind of question that makes batch reliability practical. To answer it, we need to know what a row represents, how a run finds changes, and how a correction reaches the people who use the report.

We start with one order that shows up on multiple rows. From there, we follow the same kind of pipeline through late data, failed runs, schema changes, and historical rebuilds.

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
