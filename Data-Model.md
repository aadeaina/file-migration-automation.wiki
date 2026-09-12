# Data Model

Django/Postgres schema in `migration/models.py`. `ArrayField`/`JSONField` mean Postgres is required (not a swappable backend).

## Managed tables

### `migration_file_status` — the central record

One row per (file, destination cloud). Everything else either references this table or aggregates it.

| Column | Purpose |
|---|---|
| `source_path` / `dest_cloud` / `dest_path` | Identity of the file and where it's going |
| `transfer_status` | Byte-copy pipeline state — **independent of `permission_status`** |
| `permission_status` | ACL-translation pipeline state |
| `mapping_table_version` | Which version of the rights/inheritance mapping table produced the current permission result — the field that makes targeted reprocessing possible |
| `ace_diff_detail` | Populated only on a verification mismatch, keeping the common case lean |
| `retry_count` | Incremented on an `apply_acl` failure; feeds the stuck-retry page-immediately alert |
| `workflow_id` | Ties the row back to the Temporal execution that last touched it |

### `effective_permission_diff` — per-identity mismatches

Child of `migration_file_status`. One row per (file, identity) pair where source and destination *effective access* disagrees.

| Column | Purpose |
|---|---|
| `identity` | The user/group whose access differs |
| `source_access` / `dest_access` | Access **categories** (read/write/execute/delete/change_permissions), not raw ACE bits |
| `mismatch_type` | `missing_grant`, `extra_grant`, `inheritance_divergence`, or `unresolvable_identity` |
| `severity` | Drives alerting tier — `extra_grant` is `critical` (a security regression), the rest are `warning`/`info` |
| `policy_version_at_eval` | Which sign-off policy was active when this row was judged — protects audits from a later policy change retroactively altering history |

### `diff_exception` — approved overrides

Child of `effective_permission_diff`. `approved_by`/`reason` required, not optional — lets a `require_exception` policy action pass a specific file without weakening the policy for everything else.

### `sign_off_policy` — the blocking rules

Versioned, editable. `policy_version` groups a rule set and is also stamped onto diff rows. `action` is `block`, `require_exception`, or `log_only`. Only one row per `mismatch_type` should be `active` at a time.

### `cutover_config` — mode and thresholds per scope

One active row per scope (`global` or a specific subtree path — [[Cutover Workflow]] resolves which one governs a given file). `mode` is `shadow_write` (default) or `hard_freeze`. `auto_fallback_enabled` is opt-in per scope, default `false`.

### `shadow_sync_status` / `lag_stability_check`

Current lag snapshot per subtree, and the history of individual checks feeding the fallback-review view. `consecutive_stable_checks` prevents one lucky reading from triggering cutover during a lull.

### `cutover_run` (added beyond the original schema)

One row per `CutoverWorkflow` execution — distinct from `cutover_config`, which is policy, not an execution record. The original design's own sequence diagram calls for "mark subtree cutover_complete" but no field existed for it; this table is that.

### `mapping_review_queue_entry` (added beyond the original schema)

Phase 3's review queue: any non-`exact`-confidence NTFS→NFSv4 mapping is routed here on first encounter, deduped per `(ntfs_right, object_type, mapping_table_version)`.

### `alert_log` (added beyond the original schema)

Fallback dedup for plain `.send()`-only notification channels (see [[Monitoring and Alerting]]) — superseded by Alertmanager's own fingerprint dedup when `ALERTMANAGER_URL` is configured.

## Unmanaged models (database views)

Created via `migrations.RunSQL`, not Django's schema builder — Django has no concept of `CREATE VIEW`.

| View | Backs |
|---|---|
| `permission_migration_summary` | Dashboard: counts by `(dest_cloud, permission_status, mapping_table_version)` |
| `sign_off_gate` | **The** blocking-decision view — joins `effective_permission_diff` against `sign_off_policy`, left-joins `diff_exception`. Never reimplemented in Python; always queried directly. |
| `subtrees_needing_fallback_review` | Subtrees with ≥5 lag-stability failures in the last 24h |
| `migration_health_overview` | Dashboard: transferred/verified/failed counts and open `extra_grant` count per cloud |

`permission_migration_summary` and `sign_off_gate` use `row_number() OVER ()` as a synthetic `id` since neither has a naturally unique column — fine since these are read-only reporting views, never written back to.

## Why every managed model sets an explicit `db_table`

The hand-written `RunSQL` views hardcode table/column names (`migration_file_status`, `effective_permission_diff`, etc.). Django's default naming (`<app_label>_<modelnamelowercase>`, e.g. `migration_migrationfilestatus`) would not match, so every managed model in `models.py` sets `db_table` explicitly to the snake_case name the views expect.

## Entity relationships

Only two relationships are enforced foreign keys (`MigrationFileStatus → EffectivePermissionDiff → DiffException`). Everything else — policy to diffs, config to subtrees — is **matched by value** at query time (`mismatch_type`, `subtree_path`, `scope`), deliberately: policy and config rows are meant to be looked up by their current active state, not tied to a specific file or check forever.
