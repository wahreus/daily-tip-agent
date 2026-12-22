# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Tuesday, December 22, 2026]

### Build a closed-loop improvement cadence

Treat continuous operational improvement as a repeatable loop: gather feedback from incidents, metrics, and routine operations; review it with both engineering and business stakeholders; then turn the highest-value findings into tracked actions. Use dashboards and retrospectives to separate immediate signals from longer-term trends, so you can spot recurring issues instead of reacting to each event in isolation. Document lessons learned in runbooks or playbooks, and update scripted responses when the same class of issue keeps appearing. Make a habit of dedicating small, regular cycles to improvement work rather than waiting for a major outage or annual review. That steady cadence helps you validate whether changes actually reduced risk or operational toil.

**Why it matters:** Continuous improvement works best when it is built into everyday operations, not treated as a side project. A closed loop helps teams learn from real events, prioritize the right fixes, and prevent repeat incidents.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
