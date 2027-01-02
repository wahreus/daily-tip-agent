# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Saturday, January 2, 2027]

### Design smaller, loosely coupled components

Break your workload into components with clear, versioned interfaces instead of one tightly coupled codebase. Smaller components are easier to test, deploy, and evolve without forcing changes across the whole system. Where a direct response is not required, prefer asynchronous communication so components do not depend on each other’s immediate availability. Keep an eye on the most resource-hungry parts of the application and optimize those first, rather than adding capacity as the default response. Also retire any components that no longer provide value so the design stays lean over time.

**Why it matters:** Efficient software design reduces unnecessary dependencies, which lowers the risk that one change or failure will ripple through the whole workload. It also helps you improve performance with less resource consumption, making the system easier to scale and cheaper to run.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
