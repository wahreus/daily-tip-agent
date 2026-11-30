# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Mon, November 30, 2026]

### Prefer short-lived role sessions over static keys

Use temporary security credentials for AWS API and CLI access whenever possible, especially for workloads and automation. Replace hard-coded access keys with IAM roles, federation, or role assumption so credentials expire automatically after a short session. For systems running outside AWS, use AWS IAM Roles Anywhere or a controlled token vending approach instead of distributing long-term secrets broadly. If you must keep a long-term credential for a specific integration, restrict it to the minimum required action, such as `AssumeRole` for one role, and tightly scope the trust policy. Pair this with monitoring for unusual use and periodic rotation of any remaining long-term credentials.

**Why it matters:** Short-lived credentials reduce the blast radius if a secret is exposed, because the token becomes useless quickly. They also reduce operational overhead by removing many manual rotation and storage tasks, while making it easier to enforce least privilege and detect misuse.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
