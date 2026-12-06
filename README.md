# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sunday, December 6, 2026]

### Ship in small, reversible steps

Prefer incremental deployments that keep the blast radius small and make rollback easy. Use techniques like feature flags, canary releases, rolling updates, traffic splitting, or blue/green deployments so a bad change affects only a small slice of users first. Pair each rollout with monitoring and clear rollback criteria, and automate the revert path so you are not relying on manual intervention during an incident. This approach lets you validate outcomes in production without committing the whole fleet to one change. It also makes it practical to release more often because each step is safer and easier to reason about.

**Why it matters:** Small reversible changes reduce the customer impact of defects and failures. They also shorten recovery time because you can back out a bad release quickly instead of coordinating an all-at-once emergency fix.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
