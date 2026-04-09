# cloud-architect

A universal **cloud architecture advisor** skill for [Claude Code](https://claude.com/claude-code). Drop it in, fill in your stack context, and use Claude as a senior cloud architect who reviews architecture, identifies bottlenecks, proposes changes, and analyzes tradeoffs.

**Advisor only.** This skill is read-only by design — it will never ask Claude to run `terraform apply`, `aws ...`, `gcloud ...`, or any mutating command. It produces reasoning, recommendations, and tradeoff analyses you can act on yourself.

- **AWS-primary, GCP-aware** — grounded in the AWS Well-Architected Framework (6 pillars), with GCP equivalents noted where patterns diverge.
- **Generic** — no hardcoded stack, team, or vendor. You supply the context.
- **Structured output** — every mode has a fixed output shape so results are scannable and comparable.

---

## Installation

### As a personal skill (single user)

```
~/.claude/skills/cloud-architect/
├── SKILL.md
├── reference/
│   ├── telemetry.md
│   ├── iac-cicd.md
│   └── well-architected.md
└── examples/
```

Copy the entire skill directory (not just `SKILL.md`) — the `reference/` files are loaded on demand and the `examples/` files are useful to paste into prompts. Restart Claude Code and the skill becomes available.

### As a project skill (shared with a repo)

```
<your-repo>/.claude/skills/cloud-architect/
```

Commit the whole directory alongside your code. Anyone on your team using Claude Code in that repo gets the skill.

### From this repo

```bash
git clone https://github.com/<you>/cloud-architect.git
mkdir -p ~/.claude/skills/cloud-architect
cp -r cloud-architect/{SKILL.md,reference,examples} ~/.claude/skills/cloud-architect/
```

---

## Usage

The skill exposes four modes. Invoke them by mentioning the mode name in your prompt — Claude will load the skill, restate your context, and produce output in the mode's fixed shape.

### 1. `/cloud-architect review`

Full architectural review against the AWS Well-Architected Framework. Produces pillar-by-pillar findings (`OK | WATCH | RISK`), a top-5 issues list, and open questions.

```
/cloud-architect review

<paste or describe your Stack Context here>
```

### 2. `/cloud-architect bottleneck`

Identifies the current performance-limiting constraint from your context and recommends read-only validation steps before you change anything.

```
/cloud-architect bottleneck

Our API service is at p95 = 850ms under ~9k req/min.
Aurora is at 75% CPU, connection count is 480/500.
Redis hit ratio is 94%.
```

### 3. `/cloud-architect propose <topic>`

Focused proposal for a specific concern, in the standard proposal format: **(a) current state → (b) proposed change → (c) estimated impact → (d) complexity → (e) risks**.

```
/cloud-architect propose read replica strategy for our Aurora cluster
```

### 4. `/cloud-architect tradeoffs <A> vs <B>`

Structured tradeoff table across cost, operational burden, performance ceiling, failure modes, lock-in, migration complexity, and team skill fit — followed by an opinionated recommendation *given your context*.

```
/cloud-architect tradeoffs SQS vs Kinesis for our order-event pipeline
```

---

## Filling in Stack Context

The skill works best when you give it a filled-in context block. You can either:

1. **Paste the YAML template** from the `Stack Context` section of `SKILL.md` with your values, or
2. **Describe it in free text** — the skill will restate it back in the schema before proceeding.

See `examples/` in this repo for three realistic filled-in contexts covering different shapes of system.

The core fields to care about:

| Field group | Why it matters |
|---|---|
| `compute` (type, replicas, req_per_min, mean_latency_ms, p95_latency_ms, cpu_p95, memory_p99) | Enables capacity math (Little's Law uses **mean** latency; p95 gives a tail-bounded upper envelope) and task sizing reasoning |
| `data_stores` (size, connections, read_rps, write_rps, hot_keys) | Drives connection-pool and replica-strategy analysis |
| `caches` (hit_ratio, eviction_policy) | Determines whether cache tuning vs origin work is the right lever |
| `queues_streams` (depth, consumers, producer_rps, consumer_rps) | Surfaces consumer under-provisioning and visibility-timeout mismatches |
| `slo_targets` | Anchors all "is this good enough?" judgments |
| `cost_context` (monthly_budget, current_spend, target_savings) | Enables cost-pillar review and sanity-checks proposals |

If a field is unknown, leave it blank — the skill will ask rather than guess.

---

## Examples

See `examples/`:

- **`ecommerce-aws.md`** — ECS Fargate + Aurora Postgres + ElastiCache + SQS + CloudFront, multi-AZ, pre-Black-Friday.
- **`saas-multi-tenant-gcp.md`** — Cloud Run + Cloud SQL + Memorystore + Pub/Sub on GCP, multi-region.
- **`data-pipeline-aws.md`** — Lambda + Kinesis + DynamoDB + S3, event-driven ingestion at scale.

Each file is a complete Stack Context you can paste into a prompt to try the skill.

---

## Telemetry integration

Typing numbers into a YAML block is fine for a design review, but for real architecture decisions you usually want **live or recent telemetry** — current p95 latency, actual DB connection counts, real queue depths, today's cache hit ratio. The skill supports three tiers of integration, **read-only at every layer**.

### Tier 1 — MCP servers (preferred)

If you have an observability MCP server configured in Claude Code, the skill can pull metrics directly. Common options:

| Provider | Example MCP |
|---|---|
| AWS CloudWatch (metrics + Logs Insights) | `awslabs` CloudWatch MCP server |
| Datadog (metrics, APM, logs) | Datadog MCP server |
| Prometheus / Grafana | Grafana's official MCP server, community Prometheus MCP |
| GCP Cloud Monitoring | community or self-hosted MCP wrappers |
| New Relic, Honeycomb, others | their MCP or query API |

Add them to your Claude Code MCP config as usual. The skill will query them read-only and disclose source + freshness inline with every data point it uses.

### Tier 2 — read-only CLI / API queries

When there's no MCP, the skill proposes read-only queries that you (or Claude Code with tool approval) execute. A few examples of what that looks like:

```bash
# CloudWatch — DB connection count over the last 24h
aws cloudwatch get-metric-statistics \
  --namespace AWS/RDS --metric-name DatabaseConnections \
  --dimensions Name=DBInstanceIdentifier,Value=prod-primary \
  --start-time "$(date -u -v-24H +%Y-%m-%dT%H:%M:%SZ)" \
  --end-time   "$(date -u +%Y-%m-%dT%H:%M:%SZ)" \
  --period 300 --statistics Average Maximum
```

```bash
# Datadog — p95 API latency over the last hour
curl -sS "https://api.datadoghq.com/api/v1/query?from=$(($(date +%s) - 3600))&to=$(date +%s)&query=p95:trace.http.request.duration{service:api-orders}"
```

```promql
# Prometheus / Grafana — p95 latency by service
histogram_quantile(0.95,
  sum by (le, service) (rate(http_request_duration_seconds_bucket[5m])))
```

```bash
# GCP Cloud Monitoring — CPU utilization for a Cloud Run service
gcloud monitoring time-series list \
  --filter='metric.type="run.googleapis.com/container/cpu/utilizations" AND resource.labels.service_name="api-gateway"' \
  --interval-start-time="$(date -u -v-1H +%Y-%m-%dT%H:%M:%SZ)" \
  --interval-end-time="$(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

All of these are **read-only** — they mutate nothing. The skill will never propose a `put-metric-alarm`, `create-monitor`, or similar mutating call.

### Tier 3 — paste

Lowest-friction fallback. Run whatever query you like in your existing dashboard, paste the result into the prompt, and the skill folds it into Stack Context.

### How the skill asks for telemetry

When the skill needs a metric it doesn't have, it asks in a structured **Telemetry Request Protocol**:

```
**Telemetry needed**
- Metric: DatabaseConnections
- Source (preferred): mcp
- Scope: prod-aurora-writer
- Window: last 24h
- Granularity: 5m
- Decision unlocked: whether connection pool exhaustion is the bottleneck vs CPU
```

That makes it easy to grant or decline each request, batch them, or redirect to a different source.

### What the skill will never do with telemetry

- Create dashboards, alerts, synthetic monitors, downtimes, SLO objects, or any telemetry resource.
- Query logs in a way that could expose PII.
- Silently substitute a guess for a missing metric — it will ask.
- Ask you to paste API keys or credentials into chat. It expects MCP / CLI to handle auth.

### Bonus: context-only MCP servers

Two read-only MCP servers that aren't telemetry but are still useful:

- `awslabs.cdk-mcp-server` — read existing CDK stacks to ground recommendations in actual IaC.
- `awslabs.cost-analysis-mcp-server` — pull current spend breakdowns for cost-pillar review.

See `reference/telemetry.md` for the full protocol, provider list, and the Telemetry → Stack Context field mapping (which CloudWatch / Datadog / Prometheus metric feeds which field). `SKILL.md §6` is a landing stub that routes to the reference file.

---

## Repo state: IaC & CI/CD awareness

Telemetry tells the skill what's *running*. Infrastructure-as-code (IaC) tells it what's *supposed to be running*. CI/CD tells it *how changes reach production*. The skill reads all three — read-only — and the gaps between them are often the single most valuable findings in a review.

### What it reads

**IaC** — Terraform / OpenTofu, AWS CDK, Pulumi, CloudFormation, AWS SAM, Serverless Framework, Kubernetes manifests, Helm, Kustomize, Ansible, Crossplane. Common directories: `infra/`, `infrastructure/`, `terraform/`, `cdk/`, `iac/`, `deploy/`, `ops/`.

**CI/CD** — GitHub Actions, GitLab CI, CircleCI, Jenkins, Azure Pipelines, Bitbucket Pipelines, Buildkite, AWS CodePipeline / CodeBuild, Google Cloud Build, ArgoCD, Flux.

Point the skill at them by listing `iac_sources` and `cicd_sources` in your Stack Context, or let it discover them by Glob from the repo root.

### What IaC gives the skill

- A concrete list of what resources exist, their sizes, their autoscaling rules, their IAM surface, and their networking topology — mapped into Stack Context fields automatically.
- A precise place to propose changes: instead of "increase the ECS task count", the skill says "change `infra/terraform/modules/api/main.tf:42` — `desired_count = 4` → `desired_count = 8`" as a code-block diff.
- A baseline for **drift detection** against runtime telemetry.

### What CI/CD gives the skill

CI/CD defines the *range of feasible* changes. A recommendation like "adopt blue/green" or "feature-flag the migration" is only valid if the pipeline can execute it. The skill pulls these signals from your pipelines to constrain its advice:

| Signal | Why it matters |
|---|---|
| Deployment strategy (rolling / blue-green / canary / GitOps) | Constrains which rollout proposals are realistic |
| Deployment frequency (triggers, schedule) | Monthly deploys → no feature-flag migrations; daily → safer bets |
| Rollback mechanism (or lack thereof) | No rollback → all proposals must be forward-only-safe |
| Gates / approvals | Reliability pillar; bounds how aggressive changes can be |
| Environment parity (dev / staging / prod) | No staging → Reliability WATCH |
| Secrets handling (OIDC vs long-lived keys) | Security-pillar signal |
| Concurrency controls | Missing `concurrency:` → deploy races |
| What the pipeline deploys to | Cross-validates `compute.*` in Stack Context |

### Drift detection — the killer feature

When the skill has IaC + CI/CD + telemetry together, it cross-checks them and calls out mismatches loudly. Examples:

- IaC says `min_capacity = 4`, telemetry shows 12 tasks running steady-state → autoscaling baseline is stale.
- IaC says `db.r6g.xlarge`, CloudWatch shows `db.r6g.2xlarge` live → out-of-band resize; next `terraform apply` will resize back down and OOM.
- IaC defines the ECS task def, but the pipeline runs `aws ecs update-service --task-definition` with inline JSON → split-brain: pipeline wins, IaC drifts forever.
- CI/CD deploys only to `us-east-1`, but runtime shows `us-west-2` resources → orphan region, unmanaged.
- 45-minute deploy with no rollback + 99.95% SLO target → math doesn't add up.

These are the kinds of findings that prevent incidents. They're also the kinds that are nearly impossible to spot without all three sources.

### What the skill will never do with IaC or CI/CD

- Run `terraform apply`, `terraform init -migrate-state`, `cdk deploy`, `cdk bootstrap`, `pulumi up`, `kubectl apply`, `helm upgrade`, `sam deploy`, `serverless deploy`, `gcloud builds submit`, or `ansible-playbook` (without `--check`). `terraform init` on an already-initialized dir is gray-zone and requires explicit user consent.
- Trigger, rerun, cancel, enable, or disable CI/CD workflows (`gh workflow run`, `argocd app sync`, `flux reconcile`, etc.).
- Write IaC or CI/CD files to disk without your explicit approval. Changes are always shown as code-block diffs first.
- Run `terraform plan` / `pulumi preview` silently — those are read-only on state but hit provider APIs, so they require explicit consent.

`terraform validate`, `cdk synth`, `cdk diff`, `helm template`, `kustomize build`, `actionlint`, `gh run list` are all fair game — they read and render, they don't mutate. See `SKILL.md §7.8` for the full command classification (SAFE / GRAY / FORBIDDEN) and `reference/iac-cicd.md` for the discovery, mapping, and drift-detection details.

---

## What this skill deliberately won't do

- Run, suggest running, or draft runnable `aws`, `gcloud`, `kubectl apply`, or `terraform apply` commands.
- Recommend changes without tying them to specific numbers in your Stack Context.
- Produce a laundry list of 20 improvements. Modes are capped (top 5, top 3, single-highest-leverage) on purpose.
- Fabricate metrics. If a number is missing, it will ask.

If you need hands-on execution, use a separate change-management workflow. This skill is the thinking half.

---

## Contributing

Pull requests welcome. Particularly valuable contributions:

- Additional filled-in examples from real-world architectures (anonymized)
- GCP or Azure pattern notes where the current advice is AWS-biased
- Sharpened reasoning patterns (capacity, pooling, queue depth) with sources
- Pressure-tested refinements to the guardrails section

Please keep the skill **generic**: no company names, no specific stack assumptions beyond what's in the Well-Architected pillars.

---

## License

MIT — see `LICENSE`.
