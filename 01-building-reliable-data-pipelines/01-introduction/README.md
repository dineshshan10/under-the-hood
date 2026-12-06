# 01 · Introduction

A batch job can finish on time and still give readers a number they cannot trust. Building Reliable Data Pipelines is about the decisions that determine whether that number is correct.

## Understand

The edition starts with what one row represents and follows that decision through partitioning, incremental processing, retries, and backfills.

We use a [shared TPC-H dataset in DuckDB](../00-setup/README.md) so you can explore those ideas locally with the same tables.

## Explore

Imagine a daily order report that finishes every morning. An order placed on Monday arrives after Tuesday morning’s run. The job succeeded, but Monday’s reported total is missing that order.

Consider two outputs for the same order. One groups by the day the order was placed. The other counts records received on each processing day. The same late order belongs to a different day in each output.

## Think

- Which date should drive each report, and who relies on that definition?
- If Monday’s total needs a correction, what inputs and outputs should you revisit?
- If the correction runs twice, how would you check that the order was counted once?

[Next · Data grain and identity](../02-grain-and-identity/README.md) · [Back to the edition roadmap](../README.md)
