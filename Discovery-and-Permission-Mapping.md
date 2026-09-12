# Discovery and Permission Mapping

Covers Phase 2 (`migration/discovery/`) and Phase 3 (`migration/permission_mapping/`).

## Discovery (Phase 2)

### Crawling

`crawler.py`'s `walk_tree(root, acl_reader)` recursively walks the source tree, reading each file/directory's ACL and producing a `ManifestEntry` (path, size, depth, ACL, anomaly flags). It's a **generator, not a list-builder** — at 2M+ files, materializing the whole tree in memory before returning would be the difference between constant memory and holding every file's ACL data in RAM at once for files nobody's processing yet.

### Anomaly detection

Three anomalies are flagged per entry:
- `orphaned_sid` — an identity that doesn't resolve to a name (a SID literally printed by `icacls`, matched via regex)
- `explicit_deny_ace` — any deny ACE present
- `broken_inheritance` — an ACE that should have propagated down from an ancestor's inheritable grant but is missing on this entry

The inheritance-chain check is a **deliberately simplified model** of NTFS propagation — it tracks one ancestor chain of explicit inheritable ACEs and checks whether each descendant still carries them, but doesn't model the `NP` (no-propagate) flag beyond "stops at this level" and doesn't model owner-of-ACE precedence edge cases. It's built to catch the common real-world failure mode (an ancestor grants access, a descendant is mysteriously missing it), not to be a full NTFS inheritance engine.

### Manifest storage: JSONL, not a JSON array

`manifest.py` writes one JSON object per line, not a single `json.dumps([...])` array — `write_manifest` never holds more than one entry in memory, and `read_manifest` is a generator. This format change was made specifically for the 2M-file scale case; the manifest doubles as the "raw-ACL store keyed by file path" the brief asks for, so there's no separate parallel store.

### Loading into the database

`load_manifest_into_db` consumes the manifest (which may be a generator) in `batch_size`-row chunks via `bulk_create`, rather than building every row in memory before one call. At 2M files × 3 clouds = 6M rows, that's the difference between bounded memory and 6M model instances held at once. `collect_created=False` skips accumulating the return list too, for callers that don't need every created row back.

### Testing without real NTFS

`FakeACLReader` (in `discovery/testing.py`) lets tests build a real directory tree on disk and inject ACLs by relative path, since macOS/Linux dev machines don't have NTFS. `DictACLReader` is the sibling for tests that need to key by exact absolute path instead (used across the orchestration/security/cutover integration tests and the Kubernetes smoke test's demo-mode fixture).

## NTFS → NFSv4 mapping (Phase 3)

### The mapping table is data, versioned and editable

`permission_mapping/data/ntfs_to_nfsv4_v1.json` — every NTFS right from the brief, mapped to its NFSv4 ACE4 bit(s), each with a **confidence tier**:
- `exact` — a clean, unambiguous mapping
- `partial` — `ReadExtendedAttributes`/`WriteExtendedAttributes` (NFSv4 doesn't have a perfectly matching concept)
- `policy_decision` — `TakeOwnership` (mapping this correctly depends on policy choices NFSv4 doesn't structurally force)

The table being a JSON file (not inline code) means a mapping fix is a data change, re-versioned (`version` field), not a code deploy.

### The translator is a pure function

`translate.py`'s `translate_ace(ntfs_ace, object_type, mapping_table) -> TranslationResult` has no I/O, no DB access — trivially unit-testable, and every mapping row has a corresponding test verified against hand-computed expected output (including an explicit-deny-ACE case and an inheritance-flag case).

### Non-exact mappings route to a review queue

`review_queue.py` is the one place in Phase 3 with I/O: any mapping row with confidence other than `exact`, on first encounter of that `(ntfs_right, object_type, mapping_table_version)` pattern, gets a `MappingReviewQueueEntry` row rather than being applied silently. Deduped so it's only queued once per pattern, not once per file.

## Where this feeds into the rest of the system

- Discovery's output (`MigrationFileStatus` rows) is what [[Temporal Orchestration]]'s `list_pending_file_ids` query scopes against.
- The mapping table's `version` field is exactly what makes **targeted reprocessing** possible: a file's `mapping_table_version` column records which version last produced its current permission state, so a mapping-table fix can be re-applied to only the affected files.
- The review queue feeds [[Monitoring and Alerting]]'s dashboard (mapping-table confidence distribution).
