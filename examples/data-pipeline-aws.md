# Example: Event-driven data pipeline on AWS

A high-throughput ingestion pipeline on AWS. Lambda + Kinesis + DynamoDB + S3, feeding a downstream analytics warehouse. Paste into `/cloud-architect bottleneck` or `/cloud-architect propose queue backpressure strategy`.

```yaml
stack_context:
  cloud_provider: aws
  regions: [us-west-2]

  compute:
    - name: ingest-lambda
      type: lambda
      size: 1024 MB, 30s timeout
      replicas: reserved concurrency = 200
      req_per_min: ~90000 (bursty; 3x spikes during partner webhooks)
      mean_latency_ms: 55
      p95_latency_ms: 140
      utilization:
        cpu_p95: n/a (Lambda — concurrency is the ceiling, not CPU)
        memory_p99: 62%
      notes: HTTP endpoint via API Gateway; writes to Kinesis

    - name: enrich-lambda
      type: lambda
      size: 1792 MB, 60s timeout
      replicas: event source mapping with Kinesis, parallelization factor 4
      req_per_min: ~90000
      mean_latency_ms: 180
      p95_latency_ms: 380
      utilization:
        cpu_p95: n/a (Lambda — concurrency is the ceiling, not CPU)
        memory_p99: 71%
      notes: reads Kinesis, looks up tenant in DynamoDB, writes enriched records to S3

    - name: loader-fargate
      type: ecs-fargate
      size: 2 vCPU / 4GB
      replicas: 2 fixed
      req_per_min: n/a (scheduled every 5 min)
      mean_latency_ms: n/a (batch job — duration measured per-run, not per-request; typical run ~90s)
      p95_latency_ms: n/a (same reason; p95 run duration ~140s)
      utilization:
        cpu_p95: 45%
        memory_p99: 58%
      notes: batches S3 files into Redshift via COPY

  data_stores:
    - name: tenant-lookup
      type: dynamodb
      size: provisioned (4000 RCU / 400 WCU), on-demand backups
      connections: n/a
      hot_keys: top 5 tenants drive a hot partition on the `tenants` table
      read_rps: ~1500
      write_rps: ~30
      notes: occasional throttles during peak; no DAX

    - name: raw-bucket
      type: s3
      size: standard; lifecycle to glacier at 90 days
      hot_keys: n/a
      read_rps: ~300
      write_rps: ~1500
      notes: partitioned by event_date/tenant_id

  caches: []

  queues_streams:
    - name: events-stream
      type: kinesis
      depth: iterator age typically <5s, spiked to 8 minutes last Tuesday
      consumers: enrich-lambda (parallelization factor 4)
      producer_rps: ~1500 baseline, 4500 peak (records/sec from ingest-lambda)
      consumer_rps: ~1500 baseline, ~3800 peak (enrich-lambda drain rate — gap explains the iterator-age spike)
      notes: 8 shards

  networking:
    edge: api gateway (regional)
    vpc_layout: Lambdas run outside VPC; Fargate in private subnets
    egress: VPC endpoints for S3 and DynamoDB from Fargate; Lambdas use AWS backbone

  known_bottlenecks:
    - "Kinesis iterator age spikes during partner webhook storms"
    - "DynamoDB hot-partition throttles on top-tier tenants"
    - "Redshift COPY jobs occasionally overlap, causing the next batch to queue"

  slo_targets:
    availability: 99.9%
    p95_latency: 500ms (ingest endpoint)
    error_budget: 43.2 min/month
    freshness: 95% of events landed in Redshift within 15 min of ingest

  cost_context:
    monthly_budget: $12000
    current_spend: $11300
```

**Try it with:**

- `/cloud-architect bottleneck` — should surface DynamoDB hot-partition throttles on `tenants` as the primary constraint (hot partition of top 5 tenants against provisioned 400 WCU), with Kinesis per-shard throughput (1 MiB/s/shard) as a secondary risk depending on record size. Kinesis records/sec is **not** the ceiling: 4500/sec peak on 8 shards = 56% utilization, 44% headroom on the records/sec dimension.
- `/cloud-architect propose queue backpressure strategy` — expect a proposal that weighs shard resharding vs enhanced fan-out vs on-demand Kinesis, with latency and cost deltas computed.
- `/cloud-architect tradeoffs Kinesis on-demand vs resharding to 16 shards` — classic cost-vs-operational-burden analysis; the decisive factor is usually how predictable the peak is.

---

## Sample output: `/cloud-architect bottleneck`

The skill should produce output in the shape below. Arithmetic is shown inline (principle #4); tradeoffs are named (principle #5); every number cites Stack Context (principle #2).

### Suspected bottleneck(s)

1. **DynamoDB hot partition on `tenants`** — primary constraint today.
2. **Kinesis per-shard MiB/s throughput** — secondary, depends on unknown record size.

### Evidence from context

- Provisioned capacity on `tenant-lookup` is **400 WCU / 4000 RCU** (Stack Context `data_stores.tenant-lookup.size`), shared across **all** partitions.
- Observed baseline is **~1500 read / sec** (`data_stores.tenant-lookup.read_rps`), well under the 4000 RCU cap in aggregate.
- **But**: `hot_keys` explicitly states "top 5 tenants drive a hot partition" and `known_bottlenecks` lists "DynamoDB hot-partition throttles on top-tier tenants". A single DynamoDB partition caps at **3000 RCU / 1000 WCU** regardless of the table-level provision. If the top-5 tenants land on one partition, the effective ceiling is 3000 RCU for that subset, not 4000 — and any skew pushes it over.
- Enrich-lambda p95 is **380 ms** against a **500 ms** p95 SLO (`slo_targets.p95_latency`) — 76% of budget consumed before any retry amplification from throttles.
- Kinesis: 8 shards × 1000 records/sec/shard = **8000 records/sec** write ceiling. Peak is **4500 records/sec** (`queues_streams.events-stream.producer_rps`) = **56% utilization, 44% headroom** on the records/sec dimension. The MiB/s limit (1 MiB/s/shard = 8 MiB/s total) could bind first if average record size exceeds ~1.8 KB — **not known from Stack Context**, so flagging it as a secondary risk, not a primary ceiling.

### Validation steps (read-only)

1. **Confirm partition skew on DynamoDB.** Pull CloudWatch metric `AWS/DynamoDB ReadThrottleEvents` and `WriteThrottleEvents` for `tenant-lookup`, 1m granularity, last 7d. Non-zero throttles with aggregate RPS well under provisioned capacity = hot partition confirmed.
2. **Measure Kinesis record size.** Pull CloudWatch `AWS/Kinesis IncomingBytes / IncomingRecords` over the last 24h for `events-stream`. If average bytes/record > 1800, the MiB/s limit is the real ceiling and the records/sec reasoning above is moot.
3. **Confirm enrich-lambda retry amplification.** Check `AWS/Lambda Errors` and `AWS/Kinesis GetRecords.IteratorAgeMilliseconds` together during a partner-webhook spike window — rising iterator age + Lambda errors implies retries are amplifying load against the throttled DynamoDB partition.

### If confirmed, next move

**Single highest-leverage change:** adopt **DynamoDB on-demand** for `tenant-lookup` *or* switch the hot-tenant read path through **DAX** with a 60s TTL. On-demand eliminates the per-partition-provisioned ceiling (partition-level limits still apply, but capacity scales per partition independently). DAX eliminates repeated reads on the top-5 tenants entirely — which is what's actually driving the skew — and adds one moving part.

**Tradeoff:** on-demand can be more expensive at steady-state (~$1.25 per million write-units equivalent vs ~$0.00065/WCU-hour provisioned for predictable load — *assumption: AWS public list price, us-west-2; verify against account billing*). DAX adds cost (~$150/month for `dax.r5.large` × 2 — *assumption: AWS public list price*) and an additional failure domain, but is cheaper than on-demand at this RPS and removes the hot-key class of failure outright. **Given `cost_context.current_spend` is $11300 against a $12000 budget** (from Stack Context, $700/month headroom), DAX is the more cost-safe choice; on-demand may blow the budget.

Do **not** reshard Kinesis as the first move — the evidence says Kinesis is not the current constraint, and resharding would hide the DynamoDB issue by slowing the upstream ingest rate.
