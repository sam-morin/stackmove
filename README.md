# stackmove

Back up and migrate a **Docker Compose stack with all of its data** to another host (LXC, VM, or server) on your LAN, using one command.

`cd` into a stack's directory and run `stackmove`. It asks all its questions first, checks the target, shows you the plan, and does nothing until you type `go`.

```
cd /opt/stacks/myapp
stackmove
```

---

## Install

> Replace `YOURUSER/YOURREPO` with your GitHub repo. If you committed the script as `stackmove.sh`, change the filename at the end of the URL (keep the install path as `/usr/local/bin/stackmove`).

**Install and run:**

```bash
sudo curl -fsSL https://raw.githubusercontent.com/YOURUSER/YOURREPO/main/stackmove -o /usr/local/bin/stackmove && sudo chmod +x /usr/local/bin/stackmove && stackmove
```

**Run once without installing:**

```bash
f=$(mktemp) && curl -fsSL https://raw.githubusercontent.com/YOURUSER/YOURREPO/main/stackmove -o "$f" && bash "$f"
```

**Update later:** run the install one-liner again.

> **Why not `curl … | bash`?** The script copies itself to the target server and into every backup bundle, so it has to exist as a file. If you pipe it into bash, it stops and tells you how to install it instead.

You only need to install it on the machine you run it **from**. During a migration it copies itself to the target automatically.

---

## What it does

### Migrate (default)

1. **Inspects the stack:** services, named volumes with their sizes, bind mounts outside the stack directory, published ports, and which images can't be pulled from a registry.
2. **Asks the questions:** target host, SSH port, destination folder, and what to do with the source afterwards.
3. **Checks the target over SSH before anything changes:**
   - Docker and Compose v2 are installed
   - Enough free disk space for the staging copy and the restored data
   - **None of the stack's ports are already in use.** It names the process or container holding each port.
   - Whether the destination folder, volumes, or outside bind paths already exist there
   - Whether the CPU architecture matches
4. **Shows the plan** and waits for you to type `go`.
5. **Runs the migration:**
   - Stops the stack so database files are consistent
   - Archives the stack directory, every named volume, and the outside bind mounts
   - Saves the images that can't be pulled (for example, ones you built yourself)
   - Copies the bundle to the target (rsync if both sides have it, otherwise tar over SSH)
   - Restores everything on the target, starts the stack, and waits until every service is running or healthy
6. **Finishes up:**
   - **On success:** the source stack is brought `down` by default. Containers are removed; files and volumes stay on the source as a fallback.
   - **On failure:** the stack is stopped on the target and **restarted on the source**, so nothing stays down.
   - A local copy of the bundle is kept in `/var/backups/stackmove/` as a backup.

### Backup only

Creates a self-contained, restorable bundle on the current host. The bundle includes a copy of the script, so you can restore it anywhere.

### Restore

```bash
stackmove restore /path/to/bundle
```

Restores a bundle on the current host: stack directory, volumes, bind mounts, images, and external networks. Then it starts the stack and waits for it to be healthy.

### Port check

```bash
stackmove portcheck              # ports of the stack in the current directory
stackmove portcheck /path/to/bundle
```

---

## What gets moved

| Item | Moved? | Notes |
|---|---|---|
| Stack directory | Yes | Compose files, `.env`, configs, and anything bind-mounted with a relative path like `./data` |
| Named volumes | Yes | Copied straight from the volume, with ownership and permissions preserved |
| Bind mounts outside the stack dir | Yes | Restored to the **same absolute path** on the target, e.g. `/srv/media` |
| `secrets:`, `configs:`, `env_file:` outside the stack dir | Yes | Treated like bind mounts |
| Volumes bound to a host folder (`driver_opts: o: bind`) | Yes | The host folder is copied as a bind mount |
| Locally built or unpullable images | Yes | Always shipped in `auto` mode |
| Images from a registry | Optional | Pulled on the target by default; use `--images all` to ship them too |
| External networks | Recreated | Bridge networks are created automatically; macvlan and other drivers must be created by hand |
| Anonymous volumes | **No** | Tied to containers. You get a warning; give them a name in compose if they hold data |
| NFS/CIFS or non-local volume drivers | **No** | The data lives on that storage; the target mounts the same share |
| System paths (`/etc/localtime`, `docker.sock`, `/dev`, `/proc`, …) | **No** | Skipped on purpose |

---

## Requirements

**Source host (where you run it)**
- Debian, Ubuntu, or another Debian-based system; an LXC container works too
- Root, or sudo (it re-runs itself with sudo if needed)
- Docker with **Compose v2** (`docker compose`, not `docker-compose`)
- `jq` (it offers to install it if missing)
- `ssh`

**Target host**
- Docker with Compose v2
- SSH access as **root**, or as a user with **passwordless sudo**
- SSH keys are recommended, but a password works; you're asked once per run

**Optional, both sides**
- `zstd`: much faster compression. Used when both sides have it; otherwise gzip/pigz.
- `rsync`: resumable transfer with a progress bar
- `pv`: progress bars while archiving

```bash
apt-get install -y zstd rsync pv
```

Rootless Docker isn't supported, because the script reads volume data directly from Docker's storage.

---

## Usage

```
stackmove [options]                     interactive migrate or backup (run inside the stack dir)
stackmove restore <bundle-dir> [opts]   restore a bundle on this host
stackmove portcheck [bundle-dir]        check published ports on this host
stackmove --help | --version
```

### Main options

| Option | Default | Description |
|---|---|---|
| `--to user@host` | — | Target host. Skips the "migrate or backup" question. User defaults to `root`. |
| `--port N` | `22` | SSH port |
| `--dest DIR` | same path as source | Stack directory on the target |
| `--backup-only` | — | Only create a backup bundle |
| `--bundle-dir DIR` | `/var/backups/stackmove` | Where local bundles are written (must be outside the stack directory) |
| `--images auto\|all\|none` | `auto` | `auto`: ship only images that can't be pulled. `all`: ship every image. `none`: pull or build everything on the target |
| `--wait N` | `120` | Seconds to wait for services to become running/healthy on the target |
| `--yes` | — | Accept every default without prompting. For migrations it needs `--to`. |

### Restore options

| Option | Description |
|---|---|
| `--dest DIR` | Where to restore the stack directory (defaults to the original path) |
| `--no-start` | Restore everything but don't start the stack |
| `--wait N` | Health-check timeout in seconds (default `120`) |
| `--dest-conflict abort\|backup` | If the destination exists: stop, or move it aside to `DIR.stackmove-bak-<time>` |
| `--vol-conflict abort\|overwrite` | If a volume already exists: stop, or replace its contents |
| `--bind-conflict abort\|backup\|merge` | If a bind path exists: stop, move it aside, or copy files over it |
| `--cleanup` | Delete the bundle after a successful restore |
| `--yes` | No prompts |

---

## Examples

**Interactive migration:**
```bash
cd /opt/stacks/nextcloud
stackmove
```

**Migration without prompts:**
```bash
cd /opt/stacks/nextcloud
stackmove --to root@192.168.1.50 --yes
```

**Migrate to a different folder and SSH port:**
```bash
stackmove --to admin@10.0.0.20 --port 2222 --dest /srv/stacks/nextcloud
```

**Nightly backup with cron:**
```cron
30 3 * * * cd /opt/stacks/nextcloud && /usr/local/bin/stackmove --backup-only --yes >/var/log/stackmove-nextcloud.log 2>&1
```
This stops the stack during the backup and starts it again afterwards. Old bundles are not deleted automatically, so prune `/var/backups/stackmove/` yourself.

**Restore a backup on another machine:**
```bash
rsync -a /var/backups/stackmove/nextcloud-20261210-033000 root@192.168.1.50:/root/
ssh root@192.168.1.50
bash nextcloud-20261210-033000/stackmove.sh restore nextcloud-20261210-033000
```

**Check whether a stack's ports are free on this host:**
```bash
cd /opt/stacks/nextcloud && stackmove portcheck
```

---

## Bundle layout

```
/var/backups/stackmove/<project>-<YYYYmmdd-HHMMSS>/
├── meta.env           project name, source host/path, arch, compression, flags
├── stack.tar.zst      the stack directory
├── volumes/
│   └── <volume>.tar.zst
├── volumes.tsv        volume key, name, external?, copied?, archive file
├── binds.tar.zst      outside bind mounts, stored relative to /
├── binds.txt          list of outside bind paths
├── images.tar.zst     docker save output (only if images were shipped)
├── ports.tsv          published ports, used for port checks
├── extnets.tsv        external networks and their drivers
├── stackmove.sh       a copy of the script, so the bundle restores on its own
└── stackmove.log      log of the run
```

Archives are plain `tar` compressed with zstd (`.zst`) or gzip (`.gz`), so you can open them by hand if you ever need to:

```bash
zstd -dc volumes/myapp_db.tar.zst | tar -tvf -
```

---

## Good to know

- **Keep the same folder name.** Compose names the project after the stack folder, and volumes and containers get that prefix (`myapp_db`). If the target folder has a different name, the volumes get the new prefix. The script handles this correctly, but keeping the same path (the default) keeps things tidy. A `name:` in your compose file or `COMPOSE_PROJECT_NAME` in `.env` pins the name regardless of the folder.
- **Prefer `down` over `stopped` for the source.** Stopped containers with `restart: always` come back after a reboot or Docker restart, which gives you two copies fighting over the same ports and data. `down` removes the containers but leaves your files and volumes in place.
- **Don't skip stopping the stack.** Copying a running database can produce a corrupt backup. The script warns you if you choose a hot copy.
- **`network_mode: host` services** don't declare ports, so their ports can't be checked in advance.
- **Different CPU architecture** (e.g. amd64 to arm64): shipped images wouldn't run, so the script switches to pulling images on the target instead.
- **Disk space estimates are conservative.** They use uncompressed sizes; the real bundle is usually smaller.
- **Nothing is deleted on the source.** Conflicting paths on the target are moved aside to `*.stackmove-bak-<time>`, not removed, unless you choose `overwrite` or `merge`.
- **Staging on the target** goes to `/var/tmp/stackmove/` by default (on disk, not tmpfs) and is deleted after a successful restore.
- **If the target has no `zstd`,** gzip is used. Install `pigz` to make gzip multi-threaded.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| `no compose file here` | `cd` into the folder that contains `compose.yml` / `docker-compose.yml` |
| `docker compose v2 not found` | `apt-get install docker-compose-plugin` (Docker's repo) or `docker-compose-v2` (Debian/Ubuntu repo) |
| `target user isn't root and has no passwordless sudo` | Use `root@host`, or add `youruser ALL=(ALL) NOPASSWD: ALL` via `visudo` on the target |
| `PORT CONFLICTS on …` | Stop whatever holds the port on the target, or change the published port in compose, then run again |
| `volume(s) already exist on target` | Leftover from an earlier attempt? Remove it with `docker volume rm <name>` on the target, or answer yes to overwrite |
| `not healthy after 120s` | Check `docker compose logs` on the target. Slow-starting apps may need `--wait 300` |
| `mountpoint … not accessible` | Rootless Docker isn't supported; run Docker as root |
| SSH hangs or times out | Check that `ssh -p PORT user@host` works on its own first |

---

## License

MIT
