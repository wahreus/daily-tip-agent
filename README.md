# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Friday, December 4, 2026]

### Replace low-utilization components with managed services

Review your workload for components that are doing too much administrative work relative to the value they deliver, especially databases, analytics platforms, and caches. Replacing self-managed infrastructure with AWS managed services such as Amazon RDS, Amazon Redshift, Amazon ElastiCache, Amazon Athena, or Amazon EMR can improve utilization because AWS operates these services at cloud scale. That typically reduces the operational burden on your team, including patching, upgrades, and day-to-day maintenance. It can also help you avoid running underutilized EC2 instances just to support supporting services. After identifying candidates, measure whether the managed option lets you right-size capacity more easily and remove excess hardware footprint. This is a practical sustainability win because higher utilization generally means less wasted infrastructure.

**Why it matters:** Managed services can lower the energy and resource cost per transaction by improving utilization and reducing excess capacity. They also free your team to focus on optimization and innovation instead of maintenance, which often leads to further sustainability improvements over time.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
