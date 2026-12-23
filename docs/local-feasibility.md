# PBS with rclone S3 on a local backend

PBS 4.2 could back up, verify, sync, prune, collect garbage, and recover encrypted snapshots through `rclone serve s3` on a local filesystem. The next test should use the same gateway with Google Drive. The choice of implementation depends on the Drive results.

## Test setup

The lab ran on December 22, 2026 in a disposable Debian 13 container with an isolated network namespace and loopback access. It used PBS server 4.2.16-3, PBS client 4.2.16-2, and rclone 1.76.1. The S3 endpoint used HTTPS with a pinned certificate fingerprint, SigV4, path-style addressing, and `--vfs-cache-mode off`. PBS had its own persistent cache. The test data came from a random source, and the PBS client encrypted the backups. Each duration below is wall time for one command on the local lab.

## Results

| Test | Result | Time |
| --- | --- | ---: |
| PBS `s3 check` with default provider settings | Passed with conditional PUT enabled. | 0.080 s |
| Create S3 datastore | Passed, including PBS's access-time check. | 11.46 s |
| First direct backup | 128 MiB backed up. The backend held 28 chunk objects. | 1.91 s |
| Incremental direct backup | Changed 64 MiB of input. PBS uploaded 65.13 MiB and reused 62.87 MiB. The backend held 43 chunk objects. | 0.88 s |
| Restore of latest direct snapshot | All 128 MiB matched the source files byte for byte. | 1.19 s |
| Local PBS sync job from filesystem datastore to S3 datastore | 32 MiB copied in 11 chunks. The restored files matched the source. | 1.07 s sync, 0.38 s restore |
| Verify before pruning | All three snapshots passed, with zero reported errors. | 2.05 s |
| Prune with `keep-last=1` | Removed the older direct snapshot and retained the newer one. | 0.15 s |
| Garbage collection with the default grace period | Found 14 unreferenced chunks totalling 65.13 MiB and deferred them for the grace period. | 3.06 s |
| Garbage collection with a one-minute lab grace period | Removed all 14 unreferenced chunks. The backend count fell from 54 to 40. | 3.05 s |
| Restart and reattach with an empty PBS cache directory | PBS fetched the existing indexes and manifests from S3. Both retained snapshots restored byte for byte, and a subsequent Verify reported zero errors. | 11.25 s reattach, 2.12 s and 0.66 s restores, 2.06 s Verify |
| PBS `Skip If-None-Match header` enabled | `s3 check` passed. A separate 8 MiB backup restored byte for byte. | 0.082 s check, 1.70 s backup, 0.17 s restore |
| Cancel and retry a throttled PBS backup | Cancellation left 11 committed chunks and no completed snapshot. The retry restored all 24 MiB byte for byte. | 5 s before cancellation, 0.55 s retry, 0.34 s restore |

### Write semantics and failure recovery

- Signed `PUT` with `If-None-Match: *` returned HTTP 200 on creation and 412 on a second write to the same key. Two concurrent PUTs returned one 200 and one 412, and the stored bytes matched the successful request. An unconditional replacement returned HTTP 200 and changed the object. Keep the PBS compatibility switch off for this rclone version. rclone documents the boundaries of its conditional-write guarantee, including changes made directly on the backing remote. [rclone S3 server documentation](https://rclone.org/commands/rclone_serve_s3/#limitations)
- An interrupted 8 MiB signed PUT produced no successful response. A new key returned 404, and a separately interrupted replacement left the old object intact. The successful retry had all 8 MiB in the backend when the client received success.
- Killing rclone after about 124 KiB had reached a temporary file left one backend file. After the container restarted, the final key still returned 404 and the S3 listing contained zero keys for that upload. The retry wrote the full 8 MiB and matched the input. rclone reserves and hides these temporary files from S3 listings. A production cleanup procedure would need to account for them at the backend, using an age threshold longer than any in-flight upload. [rclone temporary object cleanup](https://rclone.org/commands/rclone_serve_s3/#cleaning-up-temporary-objects)
- Keep rclone's VFS write-back disabled when success must mean the backend has accepted the object. PBS's persistent local cache is a separate component and is required for its S3 datastore. [rclone write-back semantics](https://rclone.org/commands/rclone_serve_s3/#multipart-uploads-and-the-vfs-cache) · [PBS S3 datastore documentation](https://pbs.proxmox.com/docs/storage.html#datastores-with-s3-backend)

## Reproduce the local test

1. Install the tested PBS server and client in a throwaway Debian 13 environment. Generate lab-only credentials and a TLS certificate there. Start rclone with an empty config, a disposable local bucket, a loopback listener, and `--vfs-cache-mode off`. Add a path-style PBS endpoint with the certificate fingerprint. Run `proxmox-backup-manager s3 check`, then create an S3 datastore with a dedicated cache directory and a second datastore on a local filesystem. [PBS command reference](https://pbs.proxmox.com/docs/command-syntax.html)
2. Back up two 64 MiB files with PBS client-side encryption, replace one file, and take a second snapshot. Create a 32 MiB local snapshot and run a PBS sync job with the local datastore as source and the S3 datastore as destination. Verify all snapshots, restore the latest direct and synced snapshots, and compare the files byte for byte. Cancel an additional backup with PBS client rate limiting enabled, then check snapshot visibility and retry.
3. Prune the direct group to one snapshot and run garbage collection. Once the grace period has elapsed, check the backend chunk count. A lab-only `gc-atime-cutoff=1` sets the grace period to one minute. After the sweep, restore a retained snapshot to check that GC preserved its referenced chunks.
4. Send signed PUTs for the same key with `If-None-Match: *`. Expect 200, then 412, with unchanged bytes. Interrupt a throttled PUT and kill rclone during a separate throttled PUT. Check that the incomplete final keys are absent, restart the services, then retry. Remove only the S3 datastore configuration and reattach the same bucket and datastore name with a new cache directory using PBS's `reuse-datastore` and `overwrite-in-use` options. Restore and verify again. [PBS S3 datastore recovery](https://pbs.proxmox.com/docs/storage.html#datastores-with-s3-backend)

## Implementation decision

| Option | When it fits | Rough engineering effort after the Drive test |
| --- | --- | --- |
| Package and document rclone | Preferred if Drive passes the durability and operational tests, including GC at representative object counts. | 2–4 engineering days for a local package, configuration templates, health checks, and documentation. |
| Add a layer in front of rclone | Consider if measured object counts or per-object API overhead make the native layout unsuitable. Packing requires a durable index, conditional writes, crash recovery, and a way to reclaim space safely. | Several weeks for a prototype and fault testing. |
| Build a dedicated gateway | Consider if a measured correctness gap remains after evaluating rclone settings and an upstream fix. | Multiple weeks for a prototype, with a larger verification and maintenance effort. |

For Google Drive, first reproduce the lab in a dedicated test folder with one gateway writer. Check objects directly on Drive after acknowledged writes, then repeat backup, incremental sync, GC, and empty-cache restore across an interruption. Record object and folder counts, Drive request and retry rates, and cold listing times. Use those measurements to estimate runs at typical datastore sizes under the actual account limits. rclone 1.76.0 made deep `serve s3` listings lazy after a report that PBS GC listings walked the whole tree, but the reporter still saw GC time out afterwards, so GC at scale remains a risk to measure. The Drive backend also documents rate limiting and duplicate filenames. The 54-object local run establishes functional compatibility at that scale. [rclone PBS listing issue](https://github.com/rclone/rclone/issues/9855) · [rclone Google Drive limitations](https://rclone.org/drive/#limitations) · [Google Drive API quotas](https://developers.google.com/workspace/drive/api/guides/quotas)
