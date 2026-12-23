# Deletion protection on Google Drive

Research result, December 23, 2026. Documentation and source review only; no Drive access was used and nothing was written to Drive.

**Requirement:** the normal backup access used by the gateway must not be able to permanently delete backup data, while PBS prune and garbage collection (GC) keep working.

## Summary

- **The `drive.file` scope does not prevent permanent deletion.** `files.delete` lists `drive.file` as an accepted scope, so a gateway token can permanently delete the files it owns. `files.emptyTrash` lists only the full `drive` scope. No scope that allows trashing but forbids deleting was found.
- **On a single consumer account the gateway can only be kept from deleting by its own configuration.** rclone trashes by default (`--drive-use-trash=true`), so a correctly configured gateway never calls `files.delete`. That protects against bugs, misconfiguration and PBS mistakes, but not against a stolen token.
- **Enforcement by permission needs a role the gateway does not own.** Only owners (My Drive) and Managers (shared drives) can permanently delete. On consumer My Drive an Editor cannot even trash a file, so PBS GC would fail against rclone as it is. The documented, rclone-native way to get trash-but-not-delete is a **Google Workspace shared drive with the gateway as Content manager**. Shared drives are not available to personal accounts.
- **A separate owning consumer account does not work as the usual "owner plus editor" setup.** Files the gateway uploads belong to the uploader, so the gateway would own and be able to delete everything it wrote. Ownership would have to be transferred after each upload, which needs consent from a second credential holder.
- **Recommendation:** use Drive's trash as the deletion safety net (tier 1), state clearly that this is a configuration guarantee, and offer the Workspace shared drive setup (tier 2) when a permission guarantee is needed. Do not build a quarantine gateway unless a measured gap remains. Details and acceptance criteria are at the end.

Items marked **unverified** could not be confirmed from a primary source or a test.

## 1. What a `drive.file` app can do

| Question | Finding | Source |
| --- | --- | --- |
| Trash | `files.update` with `trashed=true`. `drive.file` is listed as an accepted scope. | [files.update](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/update), [delete guide](https://developers.google.com/workspace/drive/api/guides/delete) |
| Permanent delete | `files.delete` "Permanently deletes a file owned by the user without moving it to the trash." Accepted scopes: `drive`, `drive.appdata`, `drive.file`. | [files.delete](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/delete) |
| Empty trash | `files.emptyTrash` "Permanently deletes all of the user's trashed files." Accepted scope: `drive` only. A `drive.file` token should therefore not be able to empty the trash. This is documented, not tested. | [files.emptyTrash](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/emptyTrash) |
| What `drive.file` can see | Files the app created or the user opened or shared with it. rclone documents that access "is tied to the client_id used to create the files, not to your account". | [Drive API scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth), [rclone drive.file](https://rclone.org/drive/#drive-file) |
| Trash retention | "Files in the trash are automatically deleted after 30 days." Consumer Help says the same. | [delete guide](https://developers.google.com/workspace/drive/api/guides/delete), [Help: delete and restore](https://support.google.com/drive/answer/2375102) |
| Shorten retention | Not found. An owner can empty the trash manually; no app-side or account-side setting for a shorter period was found. | none |
| Trash and quota | "Until you permanently clear items in these folders, they count against your storage limit." | [Help: manage storage](https://support.google.com/drive/answer/6374270) |

Conclusion: trashing is reversible for 30 days. Permanent deletion is possible for an owner with `drive.file`. Nothing in the scopes separates the two.

## 2. Ownership and roles

### Consumer My Drive

From the [roles reference](https://developers.google.com/workspace/drive/api/guides/ref-roles) (operations table; My Drive roles `owner`, `writer` = Editor, `commenter`, `reader` = Viewer):

| Operation | owner | Editor | Commenter / Viewer |
| --- | --- | --- | --- |
| Move items into the trash | Yes | **No** | No |
| Delete a file or folder | Yes | **No** | No |
| Empty the trash | Yes | No | No |
| Remove items from the My Drive folder | Yes | Yes | No |
| Add items to the folder / modify content | Yes | Yes | No |
| Recover items from the trash | Yes | No | No |

The [delete guide](https://developers.google.com/workspace/drive/api/guides/delete) adds: "Only the file owner can trash a file ... If you attempt to trash a file you don't own, you receive an `insufficientFilePermissions` error." Consumer Help says the same for the UI: "You cannot delete files you do not own", and a file removed from a shared folder "moves to the owner's My Drive" ([Help: share files](https://support.google.com/drive/answer/7166529), [Help: delete](https://support.google.com/drive/answer/2375102)).

Consequences:

- An Editor can add and overwrite objects and can move objects out of a folder, but cannot trash or delete them.
- "You own the files you create or upload on Google Drive" ([Help: transfer ownership](https://support.google.com/drive/answer/2494892)). Google's pages do not spell out the shared-folder case. Third-party sources, such as an [institutional knowledge-base article](https://teamdynamix.umich.edu/TDClient/30/Portal/KB/Article/11463/Google-Folder-Ownership-and-Permissions-in-Drive), say the uploader owns files in someone else's folder. Treat this as **unverified until tested** with two accounts.
- The documentation is internally inconsistent in one place: the guide says only the owner can trash, while the table also grants trashing to `organizer` and `fileOrganizer`. Those two roles exist only in shared drives, where items have no individual owner.

### Shared drives

Role mapping from the same reference: `organizer` = Manager, `fileOrganizer` = Content manager, `writer` = Contributor, `commenter`, `reader`.

| Operation | Manager | Content manager | Contributor |
| --- | --- | --- | --- |
| Add files | Yes | Yes | Yes |
| Move items into the trash | Yes | Yes | No |
| Delete permanently | Yes | **No** | No |
| Recover from trash | Yes | Yes | No (the reference says No; a Workspace Help page says "at least Contributor"; **unresolved**) |

The delete guide requires the `organizer` role on the parent for permanent deletion in a shared drive. Workspace Help says "Members with **Manager** access can permanently delete files before 30 days" ([Help: shared drive roles](https://support.google.com/a/users/answer/7212025)).

**Availability:** "Personal Google Accounts (`@gmail.com`) cannot create shared drives" ([manage shared drives](https://developers.google.com/workspace/drive/api/guides/manage-shareddrives)). A Workspace edition that includes shared drives is required. Whether `drive.file` works with shared drives, and whether the gateway account can be a member without a licensed seat, is **unverified**.

### Ownership transfer between consumer accounts

Per the [transfer guide](https://developers.google.com/workspace/drive/api/guides/transfer-file): the current owner sets the prospective owner to `writer` with `pendingOwner=true`; the prospective owner then accepts with `role=owner` and `transferOwnership=true`. "Drive doesn't transfer ownership ... until the prospective owner explicitly consents." The previous owner becomes `writer`. Ownership transfers to service accounts fail. Transferring a folder does not transfer the files inside it ([Help](https://support.google.com/drive/answer/2494892)). Whether a file created by a `drive.file` client stays visible to that client after transfer is **unverified**.

## 3. Options

| Option | Gateway can permanently delete? | PBS prune and GC | Cost and risks |
| --- | --- | --- | --- |
| **A. Single account, rclone default trash** (`drive.file`, `use_trash=true`) | Yes, by API (`files.delete`), but rclone does not issue it unless `use_trash=false` is set. | Works as in the local lab. Deletes become trash. | No extra components. Protection is by configuration only. Trash counts against quota for 30 days. |
| **B. Gateway turns S3 DELETE into a move to a quarantine folder** | Yes, same owner. | Needs custom code; rclone has no such mode. `--backup-dir` and `--suffix` apply to sync, copy and move only. `union`, `combine` and `alias` document no delete redirection. | Adds code and a purge job. Gives a configurable retention instead of Drive's fixed 30 days, but same protection level as A. Quarantine still counts against quota. Not recommended unless A proves insufficient. |
| **C. Separate owning consumer account, gateway account as Editor** | Not once the owner is the other account. | **Breaks with rclone as is:** Editors cannot trash, so rclone's delete returns 403 and PBS GC fails. A custom delete as "remove from folder" would be needed. | Uploaded files are owned by the uploader, so ownership must be moved after each upload by an automated process holding the owner's credential, which weakens the separation. `drive.file` visibility of the shared folder and transferred files is unverified. High complexity. |
| **D. Workspace shared drive, gateway as Content manager** | No. Trash only. | Works with unmodified rclone: delete is `files.update trashed=true`. `rclone cleanup` on a shared drive hard-deletes item by item and would be refused. | Requires a Workspace edition with shared drives. Needs an organizer or Manager to purge or restore. Behaviour with `drive.file` and `root_folder_id` unverified. |
| **E. Gateway as Contributor (shared drive)** | No. | GC fails: Contributors cannot trash. | Only useful for append-only use; incompatible with prune and GC. |

## 4. Interaction with PBS and rclone

Source: PBS `proxmox-backup` git HEAD (package version 4.2.16-3) and `proxmox` crate `proxmox-s3-client`, read on December 23, 2026. Line numbers refer to that snapshot and will drift.

### PBS

- **Prune deletes snapshot objects immediately.** `remove_backup_dir` calls `BackupDir::destroy`, which calls `delete_objects_by_prefix` on the snapshot prefix (`pbs-datastore/src/backup_info.rs`, `destroy`, about line 910; `datastore.rs` about line 1687). Manifest and index objects are gone from the backend at prune time. Chunks stay until GC.
- **GC mark phase** issues one `head_bucket` and then only local access-time updates on the cache directory (`datastore.rs` about lines 2162 and 2437, `cond_touch_chunk`). It does not use CopyObject or per-chunk HEAD, and it does not update S3 `LastModified`.
- **GC sweep phase** lists `.chunks/` with `ListObjectsV2` and decides by the local cache atime (`datastore.rs` about lines 2500 to 2570). It then sends `DeleteObjects` in batches of 100 keys or every five minutes (`S3_DELETE_BATCH_LIMIT`, `S3_DELETE_DEFER_LIMIT_SECONDS`, lines 88 to 90). The cutoff is `gc-atime-cutoff` (default 24 h 5 min) from the datastore tuning options. A chunk with no local file and no expected-marker is deleted from S3 immediately, without the grace period; referenced chunks are protected by phase 1 markers. After an empty-cache reattach, trash is therefore the only safety net for chunks that GC removes on that path.
- **A failed delete aborts GC.** `S3DeleteList::delete_and_drop_locks` bails with "failed to delete some objects" if any key reports an error (`datastore.rs` about line 3560). Local state is changed before the S3 call, so the next GC run retries the same keys. This is fail-closed: a gateway that cannot delete stops GC rather than losing data.
- **Atime safety check** (`chunk_store.rs` about line 618) runs at the start of every GC. It works on the local cache file only, apart from one `If-None-Match` PUT of a 4 MiB zero chunk if it is missing locally. It does not delete anything. If GC later removes that chunk, it is trashed like any other and the next check uploads it again.
- **Re-upload after delete.** New chunks are uploaded with `If-None-Match: *`; a 412 is treated as "already present" (`proxmox-s3-client/src/client.rs` about line 965). If the delete only trashes the object, rclone does not list it, so the next PUT succeeds and a new object is created. Restoring the old object from the trash afterwards would create a duplicate name. See the restore note below. The behaviour of duplicates in rclone's `serve s3` is **unverified** and should be measured.
- **Other deletes:** verify renames a corrupt chunk with CopyObject to `<digest>.N.bad` and then deletes the original (`datastore.rs` about line 3507). Moving a group, namespace removal and datastore destroy also use delete calls. All go through the same S3 DELETE path, so any gateway-side protection must cover `DeleteObject` and `DeleteObjects`.
- **Restore.** PBS reads chunks and indexes through the gateway. A trashed object is invisible to rclone's default listing, so a restore of a snapshot with missing chunks fails until the objects are recovered from the Drive trash.

### rclone

- **Delete path.** `baseObject.Remove` calls `Fs.delete(id, UseTrash)`. With `use_trash=true` (default) it sends `Files.Update` with `Trashed: true`; otherwise `Files.Delete` (`backend/drive/drive.go` lines 2748 to 2766 and 4648 to 4652). The option is documented at [rclone Drive: deleting files](https://rclone.org/drive/#deleting-files).
- **`serve s3`.** `DeleteObject` and `DeleteMulti` call `VFS.Remove` and then `rmdirRecursive` (`cmd/serve/s3/backend.go` lines 776 to 810, `utils.go` line 239). Empty parent directories are removed, so Drive folders are trashed as well unless `--directory-markers` is set ([limitations](https://rclone.org/commands/rclone_serve_s3/#limitations)). `DeleteMulti` reports a failed key as `InternalError` and still returns HTTP success for the request, which PBS turns into the GC failure above. The files of the `serve s3` package contain no call to `CleanUp` or `EmptyTrash`.
- **`rclone cleanup`** empties the whole account trash with `Files.EmptyTrash` (`drive.go` lines 3011 to 3026) and takes no path. It is a manual command and must not be scheduled with the gateway credential.
- **403 on delete.** rclone's `shouldRetry` has no case for `insufficientFilePermissions` or `cannotDelete`, so such errors are not retried and surface immediately.
- **Recovery.** rclone has `rclone backend untrash` and `rescue` for Drive (`drive.go` around lines 3872 and 4010) and the `trashed_only` option to list the trashed tree. Using them on a `drive.file` token is **unverified**.

## 5. Quotas and `drive.file` visibility: client ID or project?

- **Quotas are per Cloud project.** The [Drive usage limits](https://developers.google.com/workspace/drive/api/guides/limits) define "per minute per project" and "per minute per user per project". A second OAuth client ID in the same project shares both. A separate project is the only documented way to separate quota. rclone's documentation speaks of a limit "per client_id"; that is not what Google's pages say. Treat the per-client-ID reading as **unverified**.
- **The 750 GB per day upload limit** is described for Google Workspace users per user, not per project. Whether it applies to personal accounts is **unverified**.
- **`drive.file` visibility** is not defined by Google in terms of client ID or project. The Drive pages say "the app" without defining it. rclone says access "is tied to the client_id". Whether a second client ID in the same project sees the files of the first is **unverified**. Using a separate project is safe under either reading; sharing a project only works if the answer is per client ID.
- **Test to settle it:** create one file with client A, then list from client B in the same project and from client C in another project, all with `drive.file`. This needs a second OAuth client and sign-in by the maintainer, so it was not done here.
- **Refresh tokens:** Google says a project whose publishing status is "Testing" gets refresh tokens that expire after 7 days ([OAuth 2.0 documentation](https://developers.google.com/identity/protocols/oauth2)). Whether a personal-use "Personal mode" client avoids this is **unverified**. The M4 setup guide should state the publishing status that is required.

## 6. Recommendation

1. **Tier 1, default for consumer accounts: Drive trash plus a configuration guarantee.** Use `drive.file`, rclone defaults for deletion, no `rclone cleanup` and no `--drive-use-trash=false` anywhere. The gateway checks its effective configuration at start-up and refuses to run if `use_trash` is false or if the scope is not `drive.file`. Document honestly that this protects against bugs, mistakes and PBS-side errors for 30 days, not against a stolen token. A deletion that is noticed after 30 days cannot be undone, and trashed data counts against quota.
2. **Tier 2, when a permission guarantee is required: Workspace shared drive with the gateway as Content manager.** This is native and needs no custom code. Verify in a Workspace lab before documenting it as supported. A Manager account that is not used by the gateway purges the trash.
3. **Do not build options B or C now.** B gives the same protection level as A. C does not work without custom code and a second automated credential. Revisit them only if tier 1 shows a measured gap and tier 2 is unavailable.
4. **Procedure for operators:** a prune is only recoverable within 30 days. Restore by untrashing the snapshot objects and the missing chunks (`rclone backend untrash` or the Drive web interface), reattaching with an empty cache and running Verify. Permanent deletion is a manual owner action outside the gateway.

## 7. Proposed acceptance criteria

For the M2 run (measurement) and the M3 decision:

- [ ] **No permanent deletes.** Over the full M2 prune and GC scenario, including a GC of at least 10 000 chunks, the Cloud project's Drive API metrics show 0 calls to `files.delete` and `files.emptyTrash`, and the number of trashed objects on Drive equals the number of S3 deletes reported by the gateway.
- [ ] **Fail-closed delete.** Where a second consumer account or a Workspace shared drive is available, a gateway with a role that cannot trash returns errors on S3 DELETE, GC aborts with "failed to delete some objects", and a retry after fixing the role completes without data loss.
- [ ] **Recovery drill.** A snapshot pruned and GC'd in the lab, with its manifest, indexes and chunks all trashed, is restored byte for byte from the Drive trash within a recorded time, and a following Verify reports zero errors. Record whether duplicate names occur after re-upload.
- [ ] **Quota effect.** Record Drive usage before and after GC and the trashed bytes; the extrapolation for 150 GB and 500 GB includes steady-state trash of 30 days of daily deleted bytes.
- [ ] **Scope test.** With the gateway token, `files.emptyTrash` is refused (documented but untested).

For M4:

- [ ] A start-up self-check fails when `use_trash` is false or the scope is not `drive.file`, and a test covers it.
- [ ] The setup guide states the tier 1 guarantee and its limit (configuration, not permission), the 30-day window, and the Workspace option.
- [ ] The restore drill is part of "Documented limits and a restore drill".

### Proposed `TODO.md` changes

TODO.md was not edited. Proposed edits:

- M2, add: "Delete behaviour: zero `files.delete` and `files.emptyTrash` calls during prune and GC; trashed object count matches gateway deletes; quota effect of trash recorded; a pruned snapshot is restored from the Drive trash."
- M3, add: "Record the deletion protection tier (Drive trash, or Workspace shared drive) with the reasoning from [Drive deletion protection](docs/drive-deletion-protection.md)."
- M4, add: "Start-up check for `drive.file` and `use_trash`; documented 30-day recovery window and untrash procedure."
- M4, optional: "Use a dedicated Google Cloud project per workload until the per-client-ID quota and visibility questions are tested."

## Not verified

- Whether files an Editor uploads into another consumer's folder belong to the uploader (Google's pages do not say so explicitly).
- `drive.file` behaviour with shared folders from another account, with shared drives, with `root_folder_id`, and with `untrash`.
- Whether `drive.file` tokens are refused by `files.emptyTrash` in practice.
- Per-client-ID versus per-project visibility and quota.
- Whether the 750 GB per day upload limit applies to personal accounts.
- Workspace admin controls over trash retention.
- Contributor's right to restore items in shared drives (two Google pages disagree).
- Duplicate-name handling in rclone `serve s3` after a re-upload and an untrash.
- PBS code in `BackupGroup::destroy` and namespace operations was only partly read.

## Sources

- [Drive API: delete and trash guide](https://developers.google.com/workspace/drive/api/guides/delete), [files.delete](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/delete), [files.emptyTrash](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/emptyTrash), [files.update](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/update), [files.create](https://developers.google.com/workspace/drive/api/reference/rest/v3/files/create)
- [Roles and permissions](https://developers.google.com/workspace/drive/api/guides/ref-roles), [shared drives](https://developers.google.com/workspace/drive/api/guides/manage-shareddrives), [ownership transfer](https://developers.google.com/workspace/drive/api/guides/transfer-file), [scopes](https://developers.google.com/workspace/drive/api/guides/api-specific-auth), [usage limits](https://developers.google.com/workspace/drive/api/guides/limits)
- Drive Help: [delete and restore](https://support.google.com/drive/answer/2375102), [share files](https://support.google.com/drive/answer/7166529), [transfer ownership](https://support.google.com/drive/answer/2494892), [storage](https://support.google.com/drive/answer/6374270), [shared drive roles](https://support.google.com/a/users/answer/7212025)
- [OAuth 2.0 for Google APIs](https://developers.google.com/identity/protocols/oauth2)
- rclone: [Drive backend](https://rclone.org/drive/), [serve s3](https://rclone.org/commands/rclone_serve_s3/), [cleanup](https://rclone.org/commands/rclone_cleanup/), [`drive.go`](https://github.com/rclone/rclone/blob/master/backend/drive/drive.go), [`serve/s3`](https://github.com/rclone/rclone/tree/master/cmd/serve/s3)
- PBS: [maintenance (prune and GC)](https://pbs.proxmox.com/docs/maintenance.html), [S3 datastores](https://pbs.proxmox.com/docs/storage.html#datastores-with-s3-backend), [`pbs-datastore/src`](https://git.proxmox.com/?p=proxmox-backup.git;a=tree;f=pbs-datastore/src), [`proxmox-s3-client`](https://git.proxmox.com/?p=proxmox.git;a=tree;f=proxmox-s3-client/src)
