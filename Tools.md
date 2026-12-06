# Tools

Tools holds maintenance jobs for your media servers and for Sonarr and Radarr. It has three tabs, with one card per app.

Every tool runs in the background, shows its progress in the sidebar, and writes its log under **Tools** on the [Logs](Logs) page. The resets, the renamer and the upgrader ask before they run, and most tools offer a **Dry run** that only reports.

## Profiles

A tool's settings are saved as a named **profile**. Keep as many as you like, for example one for a nightly run and one for a full pass.

- The **Profile** row picks the profile shown, and its three buttons make a new one from the settings on screen, rename it, or delete it.
- **Save** stores your edits to the profile shown. A run uses the saved settings, so the run buttons wait until you save.
- **Reset to Defaults** puts the default settings on screen, as a draft.
- A schedule picks a profile too (see [Scheduling](#scheduling)).

For Sonarr and Radarr, every instance has its own profiles, so a 4K instance can run differently from the main one.

## Media Servers

![Media server tools](images/tools-media-servers.png)

### Plex

| Tool | What it does |
|---|---|
| Clean up Plex uploads | Plex keeps every image ever uploaded to an item. This removes the superseded ones, for the image types you switch on: posters, backgrounds, logos, square art and episode cards. The images Plex shows stay. |
| Reset Plex images | Puts the chosen image types of every item back to the server's own artwork. Badges and PosterFlow's uploads of that type are discarded; the next Asset Upload run sends yours again. An item already on one of Plex's own images is left as it is. With the Metadata folder set, PosterFlow finds those on disk: an item whose upload folder holds no uploaded file is skipped without asking Plex, which makes a reset of a big library much quicker. Uploads from other apps are files in that folder too, so they are still reset. |

**Episode cards.** A new Clean up Plex uploads profile has Episode cards ticked. A profile saved before episode cards existed keeps its own choices, so tick it there. In Reset Plex images the Episode cards switch is off until you tick it. After a card reset, the next Asset Upload run sends your card files again, and the next [Overlays](Overlays) run badges cards again where a card overlay applies.

**Only PosterFlow's.** Every reset tool has an **Only PosterFlow's** switch, off by default. Off, every item is reset, including images other apps uploaded. On, only the images PosterFlow uploaded or badged are reset, and other apps' work is left alone. Items PosterFlow never touched are skipped without asking the server.

**Check every item.** Reset Plex images has a **Check every item** switch, off by default. Off, with the Metadata folder set, an item with no uploaded file on disk is skipped. On, Plex is asked about every item, which is slower. Turn it on when items show a blank image: that happens when the upload Plex was showing is gone from disk, so the folder is empty although Plex still points at it. Without a Metadata folder every item is asked anyway.

**Metadata folders.** Clean up Plex uploads needs to reach Plex's `Metadata` folder, because Plex has no way to remove old uploads itself. Reset Plex images uses the same folder to skip items with nothing uploaded. Enter the folder as PosterFlow sees it and press **Check**. Setup, including the `EXTRA_GROUPS` container setting, is described on the [Install](Install) page and under **Setup tips** on the card.

### Jellyfin

| Tool | What it does |
|---|---|
| Clean Jellyfin image cache | Jellyfin keeps one image per item, so there is nothing to prune. This asks each server to clean its cache of resized copies. |
| Reset Jellyfin images | Deletes the chosen image types of every item and has the server fetch its own again. Episode cards are one of the types, off until you tick it. |

### Tofa

| Tool | What it does |
|---|---|
| Reset Tofa images | Puts the chosen image types of every item back to Tofa's own. An uploaded image is deleted from Tofa, which then shows its own again. An image picked in Tofa is unlocked and refreshed. Episode cards are one of the types, off until you tick it. |

PosterFlow's earlier upload is deleted from Tofa when the next one goes up, so there is nothing to clean up.

## Arr Renamer

![Arr Renamer](images/tools-arr-renamer.png)

The Arr Renamer has Sonarr and Radarr rename files and folders that no longer match their naming format, a few items at a time. Sonarr and Radarr do the renaming with their own format. PosterFlow asks which items drifted, holds back renames that look wrong, and confirms every file is still there afterwards.

Each checked item gets the **cycle tag**, so the next run moves on. When every item carries it, the tags are cleared and the cycle starts over.

| Setting | What it does |
|---|---|
| Rename | Files, Folders, or Files and folders. Sonarr also has **TBA titles only**: just the files whose episode title was TBA and now has its real title. |
| Items per run | How many items a run checks. 0 checks them all. |
| Rename limit | Rename at most this many items per run. The rest wait. 0 sets no limit. |
| Cycle tag | The tag put on checked items. **Manage** shows which items carry it. |
| Ignore tag | Items with this tag are never renamed. **Manage** picks them. |
| Title filter | Only items whose title contains this text. **Find** shows which titles match. |
| Whole library in batches | Goes through everything in one run, in batches of Items per run. |
| Scan until the rename limit | Keeps checking until the rename limit is reached. |
| Refresh metadata first | Refreshes each item before asking what needs renaming. |
| Ignore capitals, Ignore punctuation | Leaves alone a name that would only change in capitals or special characters. |
| Rename irregular folders | Normally a folder whose new name would drop the year, an id or the title is held back. This renames those too. |
| Hold back TBA titles | Sonarr: a file whose new name still says TBA waits for the real title. |
| Notify after runs, Send every rename | A summary to Discord or Apprise, and optionally the full list. |

## Arr Upgrader

![Arr Upgrader](images/tools-arr-upgrader.png)

The Arr Upgrader has Sonarr and Radarr search for better releases, a few items at a time. Sonarr and Radarr decide what counts as an upgrade. PosterFlow only paces the searches so your indexers are not hammered.

Each searched item gets the **search tag**, so the next run moves on. When every item carries it, the tags are cleared and the cycle starts over.

| Setting | What it does |
|---|---|
| Search | **Everything**: every monitored item that is out. **Cutoff unmet** or **Missing**: only the items on that Wanted list. |
| Items per run | How many items a run searches. Keep it small. |
| Grab limit | Stop a run once this many items got a new release. 0 sets no limit. |
| Search by (Sonarr) | **Monitored seasons**: one search per monitored season. **Whole series**: one search for the series. |
| Threshold % (Sonarr) | A season is searched when at least this share of its episodes is monitored. |
| Monitored (Radarr) | Only monitored movies, monitored or not, or only unmonitored. |
| Only tags | Only items carrying one of these tags. **Manage** picks from the tags the app has. |
| Profiles | Only items on one of these quality profiles. **Manage** picks from the app's profiles. |
| Minimum age | Only items released at least this many days ago. |
| Search tag, Ignore tag | As for the renamer. The search tag is required. |
| Title filter | Only items whose title contains this text. **Find** shows which titles match. |
| Skip downloading items | An item with a download in the queue waits for a later run. |
| Notify after runs, Only notify on grabs | A summary after every run, or only when something was grabbed, imported or needs a look. |

A setting that does not apply to your current choices is faded.

![Title filter](images/tools-title-filter.png)
*Find on the title filter lists what the text matches, by the same rule a run uses.*

![Picking quality profiles](images/tools-pick-profiles.png)
*Manage on Only tags and Profiles lists what the app has, with how many items use each.*

**What a run does**

- One search at a time, a few seconds apart, and each is waited for.
- A run is skipped while Sonarr or Radarr is already busy searching.
- The log shows each grab against the file it replaces: old quality and score, new quality and score.
- Later runs say what became of each grab: imported, failed, or stuck in the queue with the app's own reason.

## Scheduling

On [Settings](Settings) → Scheduling, add a schedule with the task **Tool**, then pick the tool, the instance and the profile. With "All instances", each instance runs its own default profile.

Because the renamer and the upgrader move a little further through the library on every run, a schedule is how they are meant to be used: for example a few items every hour.

## Notifications

Turn on **Tools** under [Settings](Settings) → Notifications, then **Notify after runs** in the profile.
