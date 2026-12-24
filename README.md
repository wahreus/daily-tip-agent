# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Thursday, December 24, 2026]

### Make security ownership part of every team’s operating model

Assign clear security decision-making responsibilities to the teams that build and run each workload, instead of routing every security choice through a central team. Give builder teams the training, guardrails, and escalation paths they need to make good security decisions early in design and development. Keep a security team involved for review and validation, but treat them as enablers rather than the sole owners of security outcomes. Make ownership explicit for applications, platforms, infrastructure, and security processes so there is no ambiguity about who acts when a risk appears. If needed, embed security expertise into product teams or create a lightweight operating mechanism that helps teams request exceptions and changes quickly. This approach works best when ownership is recorded and reviewed regularly, not left as an informal expectation.

**Why it matters:** Clear ownership leads to faster, higher-quality security decisions and reduces the chance that risks are discovered too late. It also strengthens accountability across teams, which improves both security posture and operational performance.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
