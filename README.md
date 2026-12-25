# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Friday, December 25, 2026]

### Automate and validate every change before production

Treat change management as a controlled release process, not a manual handoff. Use a CI/CD pipeline to automate deployments, tests, and anomaly detection so you can catch issues before they reach customers. Keep production rollouts safe with techniques like canary, blue/green, traffic splitting, or feature flags, which limit blast radius if something goes wrong. Test changes in pre-production using the same steps, controls, and configuration you use in production so your validation is realistic. Make rollback part of the release design and verify that monitoring can tell you whether a rollback is needed or has already happened.

**Why it matters:** Automated, validated changes reduce human error and help you detect problems earlier in the release process. Safe rollout patterns and rollback readiness keep incidents smaller and make recovery faster when a defect slips through.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
