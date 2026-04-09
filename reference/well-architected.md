# AWS Well-Architected Framework (6 pillars)

Loaded on demand from SKILL.md §3. Use these six pillars as the scaffold for `review` mode. GCP equivalents noted where the pattern meaningfully differs.

## Operational Excellence

- Runbooks, observability, deployment safety, game days, post-incident learning.
- Signals to look for: CloudWatch + X-Ray coverage, alarm→runbook linkage, deploy automation, IaC drift, on-call rotation health.
- **GCP:** Cloud Operations (Logging/Monitoring/Trace), Cloud Deploy, SRE-style error budgets are first-class.

## Security

- Identity (least privilege), data protection (encryption at rest/in-transit), detective controls, incident response.
- Signals: IAM wildcard audit, KMS coverage, VPC endpoints vs public egress, GuardDuty/Inspector findings, secrets in SSM/Secrets Manager (not env vars or code).
- **GCP:** hierarchical IAM at folder/project level, Cloud KMS, VPC Service Controls (stronger boundary model than AWS), Security Command Center.

## Reliability

- Fault isolation, recovery, horizontal scaling, change management.
- Signals: multi-AZ posture, RTO/RPO claims vs backup reality, quota headroom, blast radius of single-region failure.
- **GCP:** regional vs zonal resources are explicit in product naming (e.g. regional GKE clusters); global LBs are anycast by default.

## Performance Efficiency

- Right-sized compute, data access patterns, caching, network locality.
- Signals: CPU/memory utilization at p95 (not average), DB index usage, cache hit ratio, cross-AZ data transfer cost.
- **GCP:** Cloud Run and Lambda both scale to zero; cold-start behavior is workload-dependent (runtime, image size, init code, Lambda SnapStart for JVM) — measure before recommending `min-instances` or provisioned concurrency. Spanner changes the math on globally consistent writes.

## Cost Optimization

- Right-sizing, purchase options (Savings Plans / RIs / CUDs), lifecycle policies, idle-resource hunting.
- Signals: on-demand vs committed mix, idle NAT/ELB, unattached EBS/PDs, gp2→gp3 migration, S3 storage class tiering, egress patterns.
- **GCP:** On GCE, Sustained Use Discounts apply automatically. CUDs (resource-based or spend-based) are the primary discount lever across most other GCP services (Cloud Run, GKE, Cloud SQL, BigQuery). Do not assume automatic discounts outside GCE.

## Sustainability

- Workload efficiency, region choice, managed services over self-run.
- Signals: utilization floors, idle non-prod environments, Graviton/ARM adoption, scheduling non-prod off-hours.
- **GCP:** carbon-free energy % is published per region — use it as a tiebreaker when latency and cost are close.
