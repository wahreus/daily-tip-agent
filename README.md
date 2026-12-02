# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Wednesday, December 2, 2026]

### Design for the workload, not a default pattern

When selecting an architecture, start with the workload’s functional requirements and then compare candidate designs against the AWS Well-Architected pillars. The best fit is often a mix of approaches, not a single standard pattern, because different features can improve performance, cost, reliability, or operations in different ways. Use data from your current or proposed design to evaluate resource choices, and revisit those choices regularly as cloud services evolve. Be prepared to make deliberate trade-offs, such as using caching or relaxing consistency, when they clearly improve the outcome for the workload. If you need deeper guidance, involve architecture experts or AWS resources early rather than locking in a design too soon.

**Why it matters:** Architecture selection shapes long-term agility, risk, and cost. A workload-first approach helps you avoid overengineering while still meeting security, reliability, and performance goals.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
