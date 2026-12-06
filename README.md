# Under the Hood: Data Engineering in Production

*By [Dinesh Shankar](https://www.linkedin.com/in/dishanka)*

A pipeline can finish on time and still publish a number nobody should trust. Under the Hood looks at the engineering decisions behind numbers people rely on, from what a row means to how a system recovers from a failure.

## Series 1 · Building Reliable Data Pipelines

[**Building Reliable Data Pipelines**](01-building-reliable-data-pipelines/README.md) is the first series in Under the Hood. It follows a batch pipeline from defining what an order row means through late arrivals, retries, and backfills.

[Read Episode 01 · Data grain and identity](01-building-reliable-data-pipelines/02-grain-and-identity/README.md)

## Next in Series 1

Next in this edition is partitioning. If an order was placed on Monday and arrived on Tuesday, which day should own the data? From there, we’ll look at picking up changes, running jobs safely again, and checking the result against the source.

## More series to come

Under the Hood will continue beyond batch pipelines. In future series, I want to explore how lakehouse tables handle competing writes and what distributed jobs need to redo when a worker fails.

## About me

I love talking about data engineering. Working with teams moving data between platforms and figuring out who should own it gave me plenty to stay curious about.

The views here are my own. If you spot an error or have a different take, [open an issue](https://github.com/dineshshan10/under-the-hood/issues) or reach out.
