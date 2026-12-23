# Roadmap

Each milestone ends with a written result in `docs/` and a decision before the next one starts. All tests use a dedicated test PBS, disposable data and a dedicated cloud test folder.

## M1 – Local feasibility (done)

PBS 4.2 against `rclone serve s3` on a local backend: backup, incremental backup, sync, verify, prune, GC, empty-cache reattach, interrupted writes. Result: [local feasibility report](docs/local-feasibility.md).

## M2 – Google Drive measurement

Repeat M1 with rclone on a Google Drive test folder, using an OAuth client limited to the `drive.file` scope and one gateway writer.

Acceptance criteria:

- [ ] Every M1 scenario passes, and every restore matches its source byte for byte.
- [ ] After each acknowledged PUT, the object exists on Drive with the expected size and hash, checked directly on Drive rather than through the gateway.
- [ ] Interrupted uploads and a gateway restart leave no visible partial objects; retries succeed.
- [ ] GC and empty-cache reattach complete within PBS timeouts at a representative object count (at least 10 000 chunks; target 50 000+).
- [ ] Recorded per run: data volume, object and folder counts, wall time, Drive request and 403/429 retry counts, cold listing time.
- [ ] Extrapolated duration and Drive quota usage for a first full upload and for daily incrementals at about 150 GB and 500 GB.

## M3 – Implementation decision

Pick one option based on M2 and record the reasoning and effort estimate in `docs/`:

- (a) **Package rclone**: rclone meets all M2 criteria. Ship configuration, templates and documentation only.
- (b) **Thin layer in front of rclone**: object count or per-object API overhead is the blocker, for example by packing chunks. Requires a durable index, conditional writes, crash recovery and safe space reclamation.
- (c) **Dedicated gateway**: a correctness gap remains after rclone tuning and an upstream fix attempt.

Bugs found in rclone are reported or fixed upstream first.

## M4 – Implementation

- [ ] Container image and LXC instructions running next to PBS.
- [ ] Setup guide: OAuth sign-in by the user with their own Google OAuth client ID (rclone's shared client ID is heavily rate limited from April 2027), `crypt` or PBS client-side encryption, PBS datastore settings.
- [ ] Health check and basic metrics (requests, retries, errors, latency).
- [ ] Automated tests: S3 compatibility subset used by PBS, interrupted-write and restart scenarios.
- [ ] Cleanup procedure for orphaned temporary uploads on the backend.
- [ ] Documented limits and a restore drill.

## M5 – Further providers (work in progress)

OneDrive and pCloud, then others, each with the M2 criteria.
