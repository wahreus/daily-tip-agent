# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sat, December 26, 2026]

### Benchmark the change, not just the system

Use benchmarking to quickly validate whether a component or service change is worth pursuing before you invest in broader load testing. Define a clear baseline, the test scenarios, and the metrics that matter to users, such as latency, throughput, and CPU utilization. Keep the benchmark workload synthetic and tailored to your application’s characteristics rather than relying on generic industry results. Run benchmarks early in the delivery pipeline so you can catch performance deviations faster and tie results back to each build. For bigger or riskier changes, pair the benchmark with load testing to see how the workload behaves under realistic production-like pressure. Track metrics over time so you can spot regressions and make architectural decisions with evidence.

**Why it matters:** Benchmarking gives you fast feedback on performance impact, which helps you avoid costly changes that do not improve the workload. When used alongside load testing, it helps you distinguish isolated component behavior from real-world production behavior.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
