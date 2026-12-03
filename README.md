# Under the Hood: Data Engineering in Production

By [Dinesh Shankar](https://www.linkedin.com/in/dishanka)

A daily orders pipeline fails halfway through. You rerun it. The job turns green, but did any orders get counted twice?

## Why I am building this

I want to make the decisions behind production data systems easier to see and reason about. A green job tells us the run finished. To know whether the numbers are right, we have to understand what the pipeline read, what it wrote, and what happens when we run it again.

Under the Hood is the home for my writing on those decisions. My goal is to give data engineers a way to reason through a design review, a failed run, or a number that looks off.

## What to expect

Each topic starts with a real engineering question and uses a small scenario to work through it. We trace what happens to the data, where the design can fail, and what trade-offs come with the fix.

Here is one question we can follow all the way through a pipeline.

```mermaid
flowchart LR
    A["A batch of orders arrives"] --> B["The run writes some orders"]
    B --> C["The run fails"]
    C --> D["The same batch runs again"]
    D --> E["Is each order counted once?"]
```

## Start here

[**Building Reliable Data Pipelines**](./01-building-reliable-data-pipelines/README.md) follows a batch orders pipeline through eight production decisions. Start with what a single row means, then work through safe retries, late data, backfills, and how to check the result against the source.
