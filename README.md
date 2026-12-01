# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Tue, December 1, 2026]

### Centralize security logs into a dedicated archive

Route security-relevant logs from distributed workloads into standardized locations in a separate log archive account. Include sources such as CloudTrail, WAF, Elastic Load Balancing, and Route 53 so your security team can query one place instead of stitching together data from many accounts. Use cross-account permissions to keep the archive accessible for detection and investigation, while reducing the risk of log tampering in compromised workloads. Add lifecycle policies so old logs are archived or expired automatically, which helps control storage cost without sacrificing retention needs. If possible, integrate the archive with SIEM or other analysis tooling so correlation, visualization, and alerting can happen from the same trusted log store.

**Why it matters:** Centralized logging improves incident response because investigators can reconstruct activity faster and with less manual effort. It also strengthens security controls by separating evidence from the systems being monitored, making tampering harder and compliance reporting easier.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
