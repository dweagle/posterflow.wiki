# Asset Manager

Asset Manager is the core of PosterFlow. It turns the files synced from your drives into correctly named posters and artwork for your libraries. It has six tabs.

| Tab | What it does |
|---|---|
| [Workflow](#workflow) | Runs every step in order: sync, rename, border, upload, detect unmatched. |
| [Asset Renamer](#asset-renamer) | Matches synced files to your library and places them, renamed, in the destination folder. |
| [Border Replacer](#border-replacer) | Adds, replaces or removes poster borders, with holiday schedules and rules. |
| [Unmatched Assets](#unmatched-assets) | Lists what in your library still has no poster, logo, backdrop, square art or episode card. |
| [Drive Priority](#drive-priority) | Decides which drive wins when several have the same asset. |
| [Settings](#settings) | Where the renamed files go and how they get there. |

The red number beside Asset Manager in the sidebar is how many items are missing a poster.

## Workflow

![Workflow](images/asset-manager-workflow.png)

The Workflow runs the steps below in order, as one job. Each step has a switch to leave it out, and a **Stop workflow if this step fails** box.

| Step | What it does |
|---|---|
| Sync Google Drives | Downloads the latest files from your subscribed drives. Choose poster drives, artwork drives, or both. |
| Rename & Organize Assets | Runs the Asset Renamer. **Asset Cleanup** also removes folders for media that is no longer in Radarr, Sonarr or your media servers. **Also remove unknown/stray folders** goes further and is riskier: leave it off unless the destination folder is managed only by PosterFlow. |
| Run Border Replacer | Applies your border settings to the placed posters. |
| Asset Upload | Uploads to your media servers. The title reads "Asset Upload + Overlays" while [Overlays](Overlays) are switched on. |
| Detect Unmatched Assets | Checks which items are still missing artwork. |

You can keep several named workflows. **New** adds one, **Delete** removes the one shown (the last one cannot be deleted), and a schedule picks which one it runs.

**Dry Run** reports what a run would do without changing anything. **Run Workflow** starts it. Poster makers can add an IDarr rename as the first step, from [IDarr](IDarr) → Settings.

## Asset Renamer

![Asset Renamer](images/asset-manager-renamer.png)

The renamer matches each synced file to a movie, show, season or collection and places it in the destination folder under the name your media server and Kometa expect.

**Rename Configuration**

| Setting | What it does |
|---|---|
| Include | Which asset types a run handles: Posters, Logos, Backgrounds, Square Art, Episode Cards. Posters come from poster drives; the others come from artwork drives. Unmatched detection checks only the selected types. |
| Auto-Run Border Replacer | Runs the Border Replacer after a standalone rename. Asset Upload also follows this switch, so turn it on if uploads should be bordered. |
| Auto-Run Asset Cleanup | Removes folders for media that is gone, and stale duplicate folders left after a rename. |
| Also remove unknown/stray folders | Also deletes folders that match nothing and carry no usable id or title. Riskier. |

If Kometa reads the same folder, keep `dimensional_asset_rename: false` in Kometa's settings. With it on, Kometa renames placed `logo.png` files to `background.png`.

**Episode Cards**

An episode card is the image shown for one episode. Artwork drives can carry them in a `cards/` folder, one file per episode, named `Show (2020) - S01E01.jpg`. With **Episode Cards** switched on in Include:

- The renamer places each card in its show's folder as `S01E01.jpg`. In a flat destination it is `Show (2020)_S01E01.jpg`. These are the names Kometa reads.
- Cards are placed only for a series, and only for the seasons its library entry lists.
- When two drives have cards for the same season, the drive higher in [Drive Priority](#drive-priority) supplies the whole season. Two makers' styles are never mixed inside one season.
- Asset Cleanup removes a placed card when no drive provides it any more. This includes cards you put in a show's folder by hand, so put your own cards in an artwork drive's `cards/` folder instead.

With Episode Cards switched off, `S01E01` files in the destination are left alone: they are never placed, uploaded as a poster, bordered or removed. The same goes for season backgrounds (`Season01_background.jpg`) and for artwork under other names Kometa reads, such as `fanart.jpg` or `clearlogo.png`.

**Library Selection** picks which libraries of each media server the renamer works for. Only media from ticked libraries is processed. When you add a media server, its libraries are ticked here and in Unmatched Assets for you.

**Manual Media** adds movies or shows that are on your media server but not managed by Radarr or Sonarr, so they are included in renaming, borders, unmatched detection and upload.

**Dry Run** lists what would be placed. **Rename Assets** does it.

## Border Replacer

![Border Replacer](images/asset-manager-border.png)

The Border Replacer has three inner tabs.

### Borders

| Setting | What it does |
|---|---|
| Incremental Mode | On: only posters changed since the last run are processed, which is faster. Off: every poster is processed. |
| Border Removal Width | How many pixels are stripped when a border is removed. 26 is the recommended value. |
| Remove Borders | Switches the whole page to removing borders instead of adding them. The style settings are hidden while it is on. |
| Border Width | The width of the border that is added. |
| Border Style | **Solid color**, **Gradient band** (blends your colors across the border), or **Image overlay** (a PNG frame you design). |
| Border Colors | One or more colors. With several, they cycle through your posters. |
| Remove existing border first | Strips the old border before the new one goes on. |
| Inner Edge Effect | None, a dark inner glow, or a fade of the border color, just inside the border. |
| Rounded Corners | For players that round poster corners. Fills each corner with the border so the frame keeps one width. |

The preview on the left shows the result on a sample poster. Click it to enlarge.

**Season Poster Borders** sets season posters apart: the same as main posters, borders removed, or a style of their own.

### Holidays

![Holiday schedules](images/asset-manager-border-holidays.png)

A holiday schedule swaps in a different border for a date range, then goes back to your normal border by itself. Pick a preset or build your own with a name, dates, colors and style. A holiday can also have its **own border width**. Holiday borders are not applied while Remove Borders is on.

### Rules

![Border rules](images/asset-manager-border-rules.png)

A rule gives a specific border to the items that match a Plex **label**, **genre** or **collection**. Everything else gets its normal border.

- **When it matches** chooses between applying the style to the matches, applying it to everything except the matches, or leaving the matches untouched.
- A rule has its own style and can have its **own border width**.
- Rules are checked from the top and the first match wins, so the order is the priority.
- **Configure** chooses which kinds of run apply rules and which libraries are scanned for them.

## Unmatched Assets

![Unmatched Assets](images/asset-manager-unmatched.png)

This tab lists what in your library has no artwork yet. The buttons at the top switch between **Posters**, **Logos**, **Backdrops**, **Square Art** and **Episode Cards**.

Each card (Movies, Series, Season Posters, Collections) shows the total, how many have artwork, and the first few that are missing. The tag on a missing item names the Radarr or Sonarr instance, or the media server library, it comes from. Season Posters lists each series with the seasons it is missing. **View All** opens the whole list.

**Episode Cards** is counted per episode. It lists every episode your media servers have and marks the ones with no card file in the show's folder. The card shows how many episodes have a card, how many shows have every card, and each show with the episodes it is missing. Episodes come from the libraries selected for Asset Upload, so this view needs a media server. Episode Cards is checked only while it is switched on in the Asset Renamer's Include.

| Button | What it does |
|---|---|
| Detect Unmatched | Runs the check now. |
| View / Search | Opens the missing items in a searchable list, with links to TMDB and a way to send one to [Requests](Community-Requests). |
| Download Report | Saves the list as a file. |
| Detection Settings | What is left out of the check (below). |

![Detection settings](images/asset-manager-unmatched-settings.png)

| Detection setting | What it does |
|---|---|
| Ignored Items | Items hidden from the lists. Add them with the button on a missing item, or by hand here. |
| Ignore Root Folders | Leaves out every movie and series under a matching Radarr or Sonarr root folder, for example a kids or 4K library. |
| Ignore Unmonitored | Leaves out unmonitored movies, series and seasons. Radarr and Sonarr only. |
| Library Selection | Which media server libraries are scanned. |

## Drive Priority

![Drive Priority](images/asset-manager-priority.png)

When several drives have a poster for the same title, the drive higher in the list wins.

1. Tick the poster styles you use (MM2K, CL2K, Custom).
2. Drag drives from **Available Drives** into **Priority Order**. Only subscribed drives are offered.
3. Drag within the list to change the order, then Save.

**Artwork Drives** does the same for logo, backdrop, square art and episode card drives.

![Drive Usage](images/asset-manager-drive-usage.png)

**Drive Usage** shows where every file placed by the last rename came from, and what each drive could have supplied. Open a drive to browse its posters, compare the versions several drives have of one title side by side, and pin one drive's poster for a title to override the priority order.

Episode cards are counted with the artwork drives, one per card:

- A show's row has one badge per season of cards, such as **S01 cards (10)**. Click it to step through that season's cards.
- **Not used** lists the cards a drive has for a season that a higher drive supplied. This includes cards for episodes the higher drive has no card for, because a season comes from one drive.
- **Use this card** under a card's preview pins that one card to its episode.
- The compare button on a show's row opens its cards side by side: one column per drive, one row per episode, a season at a time. **Use** above a card pins it, and a card a drive does not have reads "not offered".
- **Use set** on a show's row, for an artwork drive, takes that drive's logo, background and square art, and every season of cards it has for the show.

## Settings

![Asset Manager Settings](images/asset-manager-settings.png)

| Setting | What it does |
|---|---|
| Destination Directory | The one folder everything is renamed into: posters, logos, backdrops and square art, grouped per movie, show or collection. If you use Kometa, point this at its `asset_directory`. Blank uses `/config/posters/assets`. Use an absolute path PosterFlow can write to. |
| File Operation | How files reach the destination: **Copy** (safe, uses more space), **Move**, **Hard Link** or **Symbolic Link**. |
| Use Asset Folders | Gives each item its own folder instead of one flat directory. |
