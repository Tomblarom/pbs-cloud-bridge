# PBS with rclone S3 on Google Drive

PBS 4.2 works functionally against `rclone serve s3` on Google Drive: every M1 scenario passed, every restore matched its source byte for byte, and every object that could be compared (all probe PUTs and 8 074 cached PBS files) was present on Drive with the expected size and MD5. Three measured results decide whether rclone alone is enough:

1. **Concurrent conditional PUTs create duplicate Drive objects** with rclone's default settings. PBS itself cannot trigger this in a single-PBS setup, but rclone's conditional-write guarantee does not hold on Drive.
2. **Throughput is limited by directories, not by bytes.** PBS stores each chunk in one of 65 536 prefix directories. rclone creates Drive folders at about 0.5 per second and walks a cold directory tree at about 0.3 s per directory. A first upload of 100 GB is estimated at about 12 hours, and a GC listing of 14 000 chunks took 33 minutes. No 403 or 429 response occurred in about 128 000 Drive API calls.
3. **Deletes are trashes.** Prune and GC issued zero `files.delete` and zero `files.emptyTrash` calls, the trashed object count matched the S3 deletes, and a pruned snapshot was restored from the Drive trash.

## M2 criteria

| Criterion | Status |
| --- | --- |
| Every M1 scenario passes, restores match byte for byte | Met, including a 40 GiB logical restore of 10 240 chunks. |
| Acknowledged PUTs checked directly on Drive | Met for all probe PUTs and for every cached PBS file. About 6 100 chunk objects were present but not independently comparable, because the PBS cache held only zero-byte markers for them. rclone's own size and MD5 check and a full restore cover them. |
| Interrupted uploads and gateway restart leave no visible partial objects | Met with `--vfs-cache-mode off`. |
| GC and empty-cache reattach at 10 000 chunks or more | Met at 14 148 chunk objects, but GC takes 33 minutes for the listing alone. The 50 000 target was not reached. |
| Per-run records (volume, objects, folders, wall time, retries, listing time) | Recorded above. There were no 403 or 429 responses, so no rate-limit retries could be counted. |
| Delete behaviour | Met. Only `PATCH {"trashed":true}`. `files.emptyTrash` was deliberately not tested. |
| Extrapolation for 100 GB, 500 GB and 1 TB | Below, with the stated assumptions. |

## Test setup

The lab ran on December 23 and 24, 2026 in a disposable Debian 13 container without any network interface, with PBS server 4.2.16-3, PBS client 4.2.16-2 and rclone 1.76.1. rclone ran in a second container with network access. The two containers talked over a Unix socket that was relayed to a loopback port inside the PBS container, so PBS saw an HTTPS S3 endpoint with a pinned certificate fingerprint, SigV4 and path-style addressing. rclone used `--vfs-cache-mode off` for every run that counts toward M2 (runs with another cache mode are labelled as comparisons), one gateway process, and the Drive remote confined to a dedicated lab folder with the `drive.file` scope and the maintainer's own OAuth client ID. rclone's configuration was mounted read-only. PBS had its own persistent cache and client-side encryption, except for the chunk-count test, which is described below. Source data came from a random generator.

During the early runs another workload shared the same OAuth client. All timings in the first results table were measured in that period, **under concurrent load on the same OAuth client**. Throughput, scale and throttling numbers were measured without that load unless labelled otherwise. rclone ran with `-vv --dump headers`, and request counts come from those logs.

Direct Drive checks used a separate rclone process on the same remote (`lsjson --hash`, `md5sum`), not the gateway. For PBS-driven runs, each chunk and metadata file in the PBS cache was compared by MD5 and size with the Drive listing.

## Results

| Test | Result | Time |
| --- | --- | ---: |
| PBS `s3 check`, then create S3 datastore | Passed. | 5.2 s, 10.3 s |
| First backup, 128 MiB random, encrypted | 38 chunk objects. All 42 cached files matched Drive by size and MD5. | 59 s |
| Incremental backup, 64 MiB changed | Uploaded 64.1 MiB, reused 63.9 MiB. | 36 s |
| Restore of both snapshots (from PBS cache) | Byte for byte. No Drive reads. | 2.2 s each |
| Local PBS sync job into the Drive datastore, 32 MiB | 10 chunks. Restore matched. | 29 s |
| Verify, 3 snapshots | Reads every chunk from Drive. 0 errors. | 91 s |
| Prune `keep-last=1` | Older snapshot removed. | 3.2 s |
| GC, default grace period | 21 unreferenced chunks (64.1 MiB) deferred. | 3.1 s |
| GC, one-minute lab grace period | 21 chunks removed, 21 files trashed. | 49 s |
| Restore of the pruned snapshot after `rclone backend untrash` and reattach with an empty cache | Byte for byte, read from Drive. Full Verify afterwards: 0 errors. | 46 s restore, 61 s untrash |
| Reattach with an empty cache, 80 objects | Passed. | 13 s |
| PBS `skip-if-none-match-header` quirk | `s3 check`, 8 MiB backup and restore passed. | 23 s backup |
| Cancel a throttled backup, then retry | No snapshot after cancelling. Retry restored byte for byte. | 30 s retry |
| Kill the gateway during a throttled backup, restart, retry | Client failed with an S3 upload error. No snapshot. Retry restored byte for byte. | 22 s retry |

## Scale: 14 000 chunk objects

PBS 4.2 rejected fixed-index images with `--chunk-size` below 4096 KiB (`fixed writer ... detected multiple end chunks`), even on a local datastore, so small chunks could not raise the object count. The scale runs used sparse images in which every 4 MiB chunk holds a unique 16-byte marker and compresses to about 200 bytes. Object count, directory count and API calls per object are realistic. Data volume is not.

| Run | Content | Result | Time |
| --- | --- | --- | ---: |
| Real data A1 | 2 GiB random, encrypted, default pacer | 569 PUTs, 3 790 Drive calls, 0 retries. | 888 s (2.3 MiB/s) |
| Real data A2 | 2 GiB random, `--drive-pacer-min-sleep 10ms --drive-pacer-burst 200` | 573 PUTs. The pacer is not the limit. | 898 s (2.3 MiB/s) |
| Realistic layout | Image with random digests, 4 MiB chunks | Stopped at about 2 000 chunks. Rate fell from 0.6 to 0.35 chunks/s as directories accumulated. | not completed |
| Concentrated layout G1 | 10 240 chunks whose digests fall into 2 048 prefix directories, unencrypted | 10 244 PUTs, 1 913 folders created, 40 562 Drive calls, 0 retries. 0.45 chunks/s while creating directories, 2.8 chunks/s into existing ones. | 8 858 s |
| Direct Drive check at scale | 14 324 objects in 5 702 chunk directories | 8 074 non-empty cache files matched Drive by size and MD5. 6 093 cache entries were zero-byte markers and were not comparable. Duplicate names appeared only in probe keys. | 20.5 s listing |
| GC with empty marking work, cold gateway | 14 148 chunk objects, 24 index files | Completed, no timeout. 5 814 directory list calls. | 1 990 s |
| Same GC repeated | The default 5-minute directory cache had expired for most directories. | Completed. 5.2 k list calls again. | 1 879 s |
| GC removing unreferenced chunks | 2 161 chunks | 2 161 files trashed, 4 163 `PATCH` calls, 0 `DELETE`. | 6 435 s |
| Reattach with an empty cache | 14 148 chunks, 13 snapshots | Passed after restarting the PBS daemons (see failures). Fetches indexes and manifests only. | 50 s |
| Restore of the 10 240-chunk image (40 GiB logical) from an empty cache | `cmp` and SHA-256 identical to the source. 10 290 ranged `GET`s and 9 740 list calls. | 10 248 s (4.0 MiB/s) |

The concentrated layout makes the dominant per-directory cost smaller than a real datastore of the same chunk count would see. The realistic run shows the per-directory cost directly, and the extrapolation below uses per-directory rates.

## Delete behaviour

- rclone trashes by default. One S3 `DELETE` of a key sends `PATCH {"trashed":true}` for the file and for each parent folder that became empty. A single deletion of `dir1/k1` produced three `PATCH` calls. Across 27 gateway logs with about 128 000 Drive responses (97 159 `GET`, 24 907 `POST`, 4 861 `PATCH`) there was no `DELETE` request and no call to the `files/trash` endpoint. All responses were 200, 206 or 308.
- GC of 2 161 chunks produced 4 163 `PATCH` calls: 2 161 files and 2 002 folders. After the run, 2 163 trashed files existed under `.chunks` on Drive, the 2 161 from GC and two from a manual test. The count matches the S3 deletes exactly.
- The 21-chunk GC (64.1 MiB) moved the account's reported trash from 1.0 to 65.1 MiB, and "Used" did not decrease. The account's "Used" figure also changed because of other activity on the account, so only the Trashed figure and the object counts are usable.
- Recovery drill: `rclone backend untrash` on the lab remote restored 46 items (files and folders) in 61 s. Reattaching with an empty cache and restoring the pruned snapshot read the chunks from Drive and matched the source byte for byte. A full Verify reported 0 errors. No duplicate names appeared after the untrash.
- `files.emptyTrash` with the gateway token was **not tested**. If a `drive.file` token were allowed to call it, the call would permanently delete the trash of the whole account, including unrelated data. This should be tested with a throwaway account.

## Write semantics and failure recovery

- Objects of 0 B, 1 B, 1 MiB, 4 MiB, 8 MiB, 8 MiB + 1 B and 24 MiB were uploaded with `If-None-Match: *`. Each was present on Drive with the expected size and MD5 directly after the 200 response. A second conditional PUT returned 412 and left the object unchanged. An unconditional replacement succeeded.
- A client that aborted a 25 MiB PUT left nothing on Drive, neither for a new key nor for a replacement. A PUT in flight showed nothing on Drive until it finished. After `SIGKILL` of the gateway during two PUTs, the Drive file names were unchanged, the S3 `GET` returned 404, and the retry succeeded. Killing the gateway during a PBS backup made PBS fail with `failed to upload chunk to s3 backend`, and the retry completed. PBS can leave an empty unfinished snapshot directory in its local cache after such a failure. It holds no objects on Drive.
- rclone compares size and MD5 of each uploaded object with the values Drive returns (`Size and md5 of src and dst objects identical` in the debug log).

### Duplicate objects under concurrent conditional PUTs

With `--vfs-cache-mode off`, two concurrent `PUT` requests with `If-None-Match: *` for the same new key both returned 200 in 7 of 7 attempts, and Drive held **two objects with the same name**. Unconditional concurrent PUTs behave the same. The S3 view shows one key. An S3 `DELETE` trashes one object, and the other one reappears after the directory cache expires.

This matches the rclone documentation and the source. For remotes that cannot write partial files, such as Drive, `PutObject` writes directly to the final path, so the per-key lock and the second condition check in `commitObject` are skipped. The first check is not atomic against another write through the same gateway.

Can PBS trigger it? In the PBS source, `insert_chunk_cached` takes a per-digest lock before it checks its cache and uploads, so two sessions of one PBS instance cannot upload the same digest at the same time. Two concurrent backups of identical new data uploaded each chunk once. Only chunks, namespace markers and protection markers use `If-None-Match`. Duplicates therefore need a second writer on the same bucket, such as a second PBS instance, a manual upload, or a retry after a lost response.

Effect of a duplicate on PBS, tested by duplicating a referenced chunk: Verify of the whole datastore passed and restores worked, because both copies held the same bytes. GC deletes one copy per run, so a duplicated unreferenced chunk survives the first GC and is removed by the second. No data was lost.

With `--vfs-cache-mode minimal --vfs-write-back 0s`, all four races returned 200 and 412 and left one object, because the upload goes through a temporary object and a locked rename. **This is a labelled comparison, not a recommended setting.** With the default write-back delay of 5 s, a PUT returned in 0.05 s while Drive did not yet hold the object in 2 of 5 cases, which violates "acknowledge only after the cloud accepted the object". With `--vfs-write-back 0s` the object was on Drive at acknowledgement in 5 of 5 cases, but nothing documents that guarantee, and the mode needs local cache space and leaves temporary objects (`.rclone_temp_put_*`) on Drive after a crash.

## Suspected rclone issues

Not reported upstream.

1. **Conditional PUT is not atomic on Drive** (see above). Minimal reproduction: `rclone serve s3 drive:test --auth-key A,B --addr 127.0.0.1:8080`, then two concurrent signed `PUT /bucket/k` with `If-None-Match: *`. Both return 200, and `rclone lsf drive:test/bucket` lists `k` twice. A candidate fix is to take the commit lock around the existence check for remotes without partial uploads.
2. **Drive folder creation and directory lookups are serialized.** `lib/dircache` holds `dc.mu` in `FindDir` across API calls. `rclone copy emptydirs/ drive:x --create-empty-src-dirs --transfers 16` with 200 empty folders took 212 s. Eight separate rclone processes created 25 folders each in 35 s (5.7 folders per second), both into eight different parents and into one shared parent (36 s). A cold S3 listing of 100 chunk directories took 30 s, unchanged by `--fast-list` or `--checkers 16`. Drive itself accepts the requests in parallel, so the limit is inside one rclone process.
3. **`DeleteObjects` deletes one key after another.** GC removal ran at about 0.5 chunks/s, with two `PATCH` calls and about five list calls per chunk.
4. **Empty parent folders are trashed after each delete**, which doubles the calls for chunk directories that held one chunk.
5. **A killed upload can leave an empty directory marker** key (`vmini/`) in the S3 listing in cache mode `minimal`.
6. **Sporadic HTTP 500 `file does not exist` on concurrent PUTs into a new directory.** It occurred 9 times in the logs: 7 of 1 000 PUTs in the 256-directory experiment with 24 parallel clients, and once each in two PBS runs. PBS retried and finished those backups. Reproduction: 24 parallel signed PUTs of distinct keys under 256 not yet existing prefixes.

## Failures and observations

- **Reattach after `datastore remove` failed three times** with `failed to create temporary content folder in {store_base}: No such file or directory` when the same datastore name was recreated with a new cache path in the same PBS daemons. Restarting `proxmox-backup-api` and `proxmox-backup-proxy` fixed it. The same sequence had worked at small scale. The cause was not isolated. The message contains the unexpanded placeholder `{store_base}`.
- **The PBS `--chunk-size` option is unusable below 4096 KiB** in this PBS version, as described above.
- **Folder deletion is refused under `drive.file`.** `rclone purge` of a lab folder, with trash or with `--drive-use-trash=false`, failed with `403 appNotAuthorizedToChild` ("may not have granted the app write access to all of the children"), even for a folder that held only empty folders created by the same client. Cleaning up needed `rclone delete --drive-use-trash=false` for the files, the same with `--drive-trashed-only` for trashed files, and `rclone rmdirs` for the empty folders. The file deletion of about 16 000 objects took 22 minutes and the folder removal about 0.3 s per folder. The M4 cleanup procedure has to work file by file.
- `rclone` logs `Failed to save config` when it refreshes its token against the read-only configuration mount. It continues with the token in memory.
- The 5-minute default directory cache made two GC runs started 2 minutes apart almost equally slow. On a separate test gateway with 1 000 objects in 256 directories, the cold listing took 81 s, a repeat 0 s, and a repeat after 5.5 minutes of idle time 81 s again. With `--dir-cache-time 168h` the repeat after 5.5 minutes took 0 s. A long directory cache is only safe while the gateway is the single writer, because changes made on Drive directly (for example an untrash) stay invisible until the gateway restarts. A GC with the long cache was not measured at full scale.

## Extrapolation

Assumptions: 3.95 MB average chunk (measured for random data), 65 536 prefix directories, a random digest distribution, 0.5 new directories per second (measured 0.65 falling to 0.35 as the tree grew to about 5 700 directories; larger trees are not measured and are probably slower), 4.5 chunks per second into existing directories (measured lower bound with 4 MiB objects), 0.3 s per directory for a cold GC listing, 0.49 chunk deletions per second, and a daily change of 2%.

| Datastore | Chunks | Directories touched | First full upload | Daily incremental | Daily GC (list + delete) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 100 GB | 25 000 | 21 000 | about 12 h | about 12 min | about 2.3 h |
| 500 GB | 127 000 | 56 000 | about 36 h | about 20 min | about 6.7 h |
| 1 TB | 253 000 | 64 000 | about 47 h | about 22 min | about 8.9 h |

Drive requests are not the limit. The runs used at most 6 calls per second, about 4 calls per PUT on average and about 7 for a PUT that creates a directory. A first upload needs about 0.15 million (100 GB) to 1 million calls (1 TB). Drive documents per-minute limits per project and per user, and no 403 or 429 appeared in 128 000 calls. The 750 GB per day upload limit is not reached by 100 GB or 500 GB.

Trash quota: deleted chunks stay in the Drive trash for 30 days and count against the quota. With 2% daily change and daily GC, steady-state trash is about 60% of the datastore size (60 GB, 300 GB, 600 GB), so total Drive use is about 1.6 times the datastore. Folder trash adds objects but no bytes.

## Reproduce

1. Build a Debian 13 image with the Proxmox Backup Server and client packages. Start PBS in a container without a network. Start `rclone serve s3` in a second container with the lab remote, `--auth-key`, a TLS certificate, `--vfs-cache-mode off`, `-vv --dump headers`, and a Unix socket as `--addr`. Mount the socket into the PBS container and relay a loopback port to it. Add a path-style endpoint with the certificate fingerprint and a pre-created bucket folder, run `proxmox-backup-manager s3 check`, and create an S3 datastore plus a local one.
2. Repeat the M1 scenarios from the [local feasibility report](local-feasibility.md): two-file encrypted backup, incremental backup, local sync, Verify, prune, GC with `gc-atime-cutoff=1`, reattach with an empty cache, the skip-if-none-match quirk, a throttled backup that is cancelled, and a gateway kill.
3. After each step list the bucket folder directly with `rclone lsjson -R --hash`, bypassing the gateway, and compare size and MD5 with the PBS cache files and the signed PUT probes (`curl --aws-sigv4`).
4. Count Drive requests and status codes with `grep -A1 'HTTP REQUEST'` and `grep -A1 'HTTP RESPONSE'` on the debug log. For the delete tests count `PATCH` and `DELETE` requests and compare `rclone lsf --drive-trashed-only` with the S3 delete counts. Recover with `rclone backend untrash` on the remote folder.
5. For the race test send two concurrent signed PUTs with `If-None-Match: *` for one new key and list the key directly on Drive.
6. For the scale test create a sparse image of N chunks with a unique 16-byte marker at every 4 MiB offset, back it up with `proxmox-backup-client backup name.img:path`, and run GC with `gc-atime-cutoff=1`.

## Implications for M3

- **Option (a), rclone as is, is not sufficient.** All functional criteria pass, but the 14 000-chunk GC takes half an hour and the first upload of 100 GB takes about half a day. Both costs scale with the number of chunk directories.
- **A thin layer is smaller than packing chunks.** The cost follows the 65 536-directory layout, not object count or bytes. A key-rewriting layer that maps `.chunks/<4 hex>/<digest>` to fewer directories would remove most directory creation and listing cost without a durable index. A layout experiment on a separate gateway (200-byte objects, 24 parallel PUTs) gave: one flat directory, 2 025 keys, 0.8 PUTs/s (each PUT re-lists the growing directory) and a cold listing of 5.0 s; 256 directories, 1 000 keys, 2.6 PUTs/s including the creation of all 256 directories and a cold listing of 81 s (0.33 s per directory). A few hundred directories of at most 1 000 entries each looks like the useful middle: about 250 s of cold listing for 250 000 chunks instead of hours. Only up to 2 000 objects were tested, so this needs confirmation at 250 000 objects before it is relied on.
- **The upstream fixes are small and independent:** a commit lock for remotes without partial uploads, finer locking in `dircache`, and parallel deletion in `DeleteObjects`. Each can be proposed with the reproductions above.
- **The duplicate-object risk is acceptable only with one PBS and one gateway.** The gateway must be the only writer to the bucket. A start-up check for duplicate names is a cheap guard.
- **Deletion protection:** with rclone defaults, deletes are trashes and recoverable for 30 days. The gateway must not run with `--drive-use-trash=false`, and `rclone cleanup` must not be used.
- **Reattach and restore need an operator note:** restart the PBS daemons after removing the datastore configuration.
