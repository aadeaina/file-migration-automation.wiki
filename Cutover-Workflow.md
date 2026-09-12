# Cutover Workflow

Phase 7, `migration/cutover/`. Two modes, plus a manual-default/opt-in-automatic fallback mechanism, all built on top of [[Data Model]]'s append-only config pattern.

## Config resolution: most specific scope wins

`config_resolution.py`'s `resolve_cutover_config(subtree_path)` picks the most specific active `CutoverConfig` whose scope is either `"global"` or an ancestor of the given path — since a subtree path isn't (and shouldn't be) a foreign key to a config row, this lets different parts of the estate run different cutover strategies without a rigid hierarchy.

## Lag stability: "how many checks" from "how many minutes"

`lag_stability.py` determines whether a scope's shadow sync is stable enough to cut over: lag at or below `max_acceptable_lag_seconds`, held for `lag_stability_window_minutes`. Since `ShadowSyncStatus` doesn't itself store the check interval, `required_consecutive_checks` translates the window into a check count via a **documented assumed cadence** (5 minutes) — if the actual `ContinuousShadowSyncWorkflow`'s interval ever differs, that assumption is the one place to update.

## The two cutover modes

`CutoverWorkflow(scope, mode)`:

- **`shadow_write`** (default) — checks readiness (lag stable under threshold) → final delta pass → flip source read-only → catch-up pass → repoint clients.
- **`hard_freeze`** — skips the readiness check entirely (that's the point of the mode) → announce write-block → single final sync → repoint clients.

Both converge on [[Effective Permission Diffing]]'s sign-off gate before marking the `CutoverRun` `completed` or `blocked` — a workflow can execute every step cleanly and still end up `blocked` if the gate has open entries.

Every action past the readiness check (flip read-only, repoint clients, etc.) is a constructor-injected `Announcer` callback, since there's no real file server in this environment to act on — same dependency-injection shape used throughout the project for untestable-in-this-environment side effects.

## Fallback: manual by default, automatic by opt-in

Both fallback paths read the **same** `subtrees_needing_fallback_review` view (`fallback.py`):

- `list_subtrees_needing_review` — the manual path. Surfaces candidates; a human decides whether to act.
- `evaluate_auto_fallback` — the opt-in automatic path, gated by `CutoverConfig.auto_fallback_enabled`. Guards against duplicate inserts for a subtree already on `hard_freeze`. When it does act, it inserts a new `CutoverConfig` row with `updated_by="system:auto-fallback-workflow"` — the only structural difference from a human's `updated_by="jane.doe"` (see [[Architecture Overview]]'s design-principles section).

Config rows are **deactivated** (`active=False`), never deleted or mutated otherwise — append-only, consistent with `sign_off_policy`.

`AutoFallbackEvaluationWorkflow` wraps `evaluate_auto_fallback` for scheduled/triggered execution, and pages immediately (`auto_fallback_triggered`) via [[Monitoring and Alerting]] the instant a new hard_freeze config is inserted.

## `CutoverRun` — an addition beyond the original schema

The original design's sequence diagram calls for "mark subtree cutover_complete," but no field existed for it in `cutover_config` (which is policy, not an execution record). `CutoverRun` is one row per `CutoverWorkflow` execution — see [[Data Model]].

## Verification

`test_workflow_integration.py` exercises both modes (including an aborted run when lag isn't stable, and a blocked run when the sign-off gate has open entries) and both fallback paths, with `ShadowSyncStatus`/`LagStabilityCheck` rows seeded directly — standing in for the mock USN Journal events / `ContinuousShadowSyncWorkflow` output the brief specifies, since that workflow itself is out of scope (assumed to already be running).
