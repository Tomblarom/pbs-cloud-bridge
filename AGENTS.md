# pbs-cloud-bridge

A local S3 endpoint that lets Proxmox Backup Server (PBS) use consumer cloud storage as an S3 datastore. Read [README.md](README.md) and [TODO.md](TODO.md) first.

- **Goal:** runs locally next to PBS (container or LXC) and is easy to share publicly. Google Drive first. OneDrive, pCloud and others are work in progress.
- **Existing tools first:** `rclone serve s3` already exposes Google Drive, OneDrive, pCloud and others, including `crypt`, over S3, but is marked experimental. Measure what is actually missing with PBS before writing code. Write own code only for documented gaps. Prefer fixing rclone bugs upstream, after maintainer approval.
- **Data safety over speed:** no silent data loss. Acknowledge a write only after the cloud has accepted the object. Always test with disposable data in a dedicated test folder.
- **Production systems are off limits:** no access to production PBS instances or their keys. Test against a dedicated test PBS.
- **Credentials** never go into the repository, logs, chat or tests. The maintainer performs OAuth sign-in personally.
- **Publishing, pushes and releases** only with explicit maintainer approval. No private names, IP addresses or account data in the repository or its history.
- Public documentation and commits are in English and factual. Talk to the maintainer in German, informal ("du").
