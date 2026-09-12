# Design Decisions and Lessons Learned

A record of the choices behind this project that aren't obvious from reading the code alone — including two the project shipped, then reversed after review.

## Orchestration engine: Temporal, not Prefect, not `nats-infra`

**Temporal vs. Prefect.** Prefect is Python-native and fast to start, with built-in scheduling, task-result caching, and strong data/ETL ecosystem integration (dbt, pandas, Dask) — excellent for "run a DAG of scripts on a schedule and alert on failure." What it doesn't give you: deterministic replay (a workflow's exact state surviving a worker crash), child-workflow fan-out with `continue_as_new`, or signals/queries into a running execution. This project's actual requirements — targeted reprocessing of only failed files after a mapping-table fix, cutover state that must persist correctly across days/weeks, "no secret ever appears in workflow history" — are durable-execution problems, which is Temporal's specific strength and not something Prefect's execution model provides. Prefect would have been the wrong tool for exactly the reasons that made it attractive for typical ETL.

**Temporal vs. `nats-infra`** (a separate broker/worker/scheduler package considered for this project). `nats-infra`'s `Session`/`SessionTask` scheduler gives cron-driven runs with retry/backoff, and its broker/worker gives at-least-once RPC dispatch — but neither is a replay-deterministic workflow engine. Reaching the same guarantees this project needs (targeted re-invocation without redoing settled work, idempotent retries at scale, an auditable "why did this workflow do X" history) on top of it would mean hand-building a mini state machine on Postgres + JetStream redelivery — reinventing what Temporal already solved. `nats-infra`'s primitives (distributed locks, KV store) remain legitimate for narrow supporting roles (e.g. a future shadow-sync event bus), just not as the orchestrator.

## Secrets: a single Vault, not three native cloud secrets managers

The brief explicitly offered both options. A single Vault means one client, one interface, and — since this environment has no live per-cloud secrets manager access anyway — no benefit to building three separate integrations for equivalent demonstrated behavior. The actual security requirement ("no shared credential across clouds") is enforced by the credential-fetch pattern itself (one Vault path + one scoped service identity per cloud), independent of how many Vault instances back it. See [[Security]].

## Alerting: Slack, then Alertmanager as the primary path

The user's original choice was a Slack incoming webhook, over email or PagerDuty — simplest to fake/test without real infra. That's still used for the daily digest. But the initial page-immediately dedup mechanism (a hand-rolled `AlertLog` table doing "have I sent this exact key before") was flagged during a later architecture review as the weakest part of that phase: Prometheus Alertmanager already solves dedup, grouping, silencing, and auto-resolve properly, and a bespoke reimplementation of just the dedup piece added real risk (no grouping means one flaky file could spam N separate pages instead of one) for no benefit over the existing tool. `AlertmanagerChannel` now handles this properly — see [[Monitoring and Alerting]] for the mechanism and how it was verified against a real running Alertmanager.

## Autoscaling: KEDA's built-in `temporal` scaler, not a hand-written one

The first version shipped a custom gRPC `ExternalScaler` service — a full implementation of KEDA's scaler contract (`.proto` file copied from KEDA's repo, generated stubs, a Python `grpc.aio` server) querying Temporal's `DescribeTaskQueue` API directly. This turned out to be unnecessary: KEDA has shipped a first-party `temporal` scaler type (`pkg/scalers/temporal_scaler.go`) doing the exact same thing natively, since before this code was written.

This was found by being asked, directly, "is this project reinventing any known wheels?" — followed by an explicit request to check for prior art before trusting the custom build was the only option. A GitHub code search surfaced `temporal-community/temporal-scaling-demo`, whose README referenced "KEDA's Temporal scaler," which was then confirmed by reading KEDA's actual Go source. The custom service (~250 lines across 7 files, plus two dependencies) was deleted and replaced with an 18-line `ScaledObject`. See [[Kubernetes Deployment and Scaling]] for the manifest and the two real bugs (a Temporal-server-version gap, a race condition) hit while re-verifying the replacement against a live cluster.

## The general lesson from both reversals

Both the `AlertLog` table and the custom KEDA scaler *worked* — they passed their tests, they were verified against real infrastructure, they did what they were supposed to do. Neither was a bug. They were still worth removing, because "it works" and "it's the right amount of code for this problem" are different questions, and the second one requires checking whether the problem was already solved by something you're already depending on (KEDA) or a tool built for exactly this (Alertmanager) before writing new code to solve it yourself.

## Single repo, not partitioned

Everything — the Django app, Temporal workflows/activities, and Kubernetes manifests — lives in one repository, because they're one deployable unit (a single Docker image, one set of migrations, one worker process) with no independent release cadence or ownership boundary yet. Splitting them would mean versioning a shared library just to keep model/DTO definitions in sync across repo boundaries, for zero current benefit. The one condition under which this should change: adopting GitOps (ArgoCD/Flux), where the convention is a separate "cluster-state" repo holding manifests and pinned image tags, decoupled from the app repo driving CI. That's worth doing once there's a real CD pipeline and multiple environments to manage — not before.

## Known, deliberate simplifications (not bugs)

- **`broken_inheritance` detection** ([[Discovery and Permission Mapping]]) tracks one ancestor chain of explicit inheritable ACEs, not a full NTFS propagation engine — it doesn't model the `NP` no-propagate flag beyond "stops at this level," or owner-of-ACE precedence edge cases.
- **Effective-access deny precedence** ([[Effective Permission Diffing]]) uses "any deny for a category wins," not NTFS's actual canonical ACE-order evaluation (explicit deny → explicit allow → inherited deny → inherited allow, stopping at first match). Correct for category-level diffing purposes; not a full permission evaluator.
- **`inheritance_divergence` detection** is NTFS-side only — the NFSv4 ACE4 model here doesn't carry an "this ACE was inherited" bit through the `nfs4_setfacl`/`nfs4_getfacl` round trip.
- **`required_consecutive_checks`** ([[Cutover Workflow]]) assumes a 5-minute shadow-sync check cadence since `ShadowSyncStatus` doesn't store the actual interval — documented as the one place to update if `ContinuousShadowSyncWorkflow`'s real cadence differs.

## Use cases beyond the literal one

The direct use case is on-prem-to-multicloud file-server migration with permission fidelity as a compliance requirement. The patterns transfer further than the literal ACL logic:
- The Temporal fan-out/`continue_as_new`/targeted-reprocessing skeleton applies to any large-record transformation with a versioned business-rule table that gets corrected over time (a pricing engine after a rate-table fix, ETL after a schema-mapping bug).
- The effective-access-diff + policy-as-data sign-off gate generalizes to any compliance-gated migration needing human or automated approval of drift before cutover.
- Shadow-write/hard-freeze with manual-default/opt-in-automatic fallback is a generic zero-downtime cutover pattern, not specific to files.
- The KEDA + Temporal scale-to-zero worker pool is reusable for any bursty batch workload on Kubernetes.

What doesn't transfer without real rework: the NTFS↔NFSv4 ACE translation table and the NTFS-specific crawler anomaly detection are genuinely protocol-specific — reusing this for, say, a SharePoint-to-Google-Drive permission migration would mean rebuilding [[Discovery and Permission Mapping]] entirely while keeping the orchestration/diffing/cutover/security/monitoring scaffolding.
