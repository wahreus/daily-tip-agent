# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Wednesday, December 9, 2026]

### Schedule and retire what sits idle

Reduce idle spend by combining right-sizing reviews with automatic shutdown and cleanup. For stable workloads, review rightsizing tools like AWS Compute Optimizer on a regular cadence to spot idle or underutilized instances and storage. For ephemeral workloads, use utilization metrics to find resources that are no longer needed, then remove them instead of letting them linger. Automate decommissioning with Auto Scaling or custom cleanup so excess capacity is terminated as demand drops. If parts of your environment follow predictable hours, use scheduled start/stop patterns for EC2 and RDS so you only pay for what you actually use. Also remember to clean up related assets such as unused images and volumes, not just the compute layer.

**Why it matters:** Idle resources quietly drive up cloud spend and increase operational clutter. Automating detection, shutdown, and cleanup keeps your environment lean while preserving the capacity you need when demand returns.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
