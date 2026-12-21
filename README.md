# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Monday, December 21, 2026]

### Make cost ownership visible with tags, budgets, and regular reviews

For cloud financial management, assign cost attribution tags to every meaningful workload, project, or business unit so spend can be tracked back to the right owner. Use those tags to create both account-level and workload-level budgets, giving teams an early warning when actual spend drifts from plan. Then review cost reports on a regular cadence with engineering, finance, and business stakeholders to compare spend against outcomes and spot negative trends. Include shared infrastructure costs in the review so teams understand the real cost of delivering the workload. Pair these reviews with AWS Cost Explorer findings such as rightsizing recommendations and purchasing options for steady-state usage.

**Why it matters:** Clear cost ownership improves accountability and makes it easier to control waste before it grows. Regular budget and usage reviews help teams make better tradeoffs, reduce idle or underutilized resources, and align cloud spending with business value.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
