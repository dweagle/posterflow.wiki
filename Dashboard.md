# Dashboard

The Dashboard is the first page you see. It answers three questions: how much of your library has artwork, what happened lately, and what is running now.

![Dashboard](images/dashboard.png)

## Quick actions

The four buttons at the top start the jobs you run most, without opening [Asset Manager](Asset-Manager):

| Button | What it starts |
|---|---|
| Run Workflow | The whole chain: sync, rename, border, upload, detect unmatched. |
| Asset Renamer | Only the rename step. |
| Border Replacer | Only the border step. |
| Detect Unmatched | Only the check for items with no poster. |

## Coverage

The coverage card shows how many of your movies, series, seasons and collections have a poster, and how many are missing. The tabs above it switch the card between **Posters**, **Logos**, **Backgrounds**, **Square Art** and **Episode Cards**. Episode Cards counts episodes: how many of the episodes on your media servers have a card file.

The numbers come from the last Unmatched Assets run. **View Details** opens the full list on [Asset Manager](Asset-Manager) → Unmatched Assets.

## Recently synced posters

A strip of the latest posters that arrived from your drives, with the drive each one came from. The filter switches between all posters, movies and shows, seasons, and collections. The arrows page through them and the refresh button reloads the strip.

## Scheduled tasks

Every schedule you have set up, with what it runs and when. **Manage** opens [Settings](Settings) → Scheduling.

## Poster stats and activity

- **Poster Stats** counts your subscribed drives and the posters they hold, split by style (CL2K, MM2K and your custom drives).
- **Poster Activity** counts posters that were newly synced, replaced or deleted today, this week and this month.

## Active jobs

Jobs that are running or waiting, with their progress. One job runs at a time and the rest queue behind it. **Stop** cancels the running job.
