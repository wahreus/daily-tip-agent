# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Thursday, December 31, 2026]

### Plan for hub-and-spoke connectivity and future IP growth

When designing network topology, prefer a hub-and-spoke model over a many-to-many mesh so routing stays simpler and easier to operate as your environment grows. If you connect multiple VPCs or on-premises networks, use a central transit hub and only create routes between networks that actually need to communicate. Make sure your VPC CIDR blocks do not overlap, and size them generously enough for future expansion across subnets and Availability Zones. If you expect uncertain growth, choosing larger CIDR ranges up front can reduce the risk of painful re-addressing later. For hub subnets, keep the attachment subnets small and isolated so you preserve address space for workloads. Consider dual-stack IPv6 for private subnets that host many ephemeral instances or containers.

**Why it matters:** A clear topology reduces routing complexity, operational overhead, and the chance of accidental connectivity between unrelated workloads. Planning IP space early also prevents future reconfiguration work that can disrupt production.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
