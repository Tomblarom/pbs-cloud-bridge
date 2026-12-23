# pbs-cloud-bridge

> [!WARNING]
> **Work in progress. Do not use this for real backups yet.** Nothing here has been tested against a cloud provider at scale.

A small local S3 endpoint that lets [Proxmox Backup Server](https://www.proxmox.com/en/products/proxmox-backup-server/overview) (PBS) keep an encrypted off-site copy on consumer cloud storage. It is meant to run next to PBS, in a container or LXC. Google Drive comes first; OneDrive, pCloud and others are planned.

## Approach

PBS 4.x can use S3-compatible object storage as a datastore. [`rclone serve s3`](https://rclone.org/commands/rclone_serve_s3/) already exposes Google Drive and many other providers over S3. This project first measures whether that combination is reliable enough, and only adds its own code where a measured gap remains.

## Status

- Local feasibility test passed: PBS 4.2 backed up, verified, synced, pruned, garbage-collected and restored through `rclone serve s3` on a local backend. See the [local feasibility report](docs/local-feasibility.md).
- Next: the same test against a dedicated Google Drive test folder.

See the [roadmap](TODO.md) for milestones and acceptance criteria.

## License

[MIT](LICENSE)
