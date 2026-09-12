# Kubernetes Deployment and Scaling

`k8s/` + `Dockerfile`. The horizontally-scalable piece is the Temporal worker: a stateless process polling a shared task queue, so N pod replicas means N times the parallel activity throughput with zero workflow code changes — Temporal's task queue is a shared work queue by construction.

## The manifest set

| File | Purpose |
|---|---|
| `Dockerfile` | Multi-stage `uv sync` build; `CMD` runs the worker (`migration.orchestration.worker`) |
| `00-namespace.yaml`, `05-config.yaml` | Namespace, `ConfigMap` (DB/Temporal host settings), `Secret` (**placeholder creds** — replace before using this anywhere real) |
| `10-postgres.yaml`, `20-temporal.yaml` | Demo-grade in-cluster Postgres and an all-in-one `temporalio/auto-setup` Temporal server + UI. **Not how you'd run these in production** — see below. |
| `30-migrate-job.yaml` | One-shot `Job` running `manage.py migrate` |
| `40-worker-deployment.yaml` | The worker `Deployment` (2 replicas by default) |
| `41-worker-hpa.yaml` | **Option A**: plain CPU-based `HorizontalPodAutoscaler` |
| `50-keda-scaler.yaml` | **Option B**: KEDA, scaling on Temporal's own task-queue backlog |
| `90-smoke-test-job.yaml` | Not part of the standing deployment — a one-shot `Job` proving the worker actually processes work |

`41-worker-hpa.yaml` and `50-keda-scaler.yaml` are **mutually exclusive** — a Deployment can only have one autoscaler targeting it. Apply exactly one.

## For production, not this demo setup

- Managed Postgres (RDS/Cloud SQL), not the in-cluster `emptyDir`-backed one here.
- Temporal Cloud or the official multi-service `temporal-helm-charts`, not `temporalio/auto-setup` (which runs frontend/matching/history/worker as one process — fine for a demo, not for HA).

## Scaling option A: CPU-based HPA

Simple, no extra components. The weakness: CPU is a poor proxy for "is there work waiting" — a worker can be CPU-idle while starved for work (waiting on a slow ACL read), or CPU-busy while efficiently draining a large backlog.

## Scaling option B: KEDA, native `temporal` scaler

Scales on Temporal's own task-queue backlog for `"file-migration"` — the metric that actually reflects real work waiting — and gets genuine **scale-to-zero**: `minReplicaCount: 0` means no pods running (and nothing polling) between migration runs, scaling up the moment real backlog appears.

Uses **KEDA's built-in `temporal` scaler type** directly:

```yaml
triggers:
  - type: temporal
    metadata:
      endpoint: "temporal.file-migration.svc.cluster.local:7233"
      namespace: "default"
      taskQueue: "file-migration"
      targetQueueSize: "50"
      enableTLS: "false"  # our demo Temporal server doesn't speak TLS
```

### This replaced a hand-written scaler service

An earlier version of this repo shipped a custom gRPC `ExternalScaler` (a `.proto` file, generated stubs, a Python `grpc.aio` server, a Dockerfile, tests — ~250 lines) doing the exact same `DescribeTaskQueue` query KEDA's built-in scaler already does. This was found to be unnecessary by searching for prior art (`temporal-community/temporal-scaling-demo`) and confirming the native scaler in KEDA's own source (`pkg/scalers/temporal_scaler.go`) — see [[Design Decisions and Lessons Learned]] for the full story.

Requires KEDA installed in the cluster:
```bash
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda -n keda-system --create-namespace
```

### Two real bugs hit while verifying this against a live cluster

1. **Temporal server version gap.** `approximate_backlog_count` needs Temporal Server 1.25+; `temporalio/auto-setup:1.24` silently returns zeroed backlog stats with no error. Found by testing live and noticing backlog always read 0, not by reading changelogs. `20-temporal.yaml` pins `1.29.7`.
2. **A race condition, not a manifest bug.** Setting `WORKER_DEMO_MODE=1` via `kubectl set env` at the same moment as applying the `ScaledObject` raced the resulting rollout against KEDA's immediate scale-to-0 decision, killing a new pod before it could pick up work. Fixed by letting each settle before the next — the env var lives on the Deployment's pod template regardless of ordering, so this was a one-time test-sequencing issue, not a real defect.

## The smoke test

`scripts/k8s_smoke_test.py` starts a real `ApplyPermissionsForSubtree` workflow against the in-cluster Temporal server and asserts the file reaches `verified` — proving the worker `Deployment` actually processes work, not just that the pods start. Requires `WORKER_DEMO_MODE=1` on the worker so its activities use fakes for a fixed fixture instead of shelling out to `icacls`/`robocopy`, which don't exist on this plain Linux image.

## What was actually verified live (not just deployed)

**CPU HPA path**: built the image, deployed the full stack, ran the migrate `Job`, brought up 2 worker replicas, ran the smoke test to `verified`, then manually scaled to 5 replicas and ran it 3 more times to confirm multiple pods correctly share the same task queue. (`kind` has no `metrics-server` by default, so the HPA's own CPU target reads `<unknown>` there — the scaling *mechanism*, more replicas draining the same queue, is what was verified.)

**KEDA path**: installed KEDA via Helm, deployed the native `temporal` trigger `ScaledObject` with `minReplicaCount: 0`. Watched the full lifecycle live: idle → KEDA scaled the Deployment to 0 on its own (watched the pods actually terminate) → started the smoke test with zero workers running → KEDA detected real backlog and scaled to 1 (watched the pod go Pending → ContainerCreating → Running) → the workflow reached `verified` → after the cooldown with no more backlog, scaled back to 0. The DB row's `workflow_id` field was checked to rule out a stale cached result explaining an unexpectedly-fast first success.

## Quickstart

```bash
docker build -t file-migration-automation:latest .
kind create cluster --name file-migration-test
kind load docker-image file-migration-automation:latest --name file-migration-test
kubectl apply -k k8s/
kubectl -n file-migration wait --for=condition=Complete job/migrate --timeout=90s

# Pick ONE scaling option:
kubectl apply -f k8s/41-worker-hpa.yaml
# --- or ---
helm repo add kedacore https://kedacore.github.io/charts
helm install keda kedacore/keda -n keda-system --create-namespace
kubectl apply -f k8s/50-keda-scaler.yaml

kubectl -n file-migration rollout status deployment/migration-worker

# Smoke test (temporary demo mode):
kubectl -n file-migration set env deployment/migration-worker WORKER_DEMO_MODE=1
kubectl -n file-migration rollout status deployment/migration-worker
kubectl -n file-migration apply -f k8s/90-smoke-test-job.yaml
kubectl -n file-migration wait --for=condition=Complete job/k8s-smoke-test --timeout=60s
kubectl -n file-migration logs job/k8s-smoke-test
kubectl -n file-migration set env deployment/migration-worker WORKER_DEMO_MODE-
```

## Beyond a single cluster

See [[Design Decisions and Lessons Learned]] for the fuller discussion of what Kubernetes does and doesn't fix at scale — worker replicas parallelize I/O-bound activity execution, but Postgres sizing and Temporal Server's own scaling (if self-hosted) are separate concerns Kubernetes autoscaling doesn't touch.
