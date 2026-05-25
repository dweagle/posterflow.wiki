# Install

PosterFlow ships as the multi-arch Docker image `dweagle/posterflow`. As of making this wiki, there is no Helm chart, no host install, no bare-metal install path. The image bundles `rclone` 1.73.4, a Python 3.12 FastAPI backend, and a Vite-compiled React frontend into a single process listening on container port 8000.

## Prerequisites

| Requirement | Notes |
|---|---|
| A persistent host directory for `/config` | The SQLite database, rclone config, drive cache, logs and the default poster store all live under this single mount. Back it up the same way you back up the rest of your homelab state. |
| A `PUID`/`PGID` matching the host user that owns the mounted directories | The entrypoint remaps the in-container `posterflow` user's UID/GID at boot and then `chown`s `/config` (`entrypoint.sh`). Mismatched IDs cause permission failures inside `/config/logs/` and `/config/posters/`. |

## Image tags
Currently only a develop tag exists
| Tag | Source branch | Updated |
|---|---|---|
| `develop` | `develop` | When a maintainer runs the workflow against `develop`. |

## docker-compose.yml

The canonical compose file. Every key is explained inline.

```yaml
services:
  posterflow:
    image: dweagle/posterflow:develop
    container_name: posterflow
    ports:
      - "8357:8000"
    volumes:
      # The only required mount. Holds posterflow.db, rclone.conf, drives_cache.json,
      # the default poster cache (/config/posters/gdrive/), /config/logs/,
      # /config/scripts/ and /config/idarr/. Back this directory up.
      - ./config:/config

      # Optional. Mount your Kometa assets directory here (or anywhere) and point
      # the renamer's "Destination" setting at it. Without this mount, PosterFlow
      # writes its organized output under /config/posters/assets/ and you have
      # to copy it out yourself.
      - /path/to/kometa/assets:/assets

      # Optional, poster-makers only. Mount the directory where you stage posters
      # you intend to upload to your personal Google Drive via IDarr.
      - /path/to/idarr/staging:/idarr
      
    environment:
      - PUID=1000        # Host UID that owns the mount points above.
      - PGID=1000        # Host GID. Both default to 1000 if unset.
      - TZ=America/New_York   # Host timezone. Drives scheduler local-time interpretation.
      - DEBUG=false      # Optional. true forces file logging to DEBUG on startup.
      - LOG_LEVEL=INFO   # Optional. File log level when DEBUG=false.
      - CORS_ORIGINS=    # Optional. Comma-separated origins (see configuration.md).
    restart: unless-stopped
```

### Equivalent `docker run`

```bash
docker run -d \
  --name posterflow \
  -p 8357:8000 \
  -v /srv/posterflow/config:/config \
  -v /srv/kometa/assets:/assets \
  -e PUID=1000 -e PGID=1000 \
  -e TZ=America/New_York \
  --restart unless-stopped \
  dweagle/posterflow:develop
```

## Volumes

| Container path | Required? | Created by | Purpose |
|---|---|---|---|
| `/config` | Yes | The entrypoint `chown`s this and the app `mkdir`s `/config/logs`, `/config/idarr` and `/config/scripts` on every boot (see `backend/core/config.py`). | SQLite DB at `/config/posterflow.db`, WAL/SHM sidecars next to it, `rclone.conf`, `drives_cache.json`, the default GDrive cache at `/config/posters/gdrive/`, logs at `/config/logs/posterflow.log` (plus per-job log dirs), after-job scripts at `/config/scripts/`, IDarr working dir at `/config/idarr/`. |
| `/assets` (or anywhere) | No | You. | Destination for organized, renamed, bordered posters. Point Kometa's `asset_directory` at the same host path. |
| `/idarr` (or anywhere) | No | You. | Poster-maker staging area for IDarr. Used only if you operate the IDarr workflow. |

## First boot

What happens, in order, from `docker run` to a usable app:

1. The container's entrypoint (`entrypoint.sh`) runs as root. It `groupmod`s and `usermod`s the in-container `posterflow` user/group to match `PUID`/`PGID`. It then `chown`s `/config` to that user. It logs a single `[STARTUP] • Entrypoint ready (uid=… gid=…)` line and `exec`s `gosu posterflow python main.py`.

2. `backend/main.py` initializes Loguru (`setup_logging()` — log file is created at `/config/logs/posterflow.log`, rotated at 10 MB, 1 backup kept).

3.  Some other gobbledy gook happens and...

4. The app is ready. Navigate to **`http://localhost:8357`**

![First-boot welcome screen — the wizard's three-card entry point](https://github.com/user-attachments/assets/0c58bc0f-9a96-475a-a8d4-52ad64f3e720)
*The first screen you see on a fresh `/config`. Choose **Start Fresh** to begin the wizard, **Restore Backup** to upload a previously-taken backup `.zip`, or **Skip Setup** to land on the dashboard and configure the app entirely from Settings.*