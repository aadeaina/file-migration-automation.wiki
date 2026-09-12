# Temporal Orchestration

Phase 5, `migration/orchestration/`. This is where [[Cloud Adapters]] actually get called at scale, with the durability/retry/reprocessing guarantees the brief required. See [[Architecture Overview]] for why Temporal was chosen over Prefect or a custom queue.

## Workflow structure

- **`ApplyPermissionsForSubtree`** (parent) — queries for files still needing permission work under a subtree via `list_pending_file_ids`, fans batches out to concurrent `ApplyPermissionsForBatch` (child) workflows, and calls `continue_as_new` once a subtree has more candidates than fit in one run. This is what keeps a workflow's history bounded no matter how large the tree is.
- **`ApplyPermissionsForBatch`** (child) — iterates a batch (500–1000 files), calling six activities per file.

## The six per-file activities

`ReadSourceACL`, `ResolveIdentity`, `TranslateACE`, `ApplyACL`, `VerifyACL`, `WriteAuditRecord` — bound methods on `MigrationActivities`, constructor-injected with adapters/readers exactly like [[Cloud Adapters]].

**`ApplyACL` is idempotent by construction**: for GCP it always `set_acl`s the *complete* target ACE list — never appends — so a retry just re-asserts the same target state. For AWS/Azure it re-delegates to the adapter's own verify-only `apply_permissions`, since there's nothing to "set" (the ACL already carried over verbatim during transfer).

## Targeted re-invocation: one query, not a separate code path

The brief requires supporting re-invocation scoped to `WHERE permission_status = 'failed' AND mapping_table_version = <old version>` after a mapping-table fix, without touching already-verified files or re-copying bytes. This falls out of `list_pending_file_ids`'s single query: it returns anything **not yet `applied`/`verified` under the current `mapping_table_version`**, which covers both a first run (`pending`) and a post-mapping-fix re-run (`failed` under an old version) identically. Since the workflow never calls `transfer()` at all, a re-run structurally cannot re-copy bytes — it's not a rule being followed, it's a rule being impossible to violate.

## Why `dto.py` exists

Temporal's default JSON data converter can't serialize Python's `frozenset`, which the internal ACE/mapping-table types use throughout. `dto.py` provides plain-list mirrors (`AceDTO`, `NFSv4AceDTO`) that cross the activity boundary, with conversion functions to/from the internal types.

## `worker.py`

The worker entrypoint uses `UnsandboxedWorkflowRunner`, since these workflows' activities go through the Django ORM and Temporal's default sandbox isn't a good fit for that combination. Determinism inside the workflow bodies themselves is preserved by construction — no direct I/O, no non-deterministic calls; all I/O happens in activities.

`WORKER_DEMO_MODE=1` switches `MigrationActivities` to use the same fakes `scripts/demo_run.py` uses (`FakeTransport`, `FakeNfs4AclApplier`, a dict-keyed ACL reader for a fixed fixture) instead of the real defaults — this is what lets the [[Kubernetes Deployment and Scaling]] smoke test prove a full `pending → verified` run in a plain Linux container with no real file server or cloud APIs reachable.

## Verification

`test_workflow_integration.py` runs a real local worker against a fixture: verifies `pending → applied → verified`, then simulates a mapping-table fix and re-run, confirming only the affected file is reprocessed and `transfer_status` is untouched. Marked `temporal_integration` and excluded from the default `pytest -q` run since it needs a live Temporal server (see [[CI and Testing]]).

**A real bug caught during initial development**: activity results were silently deserializing to plain dicts instead of the expected dataclasses, because activities were referenced by string name in `workflow.execute_activity(...)` calls without an explicit `result_type=` — Temporal has no type hint to reconstruct the dataclass without it, and workflow code that accessed an attribute on the "result" (actually a dict) would have failed only at runtime, silently, in a way that's easy to miss without actually running the workflow end to end.
