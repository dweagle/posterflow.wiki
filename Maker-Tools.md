# Maker Tools

Maker Tools is a workbench for **poster makers**: find a title, see the artwork that exists for it, export a starting PSD, and keep track of what still needs doing. It has five tabs.

## TMDB Search

![TMDB Search](images/maker-tools-search.png)

Search TMDB for movies, TV shows and collections, and filter the results by kind. Each result is a maker card:

- Links out to TMDB, IMDb and the other services, and buttons to copy the title.
- **Search Drives** shows whether a synced drive already has a poster for it.
- **Browse images** opens the posters, logos and backdrops available for the title. TMDB is always a source. TheTVDB, fanart.tv and Apple TV are added when they are set up on [Settings](Settings) → General.
- From the image browser you can export a **PSD** to start from. **How to Export PSDs** explains the steps and **Configure** holds the export settings.
- The bell adds the title to your reminders.

## Unmatched

![Unmatched](images/maker-tools-unmatched.png)

The items in your own library that are missing a poster or artwork, from the last Unmatched Assets run, shown as maker cards. Work each one without leaving the page: browse images, export a PSD, or check the drives. **Detect Unmatched** runs the check again. **Posters** and **Artwork** switch between the two lists, and the buttons under them filter by kind.

The picture shows the Artwork list. Each card names what is missing and offers **Find artwork**, **From folder** and **Text logo**, or you can drop a file on the card to add it to your artwork folder.

## Artwork

![Artwork Finder](images/maker-tools-artwork.png)

The Artwork Finder is for logos, backgrounds and square art.

| Section | What it does |
|---|---|
| Find & Add | Search a title, pick artwork from the sources, and add it to one of your artwork folders. IDarr then renames and uploads it. |
| Batch Pull | Does the same for many titles at once, from the same media the Asset Renamer works with. |
| My Drive | Shows what your artwork drive already holds. |

For a TV show, **Episode cards** at the bottom of a title's artwork opens a season picker. Each episode of the season is listed with the still the source tab has for it: TMDB's on the TMDB tab, TheTVDB's on the TheTVDB tab. TheTVDB keeps its episode stills small, 640 by 360, so TMDB is the better pick when it has one. The fanart.tv and Apple TV tabs have no episode stills, so they show no Episode cards. **Add** saves one as that episode's card, and **Add all** saves every episode that has a still and no card yet. Cards go into the artwork folder's `cards/` folder, named for their episode. Batch Pull does not fetch cards.

An artwork folder is an IDarr sync target with **Assets Drive** switched on. **Add artwork scope** takes you there. See [IDarr](IDarr).

## Reminders

Every item you flagged with the bell on a maker card, a request or a list item, each with your note about what still needs doing. Fix it right on the card, then remove the reminder. Posters and artwork have separate lists.

## Monitor

![Monitor](images/maker-tools-monitor.png)

The Season Premieres Monitor looks ahead for season premieres and flags the ones that have no poster yet, so new seasons do not catch you out. Results stay on the page after a refresh.

| Button | What it does |
|---|---|
| Run Monitor | Checks now. |
| Configure | How many days ahead to look, how long a missed premiere stays listed, and which drives are checked. |
| Scheduling | Opens [Settings](Settings) → Scheduling, to run it on a schedule with the task **Maker Monitor**. |
| Discord | Opens the notification settings for the monitor's summary. |

The number on the Monitor tab is the same as the one on the sidebar: the premieres that still need a poster. Each of those has its own buttons:

| Button | What it does |
|---|---|
| Remind later | Leaves the premiere out of the count and the summary until a week, 3 days or the day before it starts. |
| Dismiss | Leaves it out of the count and the summary for good. |
| Restore | Brings a dismissed or waiting premiere back. |
