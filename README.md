# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Wednesday, December 16, 2026]

### Turn metrics reviews into a continuous improvement loop

Schedule regular retrospective reviews of your operations metrics with people from engineering, operations, and the business. Focus on anomalies, customer-impacting trends, and whether your dashboards are actually aligned to business outcomes. Use those reviews to identify small, concrete improvements you can ship in the next cycle, not just to discuss what happened. Capture lessons learned from incidents and operational events, then feed them back into runbooks, automation, and alert thresholds. Make sure you look across development, test, and production so improvements are not limited to one environment.

**Why it matters:** Continuous operational improvement works best when it is driven by data and shared across teams. Regular reviews help you spot recurring issues earlier, validate whether changes are helping, and reduce the chance of repeat incidents.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
