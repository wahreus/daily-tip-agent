# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Thursday, December 10, 2026]

### Measure what the user feels, not just what the host does

Treat performance monitoring as a mix of infrastructure metrics and outcome metrics. Start with the platform signals that reveal bottlenecks, such as CPU, memory, disk I/O, and network traffic, but pair them with business or derived metrics like requests completed, orders processed, or latency at the API boundary. Use a centralized dashboard, such as CloudWatch, so you can compare trends across layers and spot whether a technical spike is actually affecting customer experience. Set alarms on the metrics that matter most, especially where thresholds indicate degradation or unusual behavior. If static thresholds are hard to define, consider anomaly detection to identify abnormal patterns and seasonal shifts. Review these metrics regularly and use retention policies so you can tune the workload without creating unnecessary monitoring cost.

**Why it matters:** Technical metrics alone can hide customer impact, while outcome-focused metrics surface issues earlier and support better prioritization. A balanced metric set helps you detect bottlenecks faster, respond before users are affected, and make performance tuning decisions based on real workload behavior.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
