# Example: Multi-tenant SaaS on GCP

A B2B SaaS product running on GCP, multi-region for latency and compliance. Cloud Run + Cloud SQL + Memorystore + Pub/Sub. Paste into `/cloud-architect review`, or try `/cloud-architect tradeoffs Cloud Run vs GKE Autopilot` to explore a migration question.

```yaml
stack_context:
  cloud_provider: gcp
  regions: [us-central1, europe-west1]

  compute:
    - name: api-gateway
      type: cloud-run
      size: 2 vCPU / 4GB, concurrency=80, min=2, max=100
      replicas: autoscales on concurrency
      req_per_min: 18000 (us-central1), 6000 (europe-west1)
      mean_latency_ms: 95
      p95_latency_ms: 220
      utilization:
        cpu_p95: 62%
        memory_p99: 58%
      notes: min-instances=2 per region to avoid cold starts; JWT verification in-process

    - name: tenant-worker
      type: cloud-run
      size: 1 vCPU / 2GB, concurrency=1, min=0, max=50
      replicas: autoscales on request
      req_per_min: n/a (triggered from Pub/Sub push)
      mean_latency_ms: 2100
      p95_latency_ms: 4500 (heavy per-tenant jobs)
      utilization:
        cpu_p95: 85% (CPU-bound; that's why concurrency=1)
        memory_p99: 72%
      notes: concurrency=1 because jobs are CPU-bound; min=0 so it cold-starts often

    - name: billing-service
      type: cloud-run
      size: 1 vCPU / 2GB, concurrency=40, min=1, max=10
      replicas: autoscales
      req_per_min: 600
      mean_latency_ms: 160
      p95_latency_ms: 380
      utilization:
        cpu_p95: 35%
        memory_p99: 48%
      notes: calls Stripe webhooks; single-region (us-central1 only)

  data_stores:
    - name: app-db-primary
      type: cloud-sql-postgres
      size: db-custom-8-32 (us-central1), 1 read replica in europe-west1
      connections: max_connections 400, no connection pooler yet
      hot_keys: accounts, documents, audit_log
      read_rps: ~1800
      write_rps: ~300
      notes: audit_log is append-only and growing 50GB/month

    - name: tenant-metadata
      type: firestore
      size: native mode
      connections: n/a
      hot_keys: tenants, feature_flags
      read_rps: ~200
      write_rps: ~20

  caches:
    - name: session-cache
      type: memorystore-redis
      size: standard tier, 5GB (us-central1 only)
      hit_ratio: 88%
      eviction_policy: allkeys-lfu

  queues_streams:
    - name: tenant-jobs
      type: pubsub
      depth: ~20 steady, occasional spikes to 2000 during imports
      consumers: tenant-worker (push subscription)
      producer_rps: ~80 peak (from import triggers)
      consumer_rps: ~20 during cold-start fan-in, ~80 once warm

    - name: audit-events
      type: pubsub
      depth: <10
      consumers: BigQuery subscription (direct)
      producer_rps: ~500
      consumer_rps: ~500 (direct BigQuery subscription — managed fan-out)

  networking:
    edge: cloud-cdn + global https lb
    vpc_layout: shared VPC, regional subnets, private service connect to Cloud SQL
    egress: default; no VPC-SC yet

  known_bottlenecks:
    - "tenant-worker cold starts make heavy imports feel slow to users"
    - "Cloud SQL read replica lag spikes during audit_log archival jobs"
    - "europe-west1 users occasionally hit 500ms+ latency for writes (cross-region to primary)"

  slo_targets:
    availability: 99.9%
    p95_latency: 400ms (api-gateway), 10s (tenant-worker jobs)
    error_budget: 43.2 min/month

  cost_context:
    monthly_budget: $18000
    current_spend: $14200
```

**Try it with:**

- `/cloud-architect review` — expect RISK on Reliability (single-region primary for a multi-region product) and WATCH on Performance Efficiency (tenant-worker cold starts, no connection pooler).
- `/cloud-architect propose cold-start mitigation for tenant-worker` — should weigh `min-instances > 0` vs accepting cold starts vs splitting the workload, with the cost delta computed.
- `/cloud-architect tradeoffs Cloud SQL read replica in EU vs full multi-region Spanner` — classic availability-vs-cost-vs-complexity analysis.

---

## Sample output: `/cloud-architect tradeoffs Cloud SQL read replica in EU vs full multi-region Spanner`

The skill should produce output in the tradeoff-table shape from SKILL.md §2. Numbers cite Stack Context, the decisive factor is named.

### Context summary

`app-db-primary` is `db-custom-8-32` in us-central1 with one read replica in europe-west1 (already deployed). Current workload: `~1800 read / ~300 write rps`. `known_bottlenecks` names: (a) EU users hit 500 ms+ on writes because writes cross-region to us-central1, (b) replica lag spikes during `audit_log` archival. SLO: 99.9% availability, 400 ms p95 on `api-gateway`. Budget $18000/month, current spend $14200/month — **$3800/month headroom**.

The question is whether to expand the current "EU replica for reads" architecture, or migrate to Spanner for true multi-region writes.

### Option A — Expand Cloud SQL: add a second EU read replica and a write-proxy pattern

Keep Cloud SQL Postgres. Add a second read replica in europe-west1 for read scaling; route EU writes through a thin application-side "write queue" that batches and forwards to us-central1 asynchronously. Accept eventual consistency on EU-originated writes.

### Option B — Migrate app-db-primary to Spanner multi-region

Replace Cloud SQL with Spanner in a multi-region config (e.g. `nam-eur-asia1` or `nam3`). Writes go to the nearest leader quorum; reads are strongly consistent everywhere. Rewrite application DAL for Spanner's dialect (Postgres dialect supported since 2022, but not full parity).

### Tradeoff table

| Dimension | Option A: Expand Cloud SQL | Option B: Spanner multi-region |
|---|---|---|
| **Cost** | +1 read replica `db-custom-8-32` ≈ **$420/month** *(assumption: GCP public list price, europe-west1, committed 1yr; verify against account billing)*. Write-queue infra (Pub/Sub + Cloud Run forwarder) ≈ **$50/month** *(assumption: list price at current producer_rps)*. **Total ≈ +$470/month.** Fits the $3800 headroom comfortably (from `cost_context`). | Spanner multi-region (`nam3`, 3 nodes minimum) ≈ **$3000/month** at 3 nodes, growing ~$1000/node *(assumption: GCP public list price for `nam3` config; verify against account billing)*. Storage ~$0.50/GB/month. For this workload, minimum ≈ **$3000–$4500/month** on top of migration cost. Consumes most of the $3800 headroom at steady state. |
| **Operational burden** | Low. Familiar Postgres, existing tooling, existing IaC. Read replicas are a managed-service primitive. | High. New SQL dialect, new query-plan behavior, new backup/export story, new auth model. Team must build a Spanner competency. No existing muscle memory. |
| **Performance ceiling** | Writes forever cross-region from EU (best case ~100 ms RTT + Postgres commit latency). Reads scale linearly with replicas. Replica lag remains a risk during bursts. | Multi-region writes at ~5–15 ms with the leader nearby. No replica lag concept. Strong consistency globally. Horizontal scale is automatic. Higher absolute ceiling. |
| **Failure modes** | us-central1 primary failure = full write outage until manual failover (Cloud SQL HA is zonal, not regional). Known failure mode. | Spanner survives full region failure with no manual intervention (in multi-region configs). Different failure surface — quorum loss scenarios, but automatic recovery. |
| **Lock-in** | Moderate. Postgres is portable; Cloud SQL specifics (IAM auth, backups) require rework to leave. | **High.** Spanner is GCP-only. No drop-in migration path back to Postgres without a rewrite. |
| **Migration complexity** | **S–M.** Add replica (1-line Terraform), build write-queue path (~2-3 week service), test failover. Backward compatible — old path stays working during rollout. | **L.** Dialect rewrite for any non-trivial SQL, DAL refactor, data migration from 50GB+/month `audit_log`, end-to-end test suite rewrite for consistency semantics, CI/CD changes for Spanner schema migrations. Multi-month. |
| **Team skill fit** | High. Team already runs Postgres. | Low. No Spanner experience per Stack Context — would be starting from zero. |

### Recommendation

**Pick Option A — expand Cloud SQL with a second EU replica and a write-queue pattern — given this Stack Context.**

**Decisive factor:** migration complexity against cost headroom. Option B consumes ~80% of the available monthly headroom at steady state *before* counting the multi-month engineering cost of the dialect rewrite. Option A solves the two *actual* known bottlenecks (EU write latency via the write-queue, read scaling via the replica) for ~$470/month and ~3 weeks of work, while preserving the option to migrate to Spanner later if traffic truly demands multi-region writes with strong consistency.

**What Option A gives up:** strong consistency on EU-originated writes. If the product has a compliance or correctness requirement that forbids eventual consistency on write paths (e.g. financial transactions where read-your-writes must hold globally), Option A fails that requirement and the answer flips to B. **Stack Context does not name such a requirement.** If the user confirms no hard strong-consistency requirement on EU writes, ship A; if the user surfaces one during the conversation, re-run this analysis with that constraint pinned.

**What Option B gives up:** budget headroom, team familiarity, and roughly 3+ months of engineering capacity that could otherwise ship features.
