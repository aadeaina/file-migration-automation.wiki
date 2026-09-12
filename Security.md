# Security

Phase 8, `migration/security/`. Secrets manager: **a single HashiCorp Vault instance across all three clouds** — see [[Architecture Overview]] for why this was chosen over three separate per-cloud native managers.

## The credential-fetch pattern

`credentials.py` defines one Vault path and one scoped service identity per cloud:

| Cloud | Vault path | Service identity |
|---|---|---|
| AWS | `migration/aws` | `svc-migration-aws` |
| Azure | `migration/azure` | `svc-migration-azure` |
| GCP | `migration/gcp` | `svc-migration-gcp` |

`fetch_scoped_credential(dest_cloud, secrets_client)` is called **fresh, inside the activity that needs it** (wired into `apply_acl`'s GCP branch — the actual ACL-write call site), never stored on a long-lived object, never returned from the activity. No shared "migration" credential exists across clouds — a compromised AWS credential's blast radius is structurally scoped to AWS's own least-privilege role.

## How "no secret in Temporal workflow history" is actually true

The resulting `ScopedCredential` never appears in `ApplyACLInput`/`ApplyACLResult` or any other dataclass that crosses the Temporal activity boundary — and that boundary is exactly what gets recorded in workflow history. This isn't a convention being followed; it's a structural property of which types the activity input/output dataclasses declare.

**This was proven, not just asserted.** `test_workflow_integration.py` runs the real Phase 5 workflow with a `FakeSecretsClient` returning an obviously-identifiable fake secret, then pulls the *entire* recorded history — both the parent workflow and the child batch workflow (the six per-file activities, including `apply_acl`, run inside the child, not the parent) — and asserts the secret string never appears in the raw serialized bytes.

To confirm the test was meaningful and not vacuously passing, the credential was **deliberately leaked** into `ApplyACLResult` during development, the test was re-run and confirmed to fail, and the leak was reverted. This caught a real bug along the way: the first version of the test only checked the parent workflow's history, missing that the six per-file activities actually execute inside the child `ApplyPermissionsForBatch` workflow.

## Audit logging, distinct from file-level state

`audit_log.py` logs every ACL-write call with the service identity that made it, the file path, and the result — separate from `MigrationFileStatus`'s own state tracking (which answers "where is this file right now," not "who wrote this specific ACL and did it succeed").

## The paging hook

`paging.py`'s `page_immediately(event, detail, channel)` is the funnel every "page now" event in the system goes through — not just authentication failures here in Phase 8, but also [[Cutover Workflow]]'s auto-fallback trigger and [[Monitoring and Alerting]]'s poll-based checks. It always logs at CRITICAL regardless of whether a channel is configured, and dispatches to whichever interface the given channel implements (`.fire()` for Alertmanager, `.send()` for a plain Slack webhook) — see [[Monitoring and Alerting]] for the full dispatch logic.

`AuthenticationError` is a distinct exception type (subclassing `OSError`) so callers can page on it specifically rather than treating it as an ordinary transient I/O failure to just retry.
