# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Saturday, December 19, 2026]

### Automate the shutdown of idle capacity

Use autoscaling and scheduled start/stop policies to remove capacity when demand drops instead of leaving resources running idle. For workloads with predictable usage windows, stop and start EC2 or RDS instances on a schedule so you only pay for what you need during active hours. For variable demand, use Amazon EC2 Auto Scaling or Application Auto Scaling to decommission excess capacity automatically when utilization falls. If you have resources that are no longer needed or consistently underused, build a decommissioning workflow so they can be terminated safely and repeatably. Always validate any termination or scheduling automation in a non-production environment before rolling it out broadly.

**Why it matters:** Idle resources quietly drain budget and often hide in plain sight across accounts and Regions. Automating removal or suspension of unused capacity improves cost efficiency while reducing the operational burden of manual cleanup.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
