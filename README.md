# Under the Hood: Data Engineering in Production

*By [Dinesh Shankar](https://www.linkedin.com/in/dishanka)*

A pipeline can finish on time and still publish a number nobody should trust. Under the Hood looks at the engineering decisions behind numbers people rely on, from what a row means to how a system recovers from a failure.

## Start here

[**Edition 01 · Building Reliable Data Pipelines**](01-building-reliable-data-pipelines/README.md) is underway. We start with batch pipelines because the same decisions show up in almost every data system. Follow an order from its first appearance in a report through late arrivals, retries, and backfills.

[Read Episode 01 · Data grain and identity](01-building-reliable-data-pipelines/02-grain-and-identity/README.md)

## What comes next

Next in this edition is partitioning. If an order was placed on Monday and arrived on Tuesday, which day should own the data? From there, we’ll look at picking up changes, running jobs safely again, and checking the result against the source.

Beyond batch pipelines, two questions I want to explore are how a lakehouse table handles competing writes and what a distributed job has to redo when a worker fails. Those are directions for future editions.

## About me

I love talking about data engineering. Working with teams moving data between platforms and figuring out who should own it gave me plenty to stay curious about.

The views here are my own. If you spot an error or have a different take, [open an issue](https://github.com/dineshshan10/under-the-hood/issues) or reach out.
