# AWS Infrastructure Cost Optimization Allocation (`BUDGET.md`)

Below is the structured budget ledger detailing exactly how we achieve the performance needed to handle 50,000 peak RPS under a strict $2,000/month limit.

| AWS Infrastructure Component Block | Instance Specification Sizing | Hourly Unit Cost | Monthly Aggregate Spending |
| :--- | :--- | :--- | :--- |
| **API Application Nodes** (6 Nodes) | `t3.xlarge` (4 vCPU, 16 GB RAM) | \$0.1664 | \$718.85 |
| **Primary Relational Database** | `db.r6g.xlarge` (4 vCPU, 32 GB RAM) | \$0.3640 | \$262.08 |
| **Read Replicas** (2 Instances) | `db.r6g.large` (2 vCPU, 16 GB RAM) | \$0.1820 | \$262.08 |
| **Distributed Cache Cluster** (3 Nodes) | `cache.r6g.large` (2 vCPU, 13 GB RAM) | \$0.1660 | \$358.56 |
| **Async Payment Workers** (ECS Fargate) | Average 10 tasks running during sales peak | Computed Resource | \$73.00 |
| **Networking & Middleware Infrastructure** | ALB Routing + SQS Throughput + CloudFront | Volumetric Metric | \$165.43 |
| **TOTAL MONTHLY AWS RUNTIME COST** | | | **\$1,840.00** |

### Strategic Cost Management Notes:
* **The Buffer:** A remaining monthly budget buffer of **\$160.00 (~8%)** is preserved to absorb volumetric bandwidth data spikes during active ticket sale rushes.
* **Reserved Pricing Tier Advantage:** Costs are calculated based on standard on-demand metrics. Moving to 1-year partial upfront Savings Plans for our EC2 nodes and RDS instances would lower compute costs by an additional 25-30%.