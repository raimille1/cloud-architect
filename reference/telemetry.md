# Telemetry & Context Sources (read-only)

Loaded on demand from SKILL.md §6. Architecture decisions are only as good as the numbers behind them. Stack Context may be pre-filled, but in many cases the best signal lives in a telemetry system. This doc defines how to pull it — **always read-only, always disclosed.**

## Source tiers (prefer in order)

1. **MCP servers** — programmatic, reproducible, lowest friction. Prefer these when available.
2. **Read-only CLI / API queries** — `aws cloudwatch get-metric-statistics`, `gcloud monitoring time-series list`, `promtool query`, Datadog metrics query API. Safe because they mutate nothing. The skill may *propose* these queries; a human (or Claude Code with tool approval) runs them.
3. **User paste** — always acceptable as a fallback. Works anywhere.

## Supported providers (illustrative)

The skill works with any observability source. Common ones:

| Provider | Typical access | Covers |
|---|---|---|
| AWS CloudWatch (metrics + Logs Insights) | `awslabs` CloudWatch MCP, or `aws cloudwatch` / `aws logs` CLI | AWS-native metrics, log queries, alarms |
| Datadog | Datadog MCP server (if configured), or `datadog-ci` / API | Cross-cloud metrics, APM traces, logs, SLOs |
| GCP Cloud Monitoring | `gcloud monitoring` CLI, community MCP | GCP-native metrics, SLO views |
| Prometheus / Grafana | Grafana's official MCP server, community Prometheus MCP, or `promtool` / Grafana HTTP API | Self-hosted metrics, k8s workload metrics |
| New Relic / Honeycomb / others | Their MCP or query API | Same shape: pull the metric, fold into context |
| OpenTelemetry collector | Via any of the above | Vendor-neutral source |

If a provider isn't listed, ask the user which system holds the data and treat it as tier 2 or 3.

## Telemetry Request Protocol

When the skill needs a metric it doesn't have, it MUST ask in this exact structure instead of guessing:

```
**Telemetry needed**
- Metric: <what you want>
- Source (preferred): <mcp | cli | paste>
- Scope: <service/resource, e.g. ecs-service:api-orders>
- Window: <e.g. last 24h, p95 over 7d>
- Granularity: <1m | 5m | 1h>
- Decision unlocked: <which conclusion depends on this>
```

After receiving the data, fold it into Stack Context and disclose freshness inline:

> _Source: `<provider>` via `<mcp|cli|paste>`, window `<window>`, fetched `<time>`. Snapshot, not live state._

Never silently substitute telemetry for a guess. Either you have the number (cited) or you ask for it.

## Telemetry → Stack Context field mapping

Illustrative metric names — **verify against your actual integration**; exact names depend on exporters, integration versions, and how the metric is emitted.

| Stack Context field | CloudWatch | Datadog (typical) | Prometheus (common exporter) |
|---|---|---|---|
| `compute.req_per_min` | `AWS/ApplicationELB RequestCount` (sum, 1m) | `aws.applicationelb.request_count`, APM `trace.*.hits` | `rate(http_requests_total[1m])` |
| `compute.mean_latency_ms` | `AWS/ApplicationELB TargetResponseTime` (avg) | APM `trace.*.duration{agg:avg}` | `rate(http_request_duration_seconds_sum[1m]) / rate(http_request_duration_seconds_count[1m])` |
| `compute.p95_latency_ms` | `AWS/ApplicationELB TargetResponseTime` (p95) | APM `trace.*.duration{p:95}` | `histogram_quantile(0.95, ...)` |
| `compute.utilization.cpu_p95` | `AWS/ECS CPUUtilization` (p95), `AWS/EC2 CPUUtilization` (p95) | `aws.ecs.cpu_utilization{agg:p95}`, `docker.cpu.usage` | `histogram_quantile(0.95, rate(container_cpu_usage_seconds_total[5m]))` |
| `compute.utilization.memory_p99` | `AWS/ECS MemoryUtilization` (p99) | `aws.ecs.memory_utilization{agg:p99}` | `quantile_over_time(0.99, container_memory_working_set_bytes[5m])` |
| Lambda concurrency / cold starts | `AWS/Lambda ConcurrentExecutions`, `InitDuration` | `aws.lambda.concurrent_executions`, `aws.lambda.init_duration` | n/a |
| `data_stores.connections` | `AWS/RDS DatabaseConnections` | `aws.rds.database_connections`, `postgresql.connections` | `pg_stat_activity_count` |
| `data_stores.read_rps` | `AWS/RDS ReadIOPS`, Performance Insights read breakdown | `postgresql.queries.count{operation:select}` | `rate(pg_stat_database_tup_fetched[1m])` |
| `data_stores.write_rps` | `AWS/RDS WriteIOPS`, Performance Insights write breakdown | `postgresql.queries.count{operation:insert,update,delete}` | `rate(pg_stat_database_xact_commit[1m])` |
| `data_stores.replication_lag` | `AWS/RDS ReplicaLag` | `aws.rds.replica_lag` | `pg_stat_replication_replay_lag_seconds` |
| `caches.hit_ratio` | derive: `CacheHits / (CacheHits + CacheMisses)` | `aws.elasticache.cache_hits` / total | `redis_keyspace_hits_total / (hits+misses)` |
| `caches.evictions` | `AWS/ElastiCache Evictions` | `aws.elasticache.evictions` | `redis_evicted_keys_total` |
| `queues_streams.depth` (SQS) | `AWS/SQS ApproximateNumberOfMessagesVisible` | `aws.sqs.approximate_number_of_messages_visible` | via sqs-exporter |
| `queues_streams.oldest_msg_age` (SQS) | `AWS/SQS ApproximateAgeOfOldestMessage` | `aws.sqs.approximate_age_of_oldest_message` | via sqs-exporter |
| `queues_streams.producer_rps` (SQS) | `AWS/SQS NumberOfMessagesSent` (sum/60s) | `aws.sqs.sent_message_count` | via sqs-exporter |
| `queues_streams.consumer_rps` (SQS) | `AWS/SQS NumberOfMessagesDeleted` (sum/60s) | `aws.sqs.deleted_message_count` | via sqs-exporter |
| `queues_streams.producer_rps` (Kinesis) | `AWS/Kinesis IncomingRecords` (sum/60s) | `aws.kinesis.incoming_records` | via kinesis-exporter |
| `queues_streams.consumer_rps` (Kinesis) | `AWS/Kinesis GetRecords.Records` (sum/60s) | `aws.kinesis.get_records.records` | via kinesis-exporter |
| Kinesis consumer lag | `AWS/Kinesis GetRecords.IteratorAgeMilliseconds` | `aws.kinesis.get_records.iterator_age_maximum` | via kinesis-exporter |
| NAT / egress volume | `AWS/NATGateway BytesOutToDestination` | `aws.natgateway.bytes_out_to_destination` | n/a |

## Context-only MCP servers (not telemetry, still useful)

- **`awslabs.cdk-mcp-server`** — read existing CDK stacks to ground recommendations in actual IaC. **Read-only.**
- **`awslabs.cost-analysis-mcp-server`** — pull current spend breakdowns for the cost pillar. **Read-only.**

## Rules for using telemetry

- **Read-only always.** Never create dashboards, alerts, synthetic monitors, downtimes, SLO objects, or any telemetry resource — those mutate.
- **Minimum necessary scope.** Query the specific metric for the specific decision. Don't pull a service's entire catalog "just in case".
- **Time-bound everything.** Every query states its window. Every disclosure states when it was fetched.
- **No PII from logs.** Logs Insights / log queries may contain user data — filter server-side, never paste raw user records.
- **Don't trust stale data silently.** If the newest data point is >15 min old for a real-time decision, say so and re-query.
- **Respect rate limits.** If a query would fan out (e.g., one call per service × per day), batch or aggregate at the source.
- **Credentials stay out of prompts.** Never ask the user to paste API keys into chat — rely on the MCP server's or CLI's own auth.
