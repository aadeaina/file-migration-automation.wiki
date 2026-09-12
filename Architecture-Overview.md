# Architecture Overview

## System shape

```mermaid
flowchart TD
    NTFS["On-prem NTFS file server<br/>Windows ACLs"]

    subgraph P2["Phase 2 — Discovery"]
        Crawler["crawler.py<br/>walk_tree()"]
    end

    MFS[("migration_file_status<br/>one row per file × dest_cloud")]

    subgraph P5["Phase 5 — Temporal Orchestration"]
        direction LR
        Parent["ApplyPermissionsForSubtree<br/>(parent, continue_as_new)"]
        Child["ApplyPermissionsForBatch<br/>(child, 6 activities/file)"]
        Parent -->|fan out batches| Child
    end

    subgraph P4["Phase 4 — Cloud Adapters"]
        direction LR
        AWS["AWS FSx<br/>verbatim NTFS"]
        Azure["Azure Files<br/>verbatim NTFS"]
        GCP["GCP Filestore<br/>NTFS→NFSv4 (Phase 3)"]
    end

    subgraph P6["Phase 6 — Effective-Permission Diffing"]
        Diff[("effective_permission_diff")]
        Gate{{"sign_off_gate view"}}
        Diff --> Gate
    end

    subgraph P7["Phase 7 — Cutover"]
        direction LR
        Cutover["CutoverWorkflow(scope, mode)"]
        Shadow["shadow_write<br/>(gated on lag stability)"]
        Hard["hard_freeze<br/>(immediate)"]
        Cutover --> Shadow
        Cutover --> Hard
    end

    Clients(["Clients repointed"])

    NTFS --> Crawler --> MFS --> Parent
    Child --> AWS & Azure & GCP
    AWS --> Diff
    Azure --> Diff
    GCP --> Diff
    Gate -->|blocks or allows| Cutover
    Shadow --> Clients
    Hard --> Clients

    Vault[("Vault<br/>scoped credentials")]
    AlertMon["Alertmanager / Slack"]
    Vault -.->|Phase 8: credential fetch, per cloud| Child
    AlertMon -.->|Phase 9: extra_grant, stuck retry,<br/>auto-fallback, auth failure| Diff
    AlertMon -.-> Cutover
```

Cross-cutting: [[Security]] (Vault-scoped credentials, no secrets in Temporal history) and [[Monitoring and Alerting]] (Alertmanager/Slack, daily digest, dashboards) touch every phase above rather than sitting in the pipeline — shown as dashed edges.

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
