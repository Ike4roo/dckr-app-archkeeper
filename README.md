# ArchKeeper

<img width="1422" height="368" alt="image" src="https://github.com/user-attachments/assets/6e0c8189-fe85-4031-87fd-26411544bcdf" />
<img width="1405" height="718" alt="image" src="https://github.com/user-attachments/assets/49854b00-7f3b-4066-b763-a0432598e41c" />
<img width="453" height="297" alt="image" src="https://github.com/user-attachments/assets/655775fe-79e7-4252-af4a-01847464c62f" />


ArchKeeper is a self-hosted web interface for safe, scheduled **rsync** copies.
It runs as two unprivileged Docker Compose services (`web` + single sequential
`worker`), stores jobs and history locally, and includes Telegram notifications,
dry-run checks and a read-only public status viewer.

**Current release: [v0.2.3](https://github.com/Ike4roo/dckr-app-archkeeper/releases/latest).**
The sanitized Docker image is distributed as a GitHub Release asset. This
repository intentionally contains only this README and Releases.

## Release assets

| Asset | Purpose |
|---|---|
| `archkeeper-0.2.3-docker.tar.gz` | Sanitized Docker image `archkeeper:0.2.3` (`docker load`) |
| `archkeeper-0.2.3.tar.gz` | Sanitized source archive: app, tests, Compose files, `.env.example`, `DOCKER.md`, AppArmor profile |
| `archkeeper-0.2.3.tar.gz.sha256` | Checksum for the source archive |
| `SHA256SUMS` | Checksums for both downloadable archives |

The distributed image and source contain no credentials, tokens, internal
notes or host-specific configuration.

## Quick start

```sh
# from the directory where you downloaded the release assets
docker load -i archkeeper-0.2.3-docker.tar.gz
tar xzf archkeeper-0.2.3.tar.gz
cd archkeeper-0.2.3
cp .env.example .env
chmod 600 .env
# Edit .env: set absolute source/destination paths, two different volume IDs
# and an administrator password of at least 16 characters.
# Create/attach the matching .archkeeper-volume-id files as described in DOCKER.md.
docker compose up -d --no-build
```

The web UI is available at `http://127.0.0.1:1020/` by default. The page `/`
is a public read-only viewer; use **Sign in** in the top-right menu for the
dashboard. Sign in as `admin` with `ARCHKEEPER_ADMIN_PASSWORD` from `.env`.
Change the password after first sign-in.

On Proxmox, install the worker AppArmor profile from
`packaging/apparmor/archkeeper-worker` and start Compose with
`-f compose.yaml -f compose.apparmor.yaml` as described in `DOCKER.md` inside
the source archive.

## Main features

- Multiple independent disk-to-disk, folder-to-folder or subfolder-to-disk
  jobs; each has its own source, destination, exclusions, timeout and history.
- Schedules by weekday **or every N days**, with a validated 24-hour `HH:MM`
  time. Example: `every_days: 2` at `13:00` runs every two days.
- Dry-run previews, mount-point and volume-ID checks, rsync copy-plan checks,
  queueing, history, logs, optional Telegram start/report/watchdog messages.
- English (default) and Russian web UI. `/viewer` always shows the anonymous
  read-only statistics page, even when signed in.
- Web UI authentication, CSRF protection and per-user password changes.

## Safety model and modes

**Copy-only is the default.** The container copies only files missing at the
destination (`rsync --ignore-existing`). It never deletes or overwrites. The
source bind mount is always read-only, and source/destination require distinct
mounted filesystems with matching identity markers. The worker runs
unprivileged with a read-only root filesystem, dropped capabilities,
`no-new-privileges` and the optional AppArmor profile.

**Mirror-with-recycle is opt-in.** Set `ARCHKEEPER_BACKUP_MODE=mirror` in
`.env`. Then rsync uses `-a --delete --backup --backup-dir=...`: removed and
replaced destination files are moved to the recycle directory and purged after
`retention_months`. The source is never written. The job's `user_name` and
`group_name` are used for `--chown` and must exist in the worker (or be numeric).

A dry-run never changes the destination. See `DOCKER.md` in the source archive
for full storage, Compose, AppArmor and verification instructions.

## Verification

The source archive includes the standard-library `unittest` suite:

```sh
python -m unittest discover -s tests -v
```

For release 0.2.3, 33 tests pass, including the Docker-worker run.
