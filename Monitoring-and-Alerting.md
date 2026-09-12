# Monitoring and Alerting

Phase 9, `migration/monitoring/`. Three alert tiers, sourced directly from existing tables — no new instrumentation was built where an existing table already had the signal.

## Two notification channels, two different jobs

- **Alertmanager** (`ALERTMANAGER_URL`) — the primary path for page-immediately alerts. Dedup, grouping, silencing, and auto-resolve are Alertmanager's job, not this codebase's.
- **Slack webhook** (`SLACK_WEBHOOK_URL`) — used for the daily digest (a periodic summary, not a per-item alert needing fingerprint dedup) and as a fallback page-immediately channel when Alertmanager isn't configured.

This is a two-stage design, not the original one. See below and [[Design Decisions and Lessons Learned]] for why the alert-dedup mechanism changed after it shipped.

## `alertmanager.py` — the dedup mechanism, and why it doesn't need to be one

`AlertmanagerChannel.fire(alertname, subject_key, summary, severity)` POSTs to Alertmanager's `/api/v2/alerts`, labeled by `(alertname, subject)`. It **deliberately never sets `endsAt`**: an issue that keeps getting re-fired stays "firing" in Alertmanager's model, and simply stops being reported once it's fixed — at which point Alertmanager auto-resolves it via its own `resolve_timeout` (5 minutes by default). No "mark this fixed" logic exists anywhere in this codebase.

This was verified against a **real** local Alertmanager (not just mocked HTTP calls): firing the same `(alertname, subject)` three times (two identical, one distinct) and checking `/api/v2/alerts` confirmed exactly 2 distinct alert objects existed, with `endsAt` auto-set 5 minutes out by Alertmanager itself.

### Why this replaced a hand-rolled dedup table

The original implementation used an `AlertLog` table — a plain "have I sent this exact key before" check. A design review flagged this as reinventing what Alertmanager already solves properly (dedup, grouping, silencing). `AlertLog` still exists as the fallback for channels that only implement `.send()` (like a bare Slack webhook, which has no native dedup of its own) — `security/paging.py`'s `page_immediately()` dispatches on `hasattr(channel, "fire")` to decide which path to use.

## `page_immediately.py` — the four page-immediately conditions

| Condition | Mechanism |
|---|---|
| New `extra_grant` row | Poll-based scan over `EffectivePermissionDiff` |
| File stuck retrying past threshold | Poll-based scan over `MigrationFileStatus.retry_count` (incremented on `apply_acl` failure) |
| Auto-fallback mode change | Event-driven — fires the instant `evaluate_auto_fallback` inserts a row ([[Cutover Workflow]]) |
| Cloud API auth failure | Event-driven — fires the instant `fetch_scoped_credential` fails ([[Security]]) |

For the two poll-based checks: with a `FiringChannel` (Alertmanager), every *currently open* issue is re-fired every run — dedup is Alertmanager's job. With a plain channel, `AlertLog` gates so only a genuinely new row pages.

## `daily_digest.py`

`missing_grant`/`inheritance_divergence` open-diff counts, files stuck in `failed` past an age threshold, and unactioned `subtrees_needing_fallback_review` entries — all read straight off existing tables, sent once as a summary (no per-item dedup concern).

## `dashboard.py`

Throughput and completion percentage per cloud (via the `migration_health_overview` view) and mapping-table confidence distribution — query-only, no alerting behavior.

## The deliverable test

`test_end_to_end_alert.py` seeds a real `extra_grant` via [[Effective Permission Diffing]]'s actual `diff_file` function (not a hand-built row), runs the page-immediately check through a real `SlackWebhookChannel` pointed at a local HTTP server standing in for Slack, and confirms the POST actually arrives with the right content. Verified genuine — not vacuously passing — by temporarily breaking the check's underlying query, confirming the test failed, then reverting.

## The runbook

See [[Runbook]] — organized by symptom, each with the specific table/view to query first, cross-referenced against every phase above.
