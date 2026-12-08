# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Tuesday, December 8, 2026]

### Treat operations procedures like versioned code

Define your routine operational tasks, alarms, and deployment steps as code so they can be reviewed, tested, and reused across environments. Keep runbooks for predictable activities and playbooks for incident response, and update them alongside the systems they operate. Use automated delivery pipelines and templated environments to reduce manual intervention and make changes repeatable. Before promoting a change, validate it in test or sandbox environments and include a rollback path so you can reverse it safely. This approach helps you manage workload, infrastructure, policy, and operations with the same discipline you apply to application code.

**Why it matters:** Operations as code improves consistency, auditability, and team reuse while reducing human error from manual changes. It also makes it easier to experiment safely, recover from failures, and meet governance and compliance requirements.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
