# Overview

A big thank you to ***Hedsick*** for the assist on creating the wiki docs!

PosterFlow is a self-hosted poster management application for Plex, Jellyfin, Tofa and Kometa homelabs. It pulls poster artwork from community-maintained Google Drive folders, matches each poster to the corresponding movie, show, season or collection in your Radarr, Sonarr, Plex, Jellyfin or Tofa libraries, normalizes the filenames into Kometa-compatible structure, optionally re-borders the artwork, and writes the result into your assets directory. It can also upload the matched posters and artwork directly to Plex, Jellyfin and Tofa, with or without Kometa.

The project is heavily inspired by [DAPS](https://github.com/Drazzilb08/daps) and reimplements a large portion of its workflow inside a single Docker container with a web UI, a job queue, a scheduler, a live status panel, and Discord and Apprise notifications.

![Dashboard](images/dashboard.png)
*The Dashboard is the landing page. The sidebar on the left opens every other page.*

## Getting started

1. [Install](Install) the container and open `http://localhost:8357`.
2. Run the setup wizard, or skip it and fill in [Settings](Settings) yourself: media servers, Radarr and Sonarr, and Google Drive access.
3. Subscribe to poster drives on [GDrives](GDrives) and sync them.
4. Put the drives in the order you prefer on [Asset Manager](Asset-Manager) → Drive Priority.
5. Run the Workflow on [Asset Manager](Asset-Manager). It syncs, renames, borders, uploads and reports what is still missing, in one go.
6. Put the Workflow on a schedule in [Settings](Settings) → Scheduling.

## Pages

| Page | What it is for |
|---|---|
| [Dashboard](Dashboard) | Coverage at a glance, recent posters, schedules, running jobs and quick actions. |
| [Asset Manager](Asset-Manager) | The core: the Workflow, Asset Renamer, Border Replacer, Unmatched Assets, Drive Priority and where files go. |
| [GDrives](GDrives) | Subscribe to community poster and artwork drives and sync them. |
| [Asset Search](Asset-Search) | Search the synced drives and see what each one offers for a title. |
| [Asset Upload](Asset-Upload) | Send posters and artwork straight to Plex, Jellyfin and Tofa, by webhook or on demand. |
| [Overlays](Overlays) | Badges drawn onto posters: airing status, rating, content rating, streaming service, resolution, audio, languages and edition. |
| [Tools](Tools) | Maintenance jobs: clean up Plex uploads, reset images, the Arr Renamer and the Arr Upgrader. |
| [Requests](Community-Requests) | The shared board where the community asks poster makers for missing posters. |
| [IDarr](IDarr) | For poster makers: tag your files with the right ids, rename them and sync them to your own drive. |
| [Maker Tools](Maker-Tools) | For poster makers: TMDB search and PSD export, artwork finder, reminders and the premiere monitor. |
| [Logs](Logs) | The system log and a log per job, with live tailing. |
| [Settings](Settings) | API keys, notifications, schedules, media servers, Google Drive access, backups, security and scripts. |

## Good to know

- **Save and Cancel.** Most pages keep your edits as a draft until you press Save. The Save button lights up when something is unsaved, and Cancel puts the saved values back.
- **Dry runs.** Anything that changes files or servers has a Dry Run that only reports what it would do.
- **Jobs run in the background.** Progress shows at the bottom of the sidebar and on the Dashboard. Every job writes its own log on the [Logs](Logs) page.
- **The sidebar is yours.** Customize at the bottom of the sidebar reorders or hides entries.
