# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Friday, December 11, 2026]

### Optimize delivery at the edge

Use Amazon CloudFront as your first line for content delivery so more requests are served from edge caches instead of your origin. Focus on improving cache hit ratio by choosing cache behaviors and TTLs that match how your content changes, and use Origin Shield when you need an extra caching layer to reduce origin load. For dynamic or personalized responses, consider Lambda@Edge to customize content closer to users without sending every request back to the origin. If you operate globally, combine CloudFront with routing choices that keep users close to the best path and reduce latency. Review traffic patterns regularly so you can tune caching, invalidation, and failover settings as your usage changes.

**Why it matters:** Better edge delivery lowers latency for users and reduces the amount of traffic your origin must handle. That usually improves availability, cuts infrastructure strain, and makes performance more consistent across regions.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
