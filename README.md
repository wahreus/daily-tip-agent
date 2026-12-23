# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Wednesday, December 23, 2026]

### Make ORRs a repeatable gate, not a one-time checklist

Use an operational readiness review before major releases to validate that the team, procedures, and automation are ready to support the workload in production. Build the ORR around a checklist that covers architectural choices, operational processes, event handling, and release quality, and keep refining it from post-incident learnings. Include practical items like runbooks, recovery objectives, monitoring coverage, tagging consistency, and who is on point for support. Treat the review as a self-service certification step so teams can prove they can safely operate the system before customers feel the impact. If a deployment or process change fails the review, fix the gap before you ship rather than assuming you can handle it later.

**Why it matters:** ORRs help surface operational risk early, when fixes are cheaper and less disruptive. They also create a feedback loop that turns incidents into stronger release and support practices, which improves reliability over time.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
