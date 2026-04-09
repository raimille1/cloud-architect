# Example: E-commerce on AWS (pre-peak season)

A mid-sized e-commerce site running on AWS, approaching its peak traffic window. Classic three-tier with async order processing. Paste the block below into a `/cloud-architect review` or `/cloud-architect bottleneck` prompt.

```yaml
stack_context:
  cloud_provider: aws
  regions: [us-east-1]

  compute:
    - name: web-frontend
      type: ecs-fargate
      size: 1 vCPU / 2GB
      replicas: 6 min / 30 max
      req_per_min: 48000
      mean_latency_ms: 75
      p95_latency_ms: 180
      utilization:
        cpu_p95: 58%
        memory_p99: 62%
      notes: target tracking on CPU 60%; cold scale-out ~90s

    - name: api-orders
      type: ecs-fargate
      size: 2 vCPU / 4GB
      replicas: 4 min / 20 max
      req_per_min: 12000
      mean_latency_ms: 165
      p95_latency_ms: 420
      utilization:
        cpu_p95: 55%
        memory_p99: 70%
      notes: writes to Aurora, publishes to SQS

    - name: checkout-service
      type: ecs-fargate
      size: 2 vCPU / 4GB
      replicas: 3 min / 12 max
      req_per_min: 2400
      mean_latency_ms: 310
      p95_latency_ms: 780
      utilization:
        cpu_p95: 40%
        memory_p99: 55%
      notes: calls Stripe + inventory API; external dependency is the long pole

    - name: worker-order-processor
      type: ecs-fargate
      size: 1 vCPU / 2GB
      replicas: 4
      req_per_min: n/a (queue consumer — see consumer_rps on order-events)
      mean_latency_ms: n/a (per-message, not per-request — measured as message-processing time, not HTTP latency)
      p95_latency_ms: n/a (same reason)
      utilization:
        cpu_p95: 48%
        memory_p99: 65%
      notes: consumes order-events SQS queue

  data_stores:
    - name: aurora-primary
      type: aurora-postgres
      size: db.r6g.2xlarge (1 writer, 1 reader)
      connections: pool 50 per task, max_connections 1000
      hot_keys: orders, cart_items, inventory (tables with heaviest write + read contention)
      read_rps: ~2500
      write_rps: ~400
      notes: reader lag <100ms steady, no RDS Proxy

    - name: session-store
      type: dynamodb
      size: on-demand
      connections: n/a
      hot_keys: sessions table — high-cardinality by user, no skew observed
      read_rps: ~8000
      write_rps: ~1200

  caches:
    - name: catalog-cache
      type: elasticache-redis
      size: cache.r6g.large (1 primary, 1 replica)
      hit_ratio: 92%
      eviction_policy: allkeys-lru

  queues_streams:
    - name: order-events
      type: sqs
      depth: ~50 steady, spiked to 4000 last Friday
      consumers: worker-order-processor (4 tasks)
      producer_rps: ~200 peak (from api-orders publishes)
      consumer_rps: ~180 peak (worker drain rate; gap is why depth spikes)

  networking:
    edge: cloudfront + alb
    vpc_layout: 3 AZs, private subnets for compute and DB
    egress: single NAT gateway per AZ

  known_bottlenecks:
    - "Aurora writer CPU hit 85% during last traffic spike"
    - "order-events queue backed up for ~8 minutes on Friday"
    - "checkout p95 crept from 600ms to 780ms over the last month"

  slo_targets:
    availability: 99.95%
    p95_latency: 500ms (storefront), 1000ms (checkout)
    error_budget: 21.6 min/month

  cost_context:
    monthly_budget: $45000
    current_spend: $38500

  telemetry_sources:
    - provider: cloudwatch
      access: mcp           # awslabs CloudWatch MCP wired up
      scope: all AWS-native services (ECS, Aurora, SQS, ElastiCache, CloudFront, NAT)
      notes: 15-month retention; metrics at 1m for the last 15 days
    - provider: datadog
      access: mcp
      scope: APM on all Fargate services; logs for api-orders and checkout-service
      notes: trace retention 15 days, log retention 30 days
    - provider: paste-only
      access: paste
      scope: Stripe dashboard and any third-party SaaS not wired to Datadog
      notes: user pastes on request

  iac_sources:
    - format: terraform
      path: infra/terraform/prod
      state: remote          # S3 backend with DynamoDB lock
      notes: modules in infra/terraform/modules; AWS provider ~5.x; workspaces for prod/staging
    - format: k8s-yaml
      path: deploy/k8s
      state: local
      notes: used only for an internal admin tool; not in the customer path

  cicd_sources:
    - platform: github-actions
      path: .github/workflows
      deploys_to: web-frontend, api-orders, checkout-service, worker-order-processor
      strategy: rolling       # ECS rolling deploys via `aws ecs update-service`
      notes: |
        OIDC to AWS (no long-lived keys). Required checks: unit tests, terraform plan.
        Manual approval gate before prod. No staging environment — promotes main → prod.
        Typical deploy time: ~12 min. Rollback = manual revert commit + re-run (~15 min).
        No `concurrency:` block — two merges to main can deploy in parallel.
    - platform: github-actions
      path: .github/workflows/infra.yml
      deploys_to: infra/terraform/prod
      strategy: in-place      # `terraform apply` on merge to main
      notes: separate workflow from the app deploy — race potential between the two
```

With `telemetry_sources`, `iac_sources`, and `cicd_sources` all wired up, the skill can cross-check all three and call out drift — e.g. the Terraform-declared `desired_count` vs the current ECS task count, the pipeline's lack of a `concurrency:` block against the risk of parallel deploys, or the 12-min deploy + no rollback path against the 99.95% SLO target.

**Try it with:**

- `/cloud-architect review` — full Well-Architected pass; expect RISK flags on Reliability (Aurora writer as SPOF, no staging environment, no deploy concurrency block), Performance Efficiency (no RDS Proxy, connection pool math is tight), and Operational Excellence (rollback = revert commit + 15 min).
- `/cloud-architect bottleneck` — should surface Aurora writer CPU and/or order-events consumer scaling as the current constraint, with the checkout latency drift as a secondary.
- `/cloud-architect propose read replica strategy` — should propose either a second reader + read-routing, or adopting RDS Proxy before adding replicas, with the Terraform delta (`infra/terraform/prod/...`) shown as a code-block diff.
- `/cloud-architect propose deployment safety` — with CI/CD wired, should flag the missing `concurrency:` block in GHA, the absent staging environment, and the 15-minute rollback window against the 99.95% SLO.

---

## Sample output: `/cloud-architect propose read replica strategy`

The skill should produce output in the §5 Proposal Output Template shape below. Numbers cite Stack Context (principle #2), arithmetic is shown (principle #4), tradeoffs are named (principle #5).

### Proposal 1: RDS Proxy in front of the existing writer + reader (ranked first)

**(a) Current state**
`aurora-primary` is `db.r6g.2xlarge` (1 writer, 1 reader). Pool = **50 per task**, `max_connections = 1000`. Current task fleet across `api-orders` (4 min / 20 max) + `checkout-service` (3 min / 12 max) + `worker-order-processor` (4) = **11 to 36 tasks**. Connection budget at peak = **36 × 50 = 1800** requested vs **1000 × 0.8 = 800** safe headroom (see §4 pooling rule). The writer also hit **85% CPU** during the last traffic spike (Stack Context `known_bottlenecks`). Aurora workload is `~2500 read / ~400 write rps`.

**(b) Proposed change**
Put **RDS Proxy** in front of the writer and reader. Point all services at the proxy endpoints. Reduce per-task pool from 50 → 10. Keep the existing cluster topology unchanged.

Terraform delta (illustrative, to be applied by an IaC author):

```hcl
# infra/terraform/prod/modules/db/main.tf — new resource
resource "aws_db_proxy" "aurora_primary" {
  name                   = "aurora-primary-proxy"
  engine_family          = "POSTGRESQL"
  role_arn               = aws_iam_role.rds_proxy.arn
  vpc_subnet_ids         = module.vpc.private_subnets
  vpc_security_group_ids = [aws_security_group.rds_proxy.id]
  require_tls            = true

  auth {
    auth_scheme = "SECRETS"
    secret_arn  = aws_secretsmanager_secret.aurora_primary.arn
    iam_auth    = "DISABLED"
  }
}

# infra/terraform/prod/modules/api_orders/main.tf — env var change
# DB_HOST: aurora-primary.cluster-xxx.rds.amazonaws.com
#       →  aurora-primary-proxy.proxy-xxx.rds.amazonaws.com
```

**(c) Estimated impact**
- Capacity: connection budget `36 × 10 = 360` requested vs `1000 × 0.8 = 800` safe — **from 180% over-budget to 45% used**. Eliminates the connection-exhaustion failure mode entirely.
- Latency: RDS Proxy adds ~1–3 ms per query. At p95 = 420 ms for `api-orders`, that's **<1% overhead**. Negligible.
- Cost: RDS Proxy is priced at ~$0.015/vCPU-hour of underlying DB instance *(assumption: AWS public list price, us-east-1, on-demand; verify against the account's actual billing)*. `db.r6g.2xlarge` = 8 vCPU → ~$86/month per proxied instance × 2 (writer + reader) = **~$172/month**. Against `cost_context.current_spend` of $38500 (from Stack Context), this is **+0.4%**.

**(d) Implementation complexity**
**S** — single Terraform module addition + env var change in each service's task definition. No schema change, no connection-string rewrite beyond the host.

**(e) Risks**
- RDS Proxy pinning: transactions using session-level state (`SET LOCAL`, temp tables, cursors) can pin the backend connection and defeat pooling. Audit `api-orders` for `SET LOCAL`, advisory locks, or prepared-statement reuse before rollout.
- Proxy is regional — single AZ failure of the proxy itself is handled by multi-AZ proxy deployment (default). Verify this in the `aws_db_proxy` resource.
- **Rollback:** revert the env var (`DB_HOST` back to the cluster endpoint). Rolling ECS deploy restores connectivity in ~12 min (matches current deploy lead time). The proxy resource can be left in place during the rollback — it's harmless when unused.

**Tradeoff against not doing this:** you keep the connection-exhaustion risk hanging over peak traffic. At 36 tasks × 50-conn pool, a single scale-out burst blows past `max_connections` and the writer starts refusing connections mid-checkout.

---

### Proposal 2: Add a second reader replica (ranked second)

**(a) Current state**
Same as above. Reader lag is <100 ms steady. Read/write split is `~2500 read / ~400 write`, so 86% of query volume is on the reader. Writer CPU spike during peak suggests writer is serving some reads (or `SELECT ... FOR UPDATE` that can't route to the reader).

**(b) Proposed change**
Add a second `db.r6g.2xlarge` reader to the cluster. Route `SELECT` traffic across both readers via the cluster reader endpoint (Aurora handles load-balancing). Keep the existing writer sizing.

```hcl
# infra/terraform/prod/modules/db/main.tf — line ~42 (aws_rds_cluster_instance count)
- count                = 2   # 1 writer + 1 reader
+ count                = 3   # 1 writer + 2 readers
```

**(c) Estimated impact**
- Capacity: read ceiling roughly doubles on `db.r6g.2xlarge` (2 readers vs 1). Writer CPU during spikes should drop by the fraction of reads that were landing on the writer — unknown without a breakdown; assume 10–15% relief.
- Latency: no p95 change on the happy path. Reader lag may *increase* slightly during writer bursts (2 replicas sharing the same binlog stream).
- Cost: `db.r6g.2xlarge` on-demand *(assumption: AWS public list price, us-east-1; verify against the account's actual billing)* ≈ $720/month × 1 additional instance = **+$720/month**. On a 3-year RI, roughly **+$280/month**. Against `cost_context.current_spend` of $38500 (from Stack Context), **+0.7% to +1.9%**.

**(d) Implementation complexity**
**S** — one-line Terraform change, ~15 min to apply, Aurora handles the replica bring-up automatically.

**(e) Risks**
- Doesn't fix the connection-exhaustion problem. If connections exhaust, the second reader is useless.
- Doesn't fix the writer CPU spike directly — only relieves it to the extent reads are misrouted to the writer.
- **Rollback:** revert `count` to 2. Aurora drops the newest replica gracefully.

**Tradeoff against Proposal 1:** Proposal 2 buys more raw read capacity but does not fix the failure mode (`connections > max_connections`) that will bite first. **Do Proposal 1 first, then reassess whether Proposal 2 is still needed.**

---

### Why this order

Connection exhaustion is a **cliff failure** (writer refuses new connections → every tenant-facing service 500s) and it's already over-budget (180% of safe headroom at current scale-out). Read capacity is a **soft ceiling** with current headroom on the reader (lag <100 ms steady). Principle: fix cliffs before shaping curves.
