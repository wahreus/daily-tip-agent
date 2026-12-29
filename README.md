# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Tue, December 29, 2026]

### Monitor the whole path, not just the host

Use a layered monitoring approach that covers every component of the workload, not only the underlying infrastructure. Track key metrics, logs, and distributed traces so you can spot failures, performance drops, and root causes quickly. Add alarms for thresholds and significant events, and wire them to notifications and automated remediation where appropriate. Include synthetic checks for critical endpoints so you can verify customer-facing health independently of internal service status. Review your monitoring scope regularly to make sure new services, dependencies, and failure modes are still covered.

**Why it matters:** Workload health issues often show up first in application behavior, not in CPU or memory alone. Broad, end-to-end monitoring shortens detection time, improves troubleshooting, and helps you recover before users feel the impact.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
