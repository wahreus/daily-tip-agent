# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sunday, December 27, 2026]

### Put protection at the edge, not just at the origin

Use CloudFront or Global Accelerator as the first layer of defense for internet-facing workloads, then add AWS WAF for application-layer filtering and AWS Shield for DDoS protection. CloudFront can absorb and cache a large share of requests at edge locations, which reduces pressure on your origin and improves availability. If your application serves dynamic traffic, consider CloudFront Origin Shield to create an extra shield between edge locations and the origin. For high-risk or high-traffic services, enable Shield Advanced to get stronger protection against larger or more complex attacks. Keep your security posture layered so that inspection, allow/deny decisions, and throttling happen before traffic reaches sensitive resources.

**Why it matters:** Edge protection reduces the volume of malicious and unnecessary traffic that ever reaches your workload, which improves resilience and can lower operating load. It also gives you more time and control to detect, absorb, and respond to attacks before they impact application availability.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
