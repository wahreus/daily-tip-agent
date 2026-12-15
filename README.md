# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Tuesday, December 15, 2026]

### Make decommissioning a routine, not an exception

Set up a standard process to regularly find and remove unused resources such as idle volumes, snapshots, Elastic IPs, AMIs, and abandoned environments. Use periodic audits for steady workloads, and for changing or short-lived workloads, tie cleanup checks to lifecycle events like end-of-life, replacement, or stack teardown. Before deleting anything, verify the resource is not still in use by another team or workload, and make tagging part of the process so ownership is clear. Automating discovery and cleanup with tools like AWS Config, Systems Manager, or Trusted Advisor checks helps you stay consistent and avoid manual drift. The goal is to make decommissioning an expected operational step, not a one-off cleanup project.

**Why it matters:** Unused resources quietly add cost, create operational clutter, and can increase risk if they are left unmanaged. A repeatable cleanup process improves cost efficiency and keeps your environment easier to understand, govern, and secure.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
