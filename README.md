# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Monday, December 28, 2026]

### Prefer short-lived credentials for every workload path

Use temporary credentials for both human and machine identities wherever possible, and reserve long-term credentials only for the rare cases where they are truly unavoidable. In practice, that means federating users into AWS or assuming IAM roles instead of embedding access keys in apps, scripts, or CI/CD variables. If a workload still depends on a long-term secret, treat that as a refactoring target and replace it with role-based access or another temporary credential flow. For systems that must keep a long-term credential, isolate it behind a narrowly scoped role, limit where it can be used, and monitor for misuse. The safest credential is one you do not store, manage, or distribute in the first place.

**Why it matters:** Temporary credentials sharply reduce the blast radius of leakage, sharing, or theft because they expire automatically. They also make it easier to audit access and remove hidden dependencies on static secrets that tend to spread across code, configs, and operators.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
