# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Friday, December 18, 2026]

### Cache the right data, then measure the hit rate

Use caching only for data and access patterns that benefit from fast reuse, such as frequently read data or expensive-to-scale backend lookups. Set a clear invalidation policy, like a TTL, so cached values stay fresh enough for your workload while still reducing pressure on the datastore. Avoid treating cache contents as durable source-of-truth data, especially for records that change frequently. Monitor cache hit rate and aim for 80% or higher; if you are below that, your cache may be too small or simply a poor fit for the workload. If the cache is serving as a shared layer, prefer a remote cache to avoid duplicate local copies and inconsistent responses across clients.

**Why it matters:** Good caching improves latency, throughput, and user experience while lowering backend load and cost. Clear expiration rules and hit-rate monitoring help prevent stale-data bugs and reveal whether the cache is actually paying off.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
