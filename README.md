# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Saturday, December 12, 2026]

### Right-size from real usage, then automate the feedback loop

Review CPU and memory utilization before you resize anything, and focus on resources that are consistently underutilized over a meaningful window such as several weeks. Use tools like AWS Compute Optimizer and Cost Explorer recommendations to identify idle or oversized instances instead of choosing the largest instance by default. For workloads with predictable patterns, pair the analysis with automatic scaling so capacity tracks demand rather than sitting wastefully unused. If the workload supports it, consider changing instance size or type with minimal operational effort, including stop/start workflows when appropriate. Re-evaluate these decisions regularly, because workload behavior and AWS instance options both change over time.

**Why it matters:** Right-sizing helps you avoid paying for capacity you do not need while also reducing the risk of degraded performance from over- or under-provisioned resources. A regular review cycle plus automation makes those savings sustainable instead of a one-time optimization.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
