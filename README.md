# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Friday, January 1, 2027]

### Monitor the metrics that actually predict user impact

Don’t rely only on default infrastructure signals like CPU or memory; start by identifying the performance metrics that best reflect user experience and workload behavior. For most systems, that means combining compute indicators with service-level measures such as latency, error rate, throughput, and any business KPIs that show whether the workload is meeting its goals. Collect these metrics in one monitoring platform when possible, and keep enough history to spot trends, recurring issues, and sharp changes in behavior. Add custom metrics where the built-in ones do not capture the critical path or the customer-facing outcome. Use alarms on meaningful thresholds so you can react before users feel the impact. Revisit your monitoring set regularly as the application and its failure modes evolve.

**Why it matters:** The right performance metrics help you find bottlenecks earlier and prioritize improvements that matter most to customers. They also make incident detection and root-cause analysis faster by connecting technical signals to actual workload outcomes.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
