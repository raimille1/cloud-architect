# Repo State: IaC & CI/CD (read-only)

Loaded on demand from SKILL.md §7. Telemetry tells you what's *running*. IaC tells you what's *supposed to be running*. CI/CD tells you *how changes reach production*. All three matter — and the gaps between them are often the highest-leverage findings in a review.

The command classification table (§7.8 in SKILL.md) stays inline in SKILL.md because it's guardrails-critical on every invocation. So do the diff-writing rules (§7.9). This file covers discovery, format detection, field mapping, drift patterns, and optional MCP servers.

## Why this matters

- **IaC** grounds proposals in the declarative source of truth. Without it, you're advising against a mental model.
- **CI/CD** defines the *range of feasible* architectural changes. "Adopt blue/green" is meaningless if the pipeline can't do it. "Feature-flag the migration" is meaningless if deploys are monthly. "Fast rollback" is meaningless if redeploy takes 45 minutes.
- **Drift** between any two of {IaC, CI/CD, runtime} is a RISK by itself — often the root cause of the incident the user is trying to prevent.

## Supported IaC formats

| Format | Typical markers |
|---|---|
| Terraform / OpenTofu | `*.tf`, `*.tfvars`, `terragrunt.hcl`, `.terraform.lock.hcl` |
| AWS CDK | `cdk.json`, `bin/*.ts`/`.py`, `lib/*-stack.ts` |
| Pulumi | `Pulumi.yaml`, `Pulumi.<stack>.yaml`, `index.ts` / `__main__.py` |
| CloudFormation | `template.yaml`/`.json` with `AWSTemplateFormatVersion` |
| AWS SAM | `template.yaml` with `Transform: AWS::Serverless-2016-10-31` |
| Serverless Framework | `serverless.yml` / `serverless.ts` |
| Kubernetes (raw) | `*.yaml` with `apiVersion` under `manifests/`, `k8s/`, `deploy/` |
| Helm | `Chart.yaml`, `values.yaml`, `templates/` |
| Kustomize | `kustomization.yaml` |
| Ansible | `playbook.yml`, `roles/`, `inventory/` |
| Crossplane | `Composition`, `CompositeResourceDefinition` manifests |

Common IaC directories: `infra/`, `infrastructure/`, `terraform/`, `cdk/`, `iac/`, `deploy/`, `ops/`.

## Supported CI/CD formats

| Platform | Typical markers |
|---|---|
| GitHub Actions | `.github/workflows/*.yml` |
| GitLab CI | `.gitlab-ci.yml` |
| CircleCI | `.circleci/config.yml` |
| Jenkins | `Jenkinsfile`, `jenkins/*.groovy` |
| Azure Pipelines | `azure-pipelines.yml`, `.azure/*.yml` |
| Bitbucket Pipelines | `bitbucket-pipelines.yml` |
| Buildkite | `.buildkite/pipeline.yml` |
| AWS CodePipeline / CodeBuild | `buildspec.yml` (usually IaC-defined) |
| Google Cloud Build | `cloudbuild.yaml` |
| ArgoCD | `Application` / `ApplicationSet` manifests under `argocd/`, `gitops/` |
| Flux | `Kustomization` / `HelmRelease` under `clusters/`, `flux/` |

## Discovery

If `iac_sources` / `cicd_sources` are populated in Stack Context, use them directly. Otherwise scan the repo with Glob for the markers above. In monorepos, ask the user which roots/pipelines are in scope — there are often multiple unrelated ones.

## IaC → Stack Context field mapping

| Stack Context field | Terraform | CDK | CloudFormation / SAM |
|---|---|---|---|
| `compute.*` (type, size, replicas) | `aws_ecs_service`, `aws_lambda_function`, `aws_autoscaling_group` | `FargateService`, `Function`, `AutoScalingGroup` | `AWS::ECS::Service`, `AWS::Lambda::Function`, `AWS::Serverless::Function` |
| `data_stores.*` | `aws_rds_cluster`, `aws_db_instance`, `aws_dynamodb_table` | `DatabaseCluster`, `DatabaseInstance`, `Table` | `AWS::RDS::*`, `AWS::DynamoDB::Table` |
| `caches.*` | `aws_elasticache_*` | `CacheCluster`, `ReplicationGroup` | `AWS::ElastiCache::*` |
| `queues_streams.*` | `aws_sqs_queue`, `aws_sns_topic`, `aws_kinesis_stream` | `Queue`, `Topic`, `Stream` | `AWS::SQS::Queue`, `AWS::SNS::Topic`, `AWS::Kinesis::Stream` |
| `networking.*` | `aws_vpc`, `aws_subnet`, `aws_security_group`, `aws_lb` | `Vpc`, `SecurityGroup`, `ApplicationLoadBalancer` | `AWS::EC2::VPC`, `AWS::ElasticLoadBalancingV2::*` |
| IAM (Security pillar) | `aws_iam_role`, `aws_iam_policy` | `Role`, `PolicyStatement` | `AWS::IAM::*` |
| Autoscaling | `aws_appautoscaling_*` | `ScalableTarget`, `scaleOnCpuUtilization(...)` | `AWS::ApplicationAutoScaling::*` |

For GCP, map Terraform `google_*` resources analogously (`google_cloud_run_service`, `google_sql_database_instance`, `google_redis_instance`, `google_pubsub_topic`). For Kubernetes: extract `Deployment`/`StatefulSet` replicas and resource requests, `HorizontalPodAutoscaler` bounds, `Service`/`Ingress` topology, `NetworkPolicy`, `ResourceQuota`.

## CI/CD signals that shape architecture decisions

When reading a pipeline, extract these — they bound which proposals are realistic:

| Signal | Where to look | How it shapes advice |
|---|---|---|
| **Deployment strategy** | ECS service update configs, Argo Rollouts `Rollout`, `helm upgrade --atomic`, canary blocks | "Propose canary" only works if the pipeline supports it |
| **Rollout mechanism** | `aws ecs update-service`, `kubectl apply`, `helm upgrade`, `cdk deploy`, `terraform apply` in pipeline | Cross-check against IaC — if CI bypasses IaC, flag it |
| **Deployment frequency** | Workflow triggers (push, schedule, manual) | Monthly deploys = no feature-flag migrations; daily = safer bets |
| **Rollback mechanism** | `rollback` jobs, `helm rollback`, `argocd app rollback` | No rollback path → all proposals must be forward-only-safe |
| **Gates / approvals** | `environment:` protection, manual approvals, required checks | Reliability pillar; bounds how aggressive changes can be |
| **Environment parity** | Separate workflows / stacks for dev / staging / prod | No staging = Reliability WATCH |
| **Secrets handling** | OIDC (`id-token: write`, `role-to-assume`) vs long-lived `aws-access-key-id` | Long-lived keys in CI = Security RISK |
| **Concurrency controls** | `concurrency:` in GHA, `resource_group` in GitLab | Absence = deploy races |
| **Target platform** | What the pipeline actually deploys to | Cross-validate against `compute.*` in Stack Context |
| **Lead time / MTTR proxy** | Matrix/parallel/cache setup, typical run time | Anchors Reliability + Operational Excellence assessment |

## Drift detection — the highest-leverage finding

Cross-check IaC, CI/CD, and runtime. Call out mismatches loudly.

| Source A | Source B | Example mismatch | Implication |
|---|---|---|---|
| IaC (Terraform) | Runtime (telemetry) | `min_capacity = 4` vs 12 tasks steady-state | Autoscaling baseline is stale; next apply churns |
| IaC | Runtime | `db.r6g.xlarge` vs `db.r6g.2xlarge` live | Out-of-band resize — next apply resizes back and OOMs |
| IaC | Runtime | SG opens `0.0.0.0/0:5432`, no public traffic | Dead Security exposure |
| IaC | CI/CD | IaC defines ECS task def; pipeline runs `aws ecs update-service --task-definition` with inline JSON | Split-brain: pipeline wins, IaC drifts forever |
| CI/CD | Runtime | Pipeline deploys `us-east-1` only; runtime shows `us-west-2` too | Orphan region, unmanaged |
| CI/CD | SLO | 45-min deploy, no rollback | Incompatible with 99.95% SLO |
| IaC | IaC | Same resource defined in two modules | Race condition waiting to happen |
| CI/CD | CI/CD | Two workflows can deploy the same service concurrently, no `concurrency:` block | Deploy races |

## Optional: IaC / CI/CD MCP servers

- **`awslabs.cdk-mcp-server`** — read-only CDK stack inspection.
- **HashiCorp Terraform MCP** — read-only registry / module lookups.
- **Terraform Cloud / Enterprise MCP** — read-only workspace and state inspection.
- **Pulumi MCP** — read-only stack inspection.
- **GitHub MCP server** — read-only repo, workflow run, and PR inspection.
- **GitLab MCP server** — read-only project and pipeline inspection.

Prefer these over shelling out to CLIs when available.
