# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sunday, December 13, 2026]

### Segment and inspect your network layers

Design your workload network as separate layers based on data sensitivity and access needs, rather than treating it as one flat network. Keep internet-facing components, internal application services, and data stores in distinct segments so each tier has only the access it truly requires. Add inspection points between those layers so traffic can be analyzed against expected patterns, not just ports and protocols. Use explicit allow/deny rules and tighten controls as traffic moves closer to sensitive systems. Automate these network protections so segmentation, inspection, and policy updates stay consistent as your environment changes.

**Why it matters:** A layered design reduces the blast radius of an attack and makes it harder for both external and internal threats to move laterally. Inspection and automation also improve detection and response, while lowering the chance that stale rules or ad hoc changes weaken your defenses.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
