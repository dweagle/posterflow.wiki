# GDrives

GDrives is where posters come from. You subscribe to Google Drive folders kept by community poster makers, and PosterFlow syncs their files to your machine with rclone.

Google Drive access has to be set up first, on [Settings](Settings) → Rclone.

## Posters

![Poster drives](images/gdrives-posters.png)

Poster drives are grouped by style. **CL2K** and **MM2K** are the two community poster styles, each with its own guide button. **Custom** holds drives you add yourself.

| Control | What it does |
|---|---|
| Subscribe / Unsubscribe | On each drive card. Only subscribed drives are synced. |
| Subscribe All / Unsubscribe All | Per style, in the row above the cards. |
| Sync All | Syncs every subscribed drive now. Each card also has its own sync button. |
| Custom | Adds a drive of your own by its Google Drive ID. Untick "Sync from Google Drive" to add a local folder that is not synced. |
| Configure | Sets the local folder the drives are synced into. |
| Reload | Fetches the community drive list again, to pick up new drives. |
| Scheduling | Jumps to [Settings](Settings) → Scheduling to sync automatically. |
| Discord | Jumps to the notification settings. |

Each card shows how many files the drive holds, its size and when it was last synced. The filter and sort controls above the cards narrow the list by style or reorder it.

A new preset drive is marked with a **New** badge in the sidebar until you open this page.

## Artwork

![Artwork drives](images/gdrives-artwork.png)

Artwork drives hold logos, backgrounds and square art. They are managed apart from poster drives. Each artwork drive is expected to contain `logos/`, `backgrounds/` and `squareart/` folders.

A drive can also carry episode cards in a `cards/` folder, one file per episode, named `Show (2020) - S01E01.jpg`. Cards are one image per episode, so a drive does not download them until you tick **Episode Cards** when subscribing, or later in the drive's settings.

The controls are the same as on the Posters tab.

## After subscribing

Subscribing only downloads files. To decide which drive wins when several have a poster for the same title, set the order on [Asset Manager](Asset-Manager) → Drive Priority.
