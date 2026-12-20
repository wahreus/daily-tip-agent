# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sunday, December 20, 2026]

### Make changes small, automated, and reversible

Treat production change management as a reliability practice, not just a release step. Prefer frequent, small changes over large quarterly batches so you can spot issues faster and reduce the blast radius. Automate deployments and patching so the same controlled steps are used every time, and use the same procedures in pre-production to catch problems before they reach users. Keep a documented rollback or fix-forward plan that is reviewed and tested before go-live, because reversibility is what makes change safer. Add monitoring and drift detection so you can quickly tell whether a change had the intended effect or introduced unintended state.

**Why it matters:** Small, automated, reversible changes lower deployment risk and make recovery faster when something goes wrong. They also improve auditability and confidence, since your team can verify what changed, detect drift, and respond consistently instead of relying on manual intervention.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
