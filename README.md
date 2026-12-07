# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Monday, December 7, 2026]

### Match capacity to the shape of demand

Use a demand-based scaling strategy so your infrastructure expands during spikes and contracts when traffic drops. For unpredictable load, target tracking or step scaling can automatically add or remove capacity based on metrics like CPU, request rate, or latency. For predictable patterns, schedule-based or predictive scaling helps align supply with known daily or weekly trends. Keep an eye on how quickly new capacity must come online, because the best policy is only effective if it can respond fast enough. Also make sure scale-in is part of the plan so you do not leave excess capacity running after the peak passes.

**Why it matters:** Matching supply to demand helps avoid both throttling during busy periods and wasted spend during quiet periods. It also improves resilience by making sure you can absorb load changes and resource failures without manual intervention.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
