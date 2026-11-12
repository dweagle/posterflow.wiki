# Install

PosterFlow ships as the multi-arch Docker image `dweagle/posterflow`. The image bundles `rclone`, a Python FastAPI backend and a compiled React frontend into a single process listening on container port 8000. Docker is the recommended and most-tested route, and an Unraid template is available in Community Applications.

Prefer no Docker? PosterFlow also runs natively. See [native-install.md](https://github.com/dweagle/posterflow/blob/develop/docs/native-install.md) in the repository.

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

      # Optional. Plex's "Plex Media Server" folder (or just its Metadata folder).
      # Needed by Tools > Clean up Plex uploads, and used by Overlays to tidy up
      # after each badge. Enter the container path (/plex) on the Tools page.
      - "/path/to/Plex Media Server:/plex"

    environment:
      - PUID=1000        # Host UID that owns the mount points above.
      - PGID=1000        # Host GID. Both default to 1000 if unset.
      - EXTRA_GROUPS=    # Optional. Extra group ids, comma-separated (e.g. 999). Give the Plex user's group so PosterFlow can delete files in Plex's Metadata folder.
      - UMASK=022        # Optional. Mode mask for files the app creates. 002 makes them group-writable.
      - TZ=America/New_York   # Host timezone for logs and schedule times. Settings > Scheduling can override it for schedules.
      - DEBUG=false      # Optional. true forces file logging to DEBUG on startup.
      - LOG_LEVEL=INFO   # Optional. File log level when DEBUG=false.
      - ALLOWED_FRAME_ORIGINS=  # Optional. Comma-separated origins allowed to embed the app in an iframe (e.g. http://organizr.local:8080).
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
| `/plex` (or anywhere) | No | You. | Plex's `Plex Media Server` folder, or just its `Metadata` folder. Needed by Tools → Clean up Plex uploads, and used by Overlays to tidy up after each badge. PosterFlow has to be able to delete files in it: see `EXTRA_GROUPS` below. |

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `PUID` | `1000` | User ID for file ownership |
| `PGID` | `1000` | Group ID for file ownership |
| `EXTRA_GROUPS` | *(none)* | Extra group ids, comma-separated. Give the Plex user's group so Clean up Plex uploads can delete superseded uploads in Plex's Metadata folder |
| `UMASK` | `022` | Permission mask for files and folders the container creates (posters, PSD exports, synced drive files). `022` gives `644`/`755`. Set `002` when other users in the `PGID` group need to save into those files over SMB, e.g. Photoshop on macOS writing in place. Applies to new files only; existing files keep their mode. |
| `TZ` | `UTC` | Timezone for log timestamps and schedule times. Settings → Scheduling can set a different timezone for schedules. |
| `DEBUG` | `false` | Enable debug logging on startup (can be toggled in-app) |
| `LOG_LEVEL` | `INFO` | File log verbosity when debug mode is off |
| `ALLOWED_FRAME_ORIGINS` | *(empty)* | Comma-separated origins allowed to embed the app in an iframe (e.g. an Organizr/Homarr dashboard). Format `http(s)://host[:port]` — no paths or wildcards; invalid entries are ignored with a startup warning. Empty keeps embedding blocked for all other sites. |

> Debug mode state is persisted in the database and restored on restart. You can toggle it from Settings without restarting the container.

### `EXTRA_GROUPS` and Plex's Metadata folder

Plex keeps every image ever uploaded to an item and has no API to remove the old ones. PosterFlow can delete them itself (Tools → Clean up Plex uploads, and Overlays after each badge), but those files belong to the Plex user, so the PosterFlow user needs write access to them:

1. Mount Plex's `Plex Media Server` folder (or its `Metadata` folder) into the container and enter the container path on the Tools page.
2. Set `EXTRA_GROUPS` to the Plex user's group id and recreate the container. On a Linux package install `id -g plex` prints it; for Plex in Docker it is the group that container runs Plex as (its `PGID` or `PLEX_GID`). Several ids are separated by commas.
3. Plex creates its folders without group write, so the existing ones may need it once: `chmod -R g+w "/path/to/Plex Media Server/Metadata"`. Setting Plex's umask to `002` keeps new folders writable.
4. Press Check on the Tools page to confirm, and run a dry run first.

Without this, everything else works; only the clean-up of old Plex uploads is unavailable.

## First boot

What happens, in order, from `docker run` to a usable app:

1. The container's entrypoint (`entrypoint.sh`) runs as root. It `groupmod`s and `usermod`s the in-container `posterflow` user/group to match `PUID`/`PGID`. It then `chown`s `/config` to that user. It logs a single `[STARTUP] • Entrypoint ready (uid=… gid=… groups=… umask=…)` line and `exec`s `gosu posterflow python main.py`.

2. `backend/main.py` initializes Loguru (`setup_logging()` — log file is created at `/config/logs/posterflow.log`, rotated at 10 MB, 1 backup kept).

3.  Some other gobbledy gook happens and...

4. The app is ready. Navigate to **`http://localhost:8357`**

![First-boot welcome screen with its three choices](images/setup-wizard.png)
*The first screen you see on a fresh `/config`. Choose **Start Fresh** to begin the wizard, **Restore Backup** to upload a previously-taken backup `.zip`, or **Skip Setup** to land on the dashboard and configure the app entirely from Settings.*