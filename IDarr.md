# IDarr

IDarr is for **poster makers**. It takes the files you made, works out which movie, show, season or collection each one is, puts the right ids in the file name, renames it to the community standard, and syncs the result to your own Google Drive so others can subscribe to it.

If you only use posters and do not make them, you can ignore this page.

IDarr uploads to your own Google Drive, which needs the **OAuth client** set up on [Settings](Settings) → Rclone. A service account alone can only sync down.

## IDarr

![IDarr](images/idarr.png)

| Button | What it does |
|---|---|
| Dry Run | Reports what a run would rename, without changing anything. |
| Run IDarr | Matches and renames the files in your sync folder. |
| Sync to Drive | Uploads the sync folder to your personal drive. |
| Run & Sync | Both, one after the other. |

**Quick Add Files.** Drop images onto the box, or browse for them, to add them to the selected sync target's folder. JPG, PNG, WEBP and PSD are accepted.

| Switch | What it does |
|---|---|
| Auto-Rename Single Item on Upload | Renames a single dropped file straight away. |
| Auto-Upload to GDrive after Rename | Syncs to your drive once the rename is done. |

**Episode cards.** An Assets Drive target can hold a `cards/` folder beside `logos/`, `backgrounds/` and `squareart/`. A card's file name ends with its episode, like `Show (2020) - S01E01.jpg`. IDarr looks the show up once for all of its cards, adds the ids, and keeps the episode at the end of the name. Cards are saved as JPG. A file in `cards/` whose name ends with no episode is skipped. A card dropped on Quick Add goes to `cards/` by its name.

**Pending Matches.** Files IDarr could not match by itself wait here.

A file counts as matched only when it has a TMDB id. A file with only a TVDB or IMDb id in its name waits here too, so you can see that TMDB has no listing for it yet. It keeps the ids it has in its name while it waits. A file whose TMDB id is no longer on TMDB has that id taken off and waits here as well.

Each title is one card with its poster and its file names. A long list shows the first three names. Click **+N more** to see the rest.

| Button | What it does |
|---|---|
| Resolve | Opens the title so you can pick a match or enter its ids. |
| Dismiss | Takes the title off the list. It comes back on the next run if it is still unmatched. |
| Ignore | Adds the title to Ignored Titles. IDarr stops looking it up. |

**Resolving a title.** The popup shows the poster, the file names, links to the title's TVDB and IMDb pages, and the candidates TMDB found. For a show's files the search returns TV shows only.

- Pick a candidate when one is right.
- Open **Manual Resolution** to enter a TMDB id yourself. Pick the Media Type with it, because movies and shows share the same numbers.
- When TMDB has no listing, resolve with the TVDB or IMDb id alone. The ids from the file names are already filled in. The title then counts as matched and stays out of Pending.

| Button | What it does |
|---|---|
| Resolve | Saves the match. The file is renamed on the next run. |
| Resolve & Rename | Saves the match and renames the file now. |
| Resolve & Close, Resolve & Next | Shown when more than one title is waiting. Save and close, or save and open the next one. |

**A waiting title is looked up again.** IDarr searches TMDB for it once every Cache Frequency Days. When TMDB lists it, the file gets its TMDB id, is renamed and leaves Pending by itself. A title you kept by its TVDB or IMDb id gets the TMDB id the same way.

**Run & Cache Actions.** Maintenance for when something went wrong:

| Action | What it does |
|---|---|
| Purge by Criteria | Deletes cache entries by exact title, exact key, or TMDB, TVDB or IMDb id. |
| Revert Last Run | Tries to undo the file moves, renames and copies of the latest run. |
| Purge Stale | Deletes cache entries older than the cache setting, or never checked. |
| Prune Unmatched | Deletes unmatched entries from the cache. |
| Clear Pending | Clears every pending match. |
| Clear All Cache | Deletes the whole cache. |

**Ignored Titles.** Titles IDarr should always leave alone. Edit the list here or import one.

## Settings

![IDarr settings](images/idarr-settings.png)

| Setting | What it does |
|---|---|
| Show in Workflow | Adds an IDarr rename as step 1 of the Workflow on [Asset Manager](Asset-Manager). |
| Cache Frequency Days | How long a TMDB lookup is kept before it is refreshed. |
| Recheck Limit | The most titles a run rechecks once they pass Cache Frequency Days, longest unchecked first. The rest wait for later runs. Counted per sync folder. Blank means no limit. |
| TVDB Rehydrate Days | How often the TVDB fallback data is refreshed. |
| Duplicates Retention Days | Deletes files in the duplicates folder older than this at the start of each run. 0 keeps them forever. |
| Run Limit | An optional cap on files handled per run. |
| Remove Non-image Files | Deletes non-image files from the incoming folders during a run. |
| Show Unmatched | Lists unmatched items in the run's output. |
| Pending Matches Only | A run only queues the items that need a manual match. |
| Skip Collections | Leaves collection posters out. |

The TMDB API key comes from [Settings](Settings) → General.

**Personal Drive Sync Targets.** Each target is one of your Google Drive folders (by its folder id) and the local folder that syncs to it. **Add Personal Drive** makes one. A target can be marked as an **Assets Drive**, which holds `logos/`, `backgrounds/` and `squareart/` folders instead of posters, and is what the Artwork Finder on [Maker Tools](Maker-Tools) saves into.

## Scheduling

Add a schedule with the task **IDarr** on [Settings](Settings) → Scheduling to run it for a sync target automatically.
