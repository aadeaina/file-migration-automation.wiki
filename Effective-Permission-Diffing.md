# Effective Permission Diffing

Phase 6, `migration/diffing/`. Deliberately **decoupled from the transfer/permission workflows** — a plain, idempotent batch function, not a Temporal workflow, runnable independently against any subtree at any time, per the brief.

## Effective access, not raw ACE comparison

`effective_access.py` reduces a raw ACE (NTFS) or ACE4 (NFSv4) list into **effective access categories** — read/write/execute/delete/change_permissions — per identity, applying **deny precedence**: a deny for a category always wins over an allow for that same category, regardless of ACE order. Raw ACE diffing would produce noise (two ACLs can be byte-different but grant identical effective access); this stores the comparison that actually matters.

It also tracks whether any contributing grant was inherited vs. explicit — the basis for `inheritance_divergence` (source and destination grant the *same* access, but one does it via inheritance and the other explicitly, which matters operationally since an explicit grant won't automatically update if the parent's inherited permissions later change). This is **only meaningful on the NTFS side** — NFSv4 ACE4 round-tripped through `nfs4_setfacl`/`nfs4_getfacl` doesn't carry that bit in this project's model, so GCP-side inheritance-divergence detection is a known, documented limitation, not a bug.

## The diff itself is a pure function

`diff.py`'s `diff_effective_access(source, dest, orphaned)` has no I/O, no DB access, and produces four mismatch types with severity:

| `mismatch_type` | Severity | Meaning |
|---|---|---|
| `extra_grant` | `critical` | Destination grants access the source never had — a security regression |
| `missing_grant` | `warning` | Destination is missing access the source had |
| `inheritance_divergence` | `info` | Access matches; how it's granted doesn't |
| `unresolvable_identity` | `warning` | An identity couldn't be evaluated at all (orphaned SID) |

## `run_diff.py` — the I/O wrapper, and its idempotency rule

Reads source/dest ACLs, calls the pure diff function, writes `EffectivePermissionDiff` rows. Reruns are idempotent in a specific way: a file's **unreviewed** diffs are recomputed and replaced each time, but a diff that already carries a review decision (e.g. an approved `DiffException`) is left alone **as long as the recomputed state still matches what was reviewed**. If the underlying access changes after review, a fresh row is created rather than silently trusting stale sign-off.

### Scalability fixes (2M+ files)

- `diff_subtree` streams its candidate `MigrationFileStatus` rows via `.iterator()` instead of Django's default queryset caching, which would otherwise hold the entire matched result set in memory.
- `diff_file` does **one query, not two**, for the common case of a file with no prior diffs and nothing new to report — verified with a `CaptureQueriesContext` assertion in the test suite, not just claimed.

## The sign-off gate: a query, never a reimplementation

`gate.py` queries the `sign_off_gate` database view directly — it never reimplements that view's blocking logic in Python. The view (defined in `migrations/0002_create_reporting_views.py`) is the single source of truth for what blocks stage promotion; `blocked_entries_for_subtree`/`is_subtree_blocked` are thin wrappers around it.

## Where this feeds into the rest of the system

[[Cutover Workflow]]'s `CutoverWorkflow` calls into the diff gate before marking a run `completed` — a sign-off gate with open blocking entries halts cutover regardless of how clean the sync itself was. [[Monitoring and Alerting]]'s page-immediately check for new `extra_grant` rows scans this table directly.
