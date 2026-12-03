# Under the Hood: Data Engineering in Production

*An engineering series by [Dinesh Shankar](https://www.linkedin.com/in/dishanka)*

> The job succeeded. What would make you trust the number it produced?

I am Dinesh, a senior data engineer. I am building Under the Hood to explain the decisions that are easy to miss when a pipeline runs as expected. Those decisions become visible when data arrives late, a retry runs twice, or two reports disagree.

This is the home for my series on how production data systems behave. I start with a question you might hear in a design review or an incident, then use a small example to make the mechanics and trade-offs visible.

**[Start with Building Reliable Data Pipelines →](./01-building-reliable-data-pipelines/README.md)**

## What we will work through

Imagine a daily orders report. One order comes in a day late. Another appears on three rows. Then yesterday’s job has to run again. What should change in the report, and how would we prove the new total is right?

- **Start with one row.** What does it represent? What identifies it? Where should it land?
- **Follow what changes.** How does a batch pick up new records, handle a safe retry, or correct a published total when an order arrives late?
- **Keep history trustworthy.** How do readers handle a schema change? How do we rebuild old data and reconcile it with the source?

The [topic guide](./01-building-reliable-data-pipelines/README.md) lays out all eight questions in the order we will explore them. We start with **data grain and identity**, using one order that legitimately appears on multiple rows.

## Find your way in

- **New to data engineering?** Follow one order through the pipeline and see why getting the meaning of a row right matters.
- **Building pipelines today?** Take the questions about retries, late data, and backfills into the next pipeline you design or debug.
- **Reviewing designs across teams?** Use the scenarios to probe the guarantees a design makes, the failure modes it leaves open, and the evidence that would change your mind.
