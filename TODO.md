# Roadmap

Each milestone ends with a written result in `docs/` and a decision before the next one starts. All tests use a dedicated test PBS, disposable data and a dedicated cloud test folder.

## M1 – Local feasibility (done)

PBS 4.2 against `rclone serve s3` on a local backend: backup, incremental backup, sync, verify, prune, GC, empty-cache reattach, interrupted writes. Result: [local feasibility report](docs/local-feasibility.md).

## M2 – Google Drive measurement (done)

Repeat M1 with rclone on a Google Drive test folder, using an OAuth client limited to the `drive.file` scope and one gateway writer. Result: [Google Drive measurement](docs/google-drive-measurement.md). Functionally correct, but slow: cost follows the 65 536 chunk directories, and concurrent conditional PUTs can create duplicate Drive objects.

Acceptance criteria:

- [x] Every M1 scenario passes, and every restore matches its source byte for byte.
- [x] After each acknowledged PUT, the object exists on Drive with the expected size and hash, checked directly on Drive rather than through the gateway.
- [x] Interrupted uploads and a gateway restart leave no visible partial objects; retries succeed.
- [x] GC and empty-cache reattach complete within PBS timeouts at a representative object count (at least 10 000 chunks; target 50 000+). Reached 14 148 chunks; 50 000 not tested.
- [x] Recorded per run: data volume, object and folder counts, wall time, Drive request and 403/429 retry counts, cold listing time.
- [x] Delete behaviour: zero `files.delete` and `files.emptyTrash` calls during prune and GC; trashed object count matches gateway deletes; quota effect of the trash recorded; a pruned snapshot is restored byte for byte from the Drive trash. Whether a `drive.file` token can call `files.emptyTrash` is still untested.
- [x] Extrapolated duration and Drive quota usage for a first full upload and for daily incrementals at generic datastore sizes of 100 GB, 500 GB and 1 TB.

## M3 – Implementation decision

Pick one option based on M2 and record the reasoning and effort estimate in `docs/`:

- (a) **Package rclone**: rclone meets all M2 criteria. Ship configuration, templates and documentation only.
- (b) **Thin layer in front of rclone**: object count or per-object API overhead is the blocker. Either a deterministic key rewrite into fewer, larger directories (no index needed; M2 suggests this removes most of the cost, to be confirmed at 250 000 objects), or packing chunks, which requires a durable index, conditional writes, crash recovery and safe space reclamation.
- (c) **Dedicated gateway**: a correctness gap remains after rclone tuning and an upstream fix attempt.

Every option must also meet the deletion-protection criteria below.

Bugs found in rclone are reported or fixed upstream first. Candidates from M2, each with a reproduction in the report: non-atomic conditional PUT on Drive, serialized folder lookups in `lib/dircache`, sequential `DeleteObjects`, sporadic HTTP 500 on concurrent PUTs into a new directory.

### Deletion protection (applies to M3 and M4)

Chosen tier for consumer Google accounts: **Drive trash with a configuration check.** A `drive.file` token can technically delete permanently, and consumer accounts offer no role that only allows trashing. The guarantee is therefore enforced by configuration, not by permission: it covers bugs, operator mistakes and PBS-side errors for 30 days, but not a stolen token. A Google Workspace shared drive with the gateway as Content manager would give a permission-based guarantee; it is documented as an untested option.

- [ ] The gateway never deletes permanently: every S3 DELETE becomes a move to the Drive trash, and nothing calls `files.delete` or `files.emptyTrash`.
- [ ] The gateway refuses to start if Drive trash is disabled or the scope is not `drive.file`.
- [ ] Data deleted through the gateway stays recoverable from the Drive trash for 30 days without the gateway's help, and the procedure is documented.
- [ ] PBS prune and GC still work. A test shows a full prune + GC cycle without errors and a byte-for-byte restore of a pruned snapshot from the trash.
- [ ] The documentation states the limits: configuration rather than permission, the 30-day window, trashed data counting against storage quota.

Background and sources: [Drive deletion protection](docs/drive-deletion-protection.md).

## M4 – Implementation

- [ ] Container image and LXC instructions running next to PBS.
- [ ] Setup guide: OAuth sign-in by the user with their own Google OAuth client ID (rclone's shared client ID is heavily rate limited from April 2027), `crypt` or PBS client-side encryption, PBS datastore settings.
- [ ] Nothing reaches the cloud unencrypted: either the synced snapshots are already encrypted by the PBS client, or the bridge uses rclone `crypt`. A test confirms that stored objects contain no plaintext.
- [ ] PBS integration guide: S3 endpoint (path-style, certificate fingerprint, `Skip If-None-Match` off), S3 datastore with a dedicated local cache, and a local sync job from an existing datastore, with prune and GC schedules.
- [ ] Health check and basic metrics (requests, retries, errors, latency).
- [ ] Automated tests: S3 compatibility subset used by PBS, interrupted-write and restart scenarios.
- [ ] Cleanup procedure for orphaned temporary uploads on the backend. It must work file by file: `drive.file` refuses folder purges (`appNotAuthorizedToChild`).
- [ ] Start-up check for duplicate object names on Drive that reports them and never resolves them by deleting. The gateway must be the only writer to its bucket.
- [ ] Test with a throwaway account whether a `drive.file` token can call `files.emptyTrash`.
- [ ] Start-up self-check that refuses to run if the scope is not `drive.file` or Drive trash is disabled, with a test.
- [ ] Documented limits, the 30-day recovery window, trash quota (about 60% of the datastore at 2% daily change), the untrash procedure and a restore drill, including the PBS daemon restart needed after removing and re-adding a datastore.
- [ ] Optional: a dedicated Google Cloud project per workload until per-client-ID quota and visibility are tested.

## M5 – Further providers (work in progress)

OneDrive and pCloud, then others, each with the M2 criteria.
