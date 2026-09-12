# Cloud Adapters

Phase 4, `migration/cloud_adapters/`. A common `CloudAdapter` protocol (`base.py`) with three methods — `transfer`, `apply_permissions`, `verify` — implemented three times, deliberately asymmetrically.

## Why AWS/Azure and GCP are fundamentally different adapters

The trust relationship between the on-prem AD forest and each cloud's managed AD means SIDs/principals already resolve correctly everywhere — **no SID translation table is needed**. That makes AWS FSx and Azure Files easy: both carry NTFS ACLs across **nearly verbatim** during transfer (`Robocopy /SEC` for AWS, `AzCopy` with permission-preservation flags for Azure). GCP Filestore speaks NFSv4.1 ACEs — a structurally different format — so it's the one leg that needs real per-file ACE translation.

### AWS / Azure (`aws.py`, `azure.py`)

`apply_permissions`/`verify` are **verification steps, not translation steps** — they re-read the destination ACL and compare ACE counts against the source (`verbatim_acl.py`'s `verify_acl_carried_over`). If the counts match, the transfer step already did the real work.

### GCP (`gcp.py`)

The adapter with real engineering effort, per the brief's own framing ("this is where the real engineering effort belongs"): byte copy via Storage Transfer Service, then per-ACE `translate_ace` (Phase 3) + apply via `nfs4_setfacl` (`nfs4_acl.py`), with review-queue routing for any non-`exact` mapping encountered.

## `runner.py` — the DB-update layer

Maps each adapter's `TransferResult`/`PermissionResult`/`VerifyResult` back onto `MigrationFileStatus` rows (`permission_status`, `ace_count_source`/`ace_count_dest`, `retry_count` on failure, etc.). This is the piece [[Temporal Orchestration]]'s activities call into — Phase 5 doesn't reimplement this bookkeeping, it reuses it.

## Dependency injection, throughout

Every adapter takes its `Transport` / ACL reader / ACL applier as a constructor argument, defaulting to the real implementation (shells out to `robocopy`/`azcopy`/`nfs4_setfacl`) but swappable for tests. This is the same shape used consistently across the whole project (see the discovery module's `FakeACLReader`/`DictACLReader`, and the demo/smoke-test fixtures in [[Kubernetes Deployment and Scaling]]).

**No live cloud accounts in this environment.** `boto3`, `azure-sdk-for-python`, and `google-cloud-filestore` aren't wired in — the CLI-based transports (`robocopy`/`azcopy`) are the production-shaped defaults, and swapping them for direct SDK calls is a drop-in change behind the same `Transport` protocol once real cloud accounts exist. Tests exercise each adapter's actual logic (batching, error handling, count bookkeeping, ACE translation, review-queue dedup) against fakes, not against real cloud APIs.
