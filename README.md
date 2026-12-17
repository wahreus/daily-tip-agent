# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Thursday, December 17, 2026]

### Use separate AWS accounts as your primary isolation boundary

Design your AWS environment so production, non-production, shared services, and high-risk workloads live in different member accounts under AWS Organizations. Keep the management account free of workload resources, and use it only for organization-level administration. Group accounts into organizational units so you can apply consistent guardrails and inherited controls at the OU level. This structure reduces blast radius, improves access control, and makes billing and service limits easier to manage. It also helps you avoid mixing workloads with different sensitivity levels in the same account. If a workload grows or needs stricter isolation, move it into its own account rather than trying to manage separation only with tags or permissions.

**Why it matters:** Account-level separation is one of the strongest boundaries AWS gives you for security, billing, and operations. It lowers the impact of accidental access or misconfiguration and makes centralized governance much easier to enforce.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
