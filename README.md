# 🤖 Daily Tip Agent

An AI agent that posts one AWS Well-Architected best-practice tip per day into this `README.md`.

The project uses Retrieval-Augmented Generation (RAG) over a committed SQLite vector index built from the [AWS Well-Architected Framework](https://docs.aws.amazon.com/pdfs/wellarchitected/latest/framework/wellarchitected-framework.pdf).

<!-- TIP_OF_THE_DAY_START -->

## Tip of the day [Sunday, November 29, 2026]

### Design for horizontal elasticity, not manual resizing

Treat horizontally scalable components as replicas that can be added or removed behind a load balancer, rather than as fixed capacity that you resize by hand. Make sure the component is actually suitable for automatic scaling: identical EC2 instances, ECS tasks, EKS pods, and similar replicated resources are the best candidates. For container workloads, plan for both service-level scaling and cluster-level scaling so the platform can add capacity when replicas increase. Use target-tracking, predictive, or scheduled scaling to match demand patterns, and test that the workload behaves correctly during both scale-out and scale-in events. Avoid keeping extra capacity after a spike; let the autoscaling system return resources to normal when load drops.

**Why it matters:** Horizontal scaling helps you match supply to demand without overprovisioning, which improves cost efficiency and resilience. It also reduces operational burden by replacing manual scaling with repeatable automation that can respond quickly to real traffic changes.

<!-- TIP_OF_THE_DAY_END -->

## How it works

A scheduled GitHub Actions workflow runs `src/update_readme.py` once per day.

The script selects a topic from `src/topics.py`, then generates a new best-practice tip by using an AI agent with access to the local SQLite vector index in `storage/well_architected_index.sqlite`.

The agent searches the index, retrieves relevant source material, and writes one practical tip grounded in the retrieved material. The script then updates only the marked tip section in `README.md`, saves the tip as a dated Markdown file in `tips/`, and commits the change back to the repository.
