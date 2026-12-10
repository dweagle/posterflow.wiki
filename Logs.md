# Logs

Logs shows what PosterFlow has been doing: one running log for the whole app, and a separate log for every job.

## System Logs

![System logs](images/logs-system.png)

The app's main log, newest at the bottom.

| Control | What it does |
|---|---|
| Search | Finds text in the log file. |
| All, Info, Warnings, Errors, Debug | Shows only lines of that level. |
| Auto-refresh | Keeps the view up to date. |
| Refresh | Reloads now. |
| Clear Logs | Empties the log file. |

Debug lines are only written while **Debug Mode** is on, under [Settings](Settings) → General.

## Job Logs

![Job logs](images/logs-jobs.png)

Every job writes its own log, grouped by the kind of job:

Workflow, Drive Sync (One Drive), Drive Sync (All), Asset Renamer, Border Replacer, Overlays, Tools, Unmatched Assets, IDarr, Artwork Pull and Asset Upload.

- Click a group to open or close it. Each entry shows the job number, when it ran and the log's size.
- Click an entry to read it on the right. The download button saves it as a file.
- **Live** follows the job of that kind that is running now, line by line.

When you ask for help, the job log of the run that went wrong is the most useful thing to share. Check it for server addresses or names you would rather not post.
