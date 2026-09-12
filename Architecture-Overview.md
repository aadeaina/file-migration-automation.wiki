# Architecture Overview

## System shape

```
On-prem NTFS file server
        │
        │ (1) crawl + capture ACLs                 [Phase 2: discovery]
        ▼
   MigrationFileStatus (Postgres) ── one row per (file, dest_cloud)
        │
        │ (2) Temporal: ApplyPermissionsForSubtree  [Phase 5: orchestration]
        │      fans out to ApplyPermissionsForBatch
        │      each file: 6 activities
        ▼                                            [Phase 4: cloud adapters]
   ┌─────────┬──────────┬──────────┐
   │  AWS    │  Azure   │   GCP    │
   │ FSx     │ Files    │Filestore │
   │(verbatim│(verbatim │(NFSv4    │
   │ NTFS)   │ NTFS)    │translate)│  [Phase 3: NTFS -> NFSv4 mapping]
   └─────────┴──────────┴──────────┘
        │
        │ (3) diff_subtree: effective-access diff    [Phase 6: diffing]
        ▼
   EffectivePermissionDiff ──> sign_off_gate view ──> blocks/allows cutover
        │
        │ (4) CutoverWorkflow(scope, mode)            [Phase 7: cutover]
        ▼
   shadow_write (gated on lag stability) | hard_freeze (immediate)
        │
        ▼
   Clients repointed to cloud destination
```

Cross-cutting: [[Security]] (Vault-scoped credentials, no secrets in Temporal history) and [[Monitoring and Alerting]] (Alertmanager/Slack, daily digest, dashboards) touch every phase above rather than sitting in the pipeline.

## Why Temporal (not Prefect, not a custom queue)

The brief's requirements are **durable-execution** problems, not ETL-scheduling problems:

- **Parent/child workflow fan-out with `continue_as_new`** for trees too large to fit in one workflow's history.
- **Targeted re-invocation**: after a mapping-table fix, re-run *only* the files that failed under the old version, without re-copying bytes or re-touching already-verified files. This falls out of a single query (`list_pending_file_ids`) rather than a bespoke retry-tracking system.
- **"No secret ever appears in workflow history"** — a guarantee that only makes sense in a system that persists replayable event history in the first place.

Prefect is excellent for "run a DAG of scripts on a schedule and alert on failure" — the common data-engineering case — but doesn't give deterministic replay, child-workflow fan-out, or `continue_as_new`. See [[Design Decisions and Lessons Learned]] for the fuller Temporal-vs-Prefect and Temporal-vs-nats-infra comparisons that were actually discussed before building this.

## Why a single HashiCorp Vault (not per-cloud native secrets managers)

The brief offered both options ("a single Vault instance if you want one system across all three"). A single Vault was chosen because:
- One client, one interface — this environment has no live per-cloud secrets manager access anyway, so three separate integrations would have been three times the code for the same demonstrated behavior.
- The **credential-fetch pattern** — one Vault path and one scoped service identity per cloud (`migration/aws` / `svc-migration-aws`, etc.) — still enforces "no shared credential across clouds," which was the actual security requirement, independent of how many Vault instances back it.

See [[Security]] for the full pattern and how "no secret in workflow history" is proven, not just asserted.

## Why KEDA's built-in `temporal` scaler (not a custom gRPC scaler)

An earlier version of this project shipped a hand-written KEDA `ExternalScaler` service (a gRPC server implementing KEDA's scaler contract, querying Temporal's `DescribeTaskQueue` API directly). This was **discovered to be an unnecessary reinvention**: KEDA has shipped a first-party `temporal` scaler type since before this was written (`pkg/scalers/temporal_scaler.go` in KEDA's own repo), doing the exact same query natively with no custom service required.

This was found by explicitly searching for prior art after being asked "does a community scaler already exist?" — confirmed against KEDA's actual source, not assumed. The custom scaler (~250 lines: a copied `.proto` file, generated gRPC stubs, a Python `grpc.aio` server, a Dockerfile, unit tests) was deleted and replaced with a plain `ScaledObject` using `type: temporal`. See [[Kubernetes Deployment and Scaling]] for the manifest and [[Design Decisions and Lessons Learned]] for the fuller story, including the real bugs hit along the way (a wrong trigger-type name, a Temporal-server-version gap, a race condition).

## Why Alertmanager (not a hand-rolled dedup table)

Phase 9 originally deduplicated page-immediately alerts with a bespoke `AlertLog` table (a plain "have I sent this exact key before" check). A design review flagged this as reinventing what Prometheus Alertmanager already does properly: fingerprint-based dedup, grouping, silencing, and auto-resolve.

The fix: `AlertmanagerChannel.fire(alertname, subject_key, summary, severity)` POSTs labeled alerts to Alertmanager's `/api/v2/alerts`, **never setting `endsAt`** — an issue that keeps getting re-fired stays "firing," and simply stops being reported once fixed, so Alertmanager auto-resolves it via its own `resolve_timeout`. No "mark this fixed" logic lives in this codebase at all. `AlertLog` remains only as the fallback for plain `.send()`-only channels (like a bare Slack webhook) that have no native dedup of their own. See [[Monitoring and Alerting]].

## Design principles carried through from the original schema

These principles (from the original design doc) shape almost every table and workflow:

- **Transfer state and permission state are tracked separately**, even though both are properties of the same file — this is what lets a permission-mapping bug fix be re-applied to just the affected files without re-copying any bytes.
- **Policy is data, not code.** Sign-off rules (`sign_off_policy`) and cutover mode (`cutover_config`) live in versioned tables; tightening or loosening a rule is a row insert, not a code change.
- **History is never overwritten.** Policy and cutover config changes insert new rows and deactivate the old one (`active=False`) rather than updating in place, so an audit can always tell which rule was active when a given file was evaluated (`policy_version_at_eval`).
- **Automated and human decisions are both just rows**, distinguished only by an `updated_by` value (`"jane.doe"` vs. `"system:auto-fallback-workflow"`) — the schema doesn't structurally favor one over the other.

## Single-repo decision

Everything above lives in one repository. See [[Design Decisions and Lessons Learned]] for why this is the right call at the project's current size, and the one condition (adopting GitOps/ArgoCD) under which splitting the `k8s/` manifests into a separate cluster-state repo would become worth it.
