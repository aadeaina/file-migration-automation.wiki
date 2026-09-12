# file-migration-automation

On-prem-to-multicloud file & permission migration automation: migrates files and NTFS folder/file ACLs from an on-prem Windows file server to **AWS FSx for Windows File Server**, **Azure Files** (AD-joined), and **GCP Filestore** (NFSv4.1) simultaneously, preserving permission fidelity to the extent each destination's model allows.

This wiki documents the architecture, design decisions, and operational procedures behind it. For setup/quickstart commands, see the [repo README](https://github.com/aadeaina/file-migration-automation#readme) — this wiki is the "why" and "how it fits together," the README is the "how to run it."

[![Tests](https://github.com/aadeaina/file-migration-automation/actions/workflows/tests.yml/badge.svg)](https://github.com/aadeaina/file-migration-automation/actions/workflows/tests.yml)

## The core problem

Permission fidelity, not just byte copying. Trust relationships between the on-prem AD forest and each cloud's managed AD mean identity resolution (SIDs → principals) is already solved infrastructure — the hard part is that **GCP Filestore speaks NFSv4.1 ACEs, a structurally different permission model from NTFS ACLs**, while AWS FSx and Azure Files carry NTFS ACLs across nearly verbatim. That asymmetry shapes almost every architectural decision in this project.

## Start here

| If you want to... | Read |
|---|---|
| Understand the overall system and why Temporal/KEDA/Vault/Alertmanager were chosen | [[Architecture Overview]] |
| Understand the database schema and its design principles | [[Data Model]] |
| Understand how files are discovered and ACLs translated | [[Discovery and Permission Mapping]] |
| Understand how bytes/permissions actually move to each cloud | [[Cloud Adapters]] |
| Understand the Temporal workflows that drive the migration | [[Temporal Orchestration]] |
| Understand how permission drift is detected and gated | [[Effective Permission Diffing]] |
| Understand the cutover process (shadow-write vs hard-freeze) | [[Cutover Workflow]] |
| Understand credential handling and the security model | [[Security]] |
| Understand alerting, dashboards, and the runbook | [[Monitoring and Alerting]] |
| Deploy this to Kubernetes and scale it | [[Kubernetes Deployment and Scaling]] |
| Understand the CI pipeline | [[CI and Testing]] |
| Triage a live incident | [[Runbook]] |
| Understand *why* certain choices were made (and reversed) | [[Design Decisions and Lessons Learned]] |

## Project status

All 9 phases of the original implementation brief are built:

1. Data model (Django/Postgres)
2. Discovery crawler
3. NTFS → NFSv4 rights mapping
4. Per-cloud transfer adapters (AWS/Azure/GCP)
5. Temporal orchestration
6. Effective-permission diffing
7. Cutover workflow
8. Security (Vault-based credentials, audit logging)
9. Monitoring, alerting, runbook

Plus a Kubernetes deployment with two interchangeable autoscaling strategies (CPU-based and KEDA queue-depth-based), and a GitHub Actions CI pipeline that runs on every push.

## Repository layout

```
migration/
  models.py              # Phase 1: schema
  discovery/              # Phase 2: crawler + manifest
  permission_mapping/     # Phase 3: NTFS -> NFSv4 mapping table + translator
  cloud_adapters/         # Phase 4: AWS/Azure/GCP transfer + permission adapters
  orchestration/          # Phase 5: Temporal workflows/activities for permission application
  diffing/                # Phase 6: effective-permission diffing + sign-off gate
  cutover/                # Phase 7: shadow_write/hard_freeze cutover + fallback
  security/               # Phase 8: Vault credentials, audit log, paging hook
  monitoring/             # Phase 9: Alertmanager/Slack channels, digest, dashboard
  tests/                  # cross-cutting DB-integration tests
k8s/                       # Kubernetes manifests (Postgres, Temporal, worker, autoscaling)
scripts/                   # demo_run.py, k8s_smoke_test.py
Dockerfile
.github/workflows/tests.yml
RUNBOOK.md
```
