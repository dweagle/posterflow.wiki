# Settings

Settings holds everything that is set up once: keys, servers, Google Drive access, notifications, schedules, backups and security. It has nine tabs. **Re-run Setup Wizard** at the top right opens the first-run wizard again.

Secret values (API keys, tokens, webhook URLs) are shown as dots. The eye button reveals one.

## General

![General](images/settings-general.png)

**API Keys**

| Key | What it is for |
|---|---|
| TMDB API Key | Needed by Unmatched Assets, IDarr, Overlays and the Maker Tools. Free at themoviedb.org. |
| TheTVDB API Key | Optional. A second image source in Maker Tools, and season numbers and premiere dates for the monitor. |
| fanart.tv API Key | Optional. A third image source in Maker Tools and the Artwork Finder. |
| Apple TV Artwork | A switch, no key needed. Adds Apple TV as an image source. Apple publishes no artwork API, so this may stop working without notice. |
| Gemini API Key | Optional and experimental. Adds a Remove Text button in the Maker Tools image preview. Google bills each image to your key. |

**Poster Styles.** Hide CL2K or MM2K across the app if you only use one style. Nothing is removed; drives you already subscribe to keep syncing.

**Logging.** Debug Mode writes more detail to the logs. It can be switched without a restart.

## Notifications

![Notifications](images/settings-notifications.png)

Two channels, each on its own inner tab: **Discord** (a webhook) and **Apprise** (many other services).

1. Turn the channel on and enter the webhook URL or Apprise URLs. **Test** sends a sample.
2. Switch on the features you want to hear about.

| Feature | What it sends |
|---|---|
| Workflow Start/End | When a workflow starts and how it ended. |
| Drive Sync Summary | What a sync of poster and artwork drives brought in. |
| Asset Renamer Results | What a rename placed. |
| Unmatched Summary | What is still missing. |
| Asset Upload Item | Each upload, and the summary of a full run. |
| IDarr Summary | What an IDarr run did. |
| Maker Monitor Summary | Upcoming premieres with no poster. |
| Tools | Arr Renamer and Arr Upgrader run summaries. |
| Major Errors | Failures that need attention. |

On Discord, the **Global Ping Target** sets who is mentioned, and each feature can have its own webhook and its own ping target. **What gets sent?** under a feature shows an example.

## Scheduling

![Scheduling](images/settings-scheduling.png)

**Schedule Timezone** sets the timezone schedules run in. Overlays that show a date, like a status badge that says a show airs today, count their days in it too. By default it follows the container's `TZ`.

**Scheduled Tasks** lists your schedules. **Add Schedule** makes one:

| Field | Choices |
|---|---|
| Task | Workflow, Poster Drive Sync, Artwork Drive Sync, Asset Renamer, Unmatched Assets, Border Replacer, Overlays, Tool, IDarr, Maker Monitor, Backup. |
| What it runs | Depends on the task: which workflow, which drives, which tool with its instance and profile, which IDarr target. |
| When | Hourly at a chosen minute, daily, several times a day, weekly, on chosen days, monthly, or a cron expression. |

A schedule can be switched off without deleting it.

## Media Servers

![Media servers](images/settings-media-servers.png)

| Section | What to enter |
|---|---|
| Media Servers | Each Plex, Jellyfin or Tofa server: a name, its URL, and a Plex token, a Jellyfin API key or a Tofa API key. |
| Sonarr Instances | Each Sonarr: a name, its URL (with the base URL if you set one) and its API key. |
| Radarr Instances | The same for Radarr. |

The buttons on each instance edit it, test the connection, save it and remove it. A media server also has **Manage libraries**, to choose which of its libraries PosterFlow works with.

**Source movies & shows from media server libraries** lets the renamer, the unmatched check and the cleanup match against your Plex, Jellyfin and Tofa libraries directly. It works without Radarr and Sonarr, or beside them for libraries they do not manage.

**Tofa.** Create the API key in Tofa under Settings → API keys. Choose Metadata and artwork edits. The second is all PosterFlow needs. Tofa takes posters, backgrounds, logos, season posters and episode cards. It has no square art and no logo on a collection, so those are skipped. It has no labels or tags either, so a rule or a condition that reads a label never matches a Tofa item.

## Rclone

![Rclone](images/settings-rclone.png)

Google Drive access. Set up one of the two, not both:

| Option | Who it is for |
|---|---|
| Service account | Anyone who only syncs drives. Upload the service account JSON key. |
| OAuth client | Poster makers who upload to their own Google Drive. Enter the client id, client secret and the token from `rclone authorize`. |

**How to set up Google Drive access** opens a step-by-step guide with screenshots for both.

## Backup & Restore

![Backup and restore](images/settings-backup.png)

A backup is one zip with all settings, drive subscriptions and schedules, the Google Drive authentication, job history and poster records, and your custom overlay badge images.

| Control | What it does |
|---|---|
| Download Backup | Saves a backup to your computer now. |
| Save to Backup Location | Writes one into the backup folder. |
| Backup Location | The folder for saved and scheduled backups. Blank uses the default. |
| Backups to Keep | Older backups beyond this count are deleted. 0 keeps them all. |
| Upload & Restore Backup | Replaces the current configuration with a backup. The current settings are backed up first. |

To back up automatically, add a schedule with the task **Backup**.

## Maintenance

![Maintenance](images/settings-maintenance.png)

**Check Database Health** counts the database records whose poster or artwork file is no longer on disk, for example after unsubscribing from a drive, and offers to remove them. It never deletes files and never touches your destination folder.

## Security

![Security](images/settings-security.png)

**App Password** protects the whole app. When set, anyone opening PosterFlow must enter it first.

Webhooks cannot send a password. After setting one, open [Asset Upload](Asset-Upload) and copy the new webhook URL, which carries a token, into Radarr, Sonarr and your media server.

## Scripts

![Scripts](images/settings-scripts.png)

Run a script of your own when a job finishes.

1. Put executable scripts in `/config/scripts` (`chmod +x`). **Refresh** lists them.
2. For each job, pick a script, whether it runs for scheduled runs, manual runs or both, and whether on success, failure or both.

A script receives three environment variables:

| Variable | Value |
|---|---|
| `POSTERFLOW_JOB` | Which job finished: `sync_one`, `sync_all`, `workflow`, `asset_renamer`, `border_replacer`, `overlays` or `unmatched_assets`. |
| `POSTERFLOW_STATUS` | `success` or `failure`. |
| `POSTERFLOW_TRIGGERED_BY` | `manual` or `scheduled`. |

Scripts are stopped after 60 seconds and never hold up or fail the job itself. **Show script output in PosterFlow logs** adds their output to the log.
