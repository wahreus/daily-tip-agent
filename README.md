# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Saturday, December 5, 2026]

### Treat backups as a protected recovery system

Encrypt backups by default and make sure access to backup data is more restrictive than access to the source workload. For critical systems, place backups in a logically separate or air-gapped vault so a compromise of production does not automatically expose recovery data. Add immutability controls, such as Vault Lock where appropriate, to reduce the risk of deletion or tampering. Regularly run restore tests to verify that backups are both intact and actually recoverable after an incident. If the workload is especially sensitive, use multi-party approval for recovery operations so no single actor can restore data without oversight.

**Why it matters:** Backups only help if they survive the same failure, attack, or misconfiguration that hit production. Strong separation, encryption, immutability, and validation improve confidentiality and make recovery more reliable when you need it most.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
