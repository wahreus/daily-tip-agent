# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Wednesday, December 30, 2026]

### Test at production scale, not a toy scale

Design load tests to mirror your production environment as closely as possible, including infrastructure, configuration, and realistic request patterns. Use synthetic or sanitized production data, and make sure the test covers the full workload rather than just a few isolated components. Define clear performance targets up front, such as latency, throughput, and scalability thresholds, so you know exactly what “good” looks like. Run scenarios that include average load, spikes, and sustained high traffic, and automate them in your delivery pipeline to catch regressions early. If you need to save cost, provision the test environment only for the duration of the test and tear it down afterward.

**Why it matters:** Realistic load tests reveal where your system will actually fail or slow down as demand grows. That lets you fix bottlenecks before customers experience outages or degraded performance, and it gives you a dependable baseline for scaling decisions.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
