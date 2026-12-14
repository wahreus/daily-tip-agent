# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Monday, December 14, 2026]

### Make performance reviews a recurring, cross-team habit

Set a regular cadence to review workload and operational metrics, not just after incidents. Use those reviews to spot trends, validate whether changes improved performance, and identify optimization work that should be added to the backlog. Bring in participants from different teams so you get a fuller view of business impact, operational constraints, and likely follow-up actions. Tie the review frequency to factors like workload criticality, cost, complexity, and how often the system changes. Document what you find, the root causes, and the corrective actions so each review improves the next one. Treat the review itself as an evolving process, not a one-time meeting.

**Why it matters:** Regular performance reviews help you catch inefficiencies and anomalies before they become outages or expensive surprises. They also create a disciplined feedback loop that turns operational data into measurable improvements, better prioritization, and stronger reliability.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
